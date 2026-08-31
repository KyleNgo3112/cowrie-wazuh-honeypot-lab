# Cowrie + Wazuh Honeypot Lab

A complete, ordered build: an SSH honeypot that actually catches internet traffic, wired into a SIEM that actually alerts on it — not just a log file sitting in an archive.

Hosts: **3** VMs · Phases: **14** · Est. build time: **2–3 hrs** · Base OS: **Ubuntu 24.04 LTS**

```
attacker-01  →  Cowrie (:22 → :2222, emulated shell)  →  cowrie.json (audit log)
                                                              │
                                             Wazuh agent tails + ships it
                                                              │
                                                              ▼
                                    Wazuh manager (rules + decoders) → dashboard
```

> **Before you start:** Build this only on infrastructure you own or are explicitly authorized to test on, on its own network segment, isolated from anything personal or production. Snapshot the VM before phase 13 so you can roll back. Anything the honeypot captures — files, IPs, credentials — is treated as hostile: never execute a captured file outside a sandboxed, air-gapped analysis VM.

## Contents

- [01 — Plan the topology](#phase-01)
- [02 — Create the cowrie user](#phase-02)
- [03 — Install Cowrie](#phase-03)
- [04 — Configure Cowrie](#phase-04)
- [05 — Expose port 22](#phase-05)
- [06 — Lock down the network](#phase-06)
- [07 — Run it as a service](#phase-07)
- [08 — Rotate the logs](#phase-08)
- [09 — Start and check locally](#phase-09)
- [10 — Install the Wazuh manager](#phase-10)
- [11 — Install the Wazuh agent](#phase-11)
- [12 — Add alerting rules](#phase-12)
- [13 — Prove it end to end](#phase-13)
- [14 — Build the dashboard](#phase-14)
- [15 — Ongoing care](#phase-15)


---

## <a id="phase-01"></a>Phase 01 — Plan the topology

*Runs on: Your Mac — UTM app*

This build stays fully **isolated on your Mac** — no router config, no real-internet exposure. Three UTM VMs on one private virtual network: **honeypot-01** (Cowrie), **wazuh-manager**, and **attacker-01**, which plays the role of "the internet" for phase 13's live test.

1. Check your Mac's chip — Apple menu → **About This Mac**. Apple Silicon (M-series) → download the **arm64** Ubuntu Server 24.04 LTS ISO. Intel → download the **amd64** ISO. UTM runs either, but matching the host architecture lets it use the fast Apple Virtualization backend instead of emulating.

2. Create three VMs in UTM (**+  New VM → Virtualize → Linux**, boot from the ISO you downloaded), each installed as a minimal Ubuntu Server — no desktop environment needed:

   | VM | vCPU | RAM | Disk | Role |
   |---|---|---|---|---|
   | honeypot-01 | 2 | 4 GB | 25 GB | Cowrie |
   | wazuh-manager | 4 | 8 GB | 60 GB | Manager + indexer + dashboard |
   | attacker-01 | 2 | 2 GB | 20 GB | Runs the phase 13 test attack |

3. For each VM's network setting, use UTM's **Shared Network** mode (VM → Edit → Network → Network Mode). It puts all three on one private virtual subnet where they can reach each other and the internet for package updates, but nothing on your real LAN — or the real internet — can reach in. That's your "isolated segment," no port forwarding required.

4. Boot each VM, run the Ubuntu Server installer, and enable OpenSSH server when it's offered — you'll want real SSH access into each VM for the rest of this runbook. Once each is up, run `ip a` inside it to note its address on the shared subnet (typically `192.168.64.x`).

5. In UTM, take a snapshot of honeypot-01 once it's fully provisioned but before Cowrie goes live (right-click the VM → **Clone**, or use UTM's snapshot feature if your version supports it), so you can roll back after phase 13's live test.

> **Wazuh manager sizing:** The 4 vCPU / 8GB figure above is deliberately generous — Wazuh's indexer (the OpenSearch-based storage layer) is the heavy part of an all-in-one install and gets unstable well below that on a lab box. If your Mac can't spare 8GB for this VM, it'll still run lighter, just expect the dashboard to feel sluggish.


---

## <a id="phase-02"></a>Phase 02 — Create the cowrie user

*Runs on: honeypot-01 — your admin user*

Cowrie refuses to start as root by design — and a dedicated account limits the damage if anything in the emulated shell ever misbehaves. Think of this as setting up a "sandbox employee" on the box: it can only touch its own home directory, nothing else.

1. `adduser --disabled-password` creates the account without setting a login password — you'll only ever reach it via `sudo su - cowrie` from your own admin account (next phase), never by logging in directly. That's deliberate: one less password to leak.

   The rest of the line pulls in everything Cowrie needs to build: `git` to fetch its source, `python3-virtualenv` for an isolated Python environment (phase 3), `libssl-dev`/`libffi-dev`/`build-essential`/`libpython3-dev` so pip can compile the native (C-based) parts of packages like `cryptography`, and `authbind` in case you want the non-iptables route in phase 5.

   **`shell — on honeypot-01`**
   ```bash
   sudo adduser --disabled-password cowrie
   sudo apt update
   sudo apt install -y git python3-virtualenv libssl-dev libffi-dev \
     build-essential libpython3-dev python3-minimal authbind
   ```


---

## <a id="phase-03"></a>Phase 03 — Install Cowrie

*Runs on: honeypot-01 — switching to the cowrie user*

> 🔁 **Switch user:** the first command below (`sudo su - cowrie`) moves you from your admin account into the cowrie account. Stay logged in as cowrie through this phase and the next — you'll exit back to your admin user at the start of phase 05.

Everything lives in the cowrie user's home directory, inside its own virtualenv — self-contained and easy to snapshot or tear down.

1. What each line actually does: `sudo su - cowrie` becomes the cowrie user, with its own home directory as if you'd logged in as it. `git clone` downloads Cowrie's full source code into `~/cowrie`. `virtualenv ... cowrie-env` creates a private, self-contained Python install just for Cowrie — its packages won't clash with the system's Python or any other project's. `source cowrie-env/bin/activate` switches your shell into that private environment (you'll see the prompt change to show `(cowrie-env)`). The two `pip install` lines then download Cowrie's actual dependencies — chiefly **Twisted**, the asynchronous networking library that Cowrie's fake SSH/Telnet server is built on top of.

   **`shell — still your admin user`**
   ```bash
   sudo su - cowrie
   git clone https://github.com/cowrie/cowrie.git ~/cowrie
   cd ~/cowrie
   virtualenv --python=python3 cowrie-env
   source cowrie-env/bin/activate
   pip install --upgrade pip
   pip install -r requirements.txt
   ```


---

## <a id="phase-04"></a>Phase 04 — Configure Cowrie

*Runs on: honeypot-01 — still the cowrie user*

Copy the template config and set the essentials: hostname, listener, SFTP, and JSON logging. Everything you set in this file is either something the attacker will directly see and interact with (hostname, the fake shell's behavior) or something that decides what gets recorded about them (JSON logging) — this is the phase that actually shapes the deception.

1. `cowrie.cfg.dist` is the shipped template with every setting and its default, heavily commented — you never edit it directly (a Cowrie update would overwrite your changes). Copying it to `cowrie.cfg` gives you your own version that Cowrie actually reads, and that survives updates.

   **`shell`**
   ```bash
   cp src/cowrie/data/etc/cowrie.cfg.dist etc/cowrie.cfg
   nano etc/cowrie.cfg
   ```

2. Under `[honeypot]`, set the listener to bind IPv4 (the common walkthrough example binds IPv6 only, which most scanners will never touch) — bind both if you want dual-stack coverage. `listen_endpoints` is literally which network interfaces and ports Cowrie's fake SSH server answers on; `sftp_enabled` turns on a fake file-transfer subsystem so attackers who try to upload tools via SFTP get captured too, not just rejected:

   **`etc/cowrie.cfg`**
   ```
   hostname = ip-10-31-4-12
   listen_endpoints = tcp:2222:interface=0.0.0.0,tcp6:2222:interface=::
   sftp_enabled = true
   ```

3. Confirm JSON logging is on under `[output_jsonlog]`:

   **`etc/cowrie.cfg`**
   ```
   [output_jsonlog]
   enabled = true
   logfile = ${honeypot:log_path}/cowrie.json
   ```

> **Repo changed since most writeups were published:** Cowrie's project layout was restructured (the `pyproject.toml`/`src/` layout you'll see if you run `ls`) and the old `etc/cowrie.cfg.dist` path went with it — the template now lives at `src/cowrie/data/etc/cowrie.cfg.dist`, which is what the command above copies from. If a future Cowrie update moves it again, `find . -name "cowrie.cfg.dist"` from the repo root will relocate it.

> **Fixed vs. the common writeup:** Don't set `hostname` to something like "fake-server" or "honeypot" — the first thing most attackers do is run `hostname` or `uname -a`. Use a bland, plausible name instead. And bind IPv4 explicitly: an IPv6-only listener misses the bulk of opportunistic scanner traffic.


---

## <a id="phase-05"></a>Phase 05 — Expose port 22

*Runs on: honeypot-01 — back to your admin user*

> 🔁 **Switch user:** type `exit` and press enter to leave the cowrie account and return to your admin prompt. Everything from here on needs `sudo`, which the cowrie account doesn't have.

This is the step most walkthroughs skip — and without it you're only catching traffic aimed at 2222, which almost nothing scans for. Real SSH scanners hit port 22, because that's the one port every SSH server has traditionally used — it's the first (often only) port automated scanning tools bother trying.

1. Leave the cowrie shell:

   **`shell`**
   ```bash
   exit
   ```

2. **If honeypot-01 has a real SSH server**, move it off 22 first or you'll lock yourself out. Here's why the order matters: once the redirect in the next step is live, port 22 stops being "real SSH into your VM" and becomes Cowrie's — anyone, including you, connecting to it lands in the fake shell instead of a real login. Do this first and you always keep a real door in on 2022.

   The `sed` line finds the (commented-out) `Port` line in sshd's config and sets it to 2022; if your config has no such line at all (common on a fresh install, since 22 is the default), add one manually instead: `echo "Port 2022" | sudo tee -a /etc/ssh/sshd_config`.

   **`shell — /etc/ssh/sshd_config`**
   ```bash
   sudo sed -i 's/^#\?Port .*/Port 2022/' /etc/ssh/sshd_config
   sudo systemctl restart ssh
   # open a NEW terminal tab and confirm you can still log in — don't close
   # your current one until this works:
   ssh -p 2022 your-username@192.168.64.11
   ```

3. Redirect 22 → 2222 with iptables, then persist the rule so it survives a reboot. Broken down, the redirect command reads: `-t nat` — edit the NAT table, the part of the firewall that can rewrite where traffic goes, not just allow/block it. `-A PREROUTING` — add this rule to the very first checkpoint a packet hits on arrival, before the OS decides which program receives it. `-p tcp --dport 22` — match TCP traffic aimed at port 22. `-j REDIRECT --to-port 2222` — the action: silently hand it to port 2222 instead, where Cowrie is listening. The connecting attacker never sees this happen — from their side, it looks exactly like a normal SSH server answered on 22.

   **`shell`**
   ```bash
   sudo iptables -t nat -A PREROUTING -p tcp --dport 22 -j REDIRECT --to-port 2222
   sudo apt install -y iptables-persistent
   sudo netfilter-persistent save
   ```

   `iptables-persistent` is what makes the rule survive a reboot — by default, iptables rules live only in memory and vanish the moment the VM restarts. Installing the package sets up the auto-reload mechanism; `netfilter-persistent save` is the separate command that actually writes your specific rule to disk for it to reload. Skip that last command and the package is installed but your rule still disappears on next boot.

   ![iptables PREROUTING redirect rule and iptables-persistent install output](../screenshots/05-iptables-redirect-rule.png)
   *Evidence — port 22 → 2222 redirect rule applied*

4. Confirm the rule itself is in place — this only checks that iptables accepted it, not that redirected traffic goes anywhere useful yet:

   **`shell`**
   ```bash
   sudo iptables -t nat -L PREROUTING -n --line-numbers
   ```

   ![iptables -t nat -L PREROUTING verification output](../screenshots/05-iptables-prerouting-verify.png)
   *Evidence — PREROUTING rule confirmed in the NAT table*

> **Don't test port 22 yet:** Cowrie itself isn't running until phase 09 — so `ssh -p 22 root@192.168.64.11` will fail with "connection refused" right now even with a correct redirect, since nothing is listening on 2222 to receive the redirected traffic. That's expected. Once phase 09 starts Cowrie, that same command will land you in the fake shell instead of erroring — that's your real end-to-end confirmation.

> **Ubuntu naming:** The OpenSSH service is called `ssh` on Ubuntu/Debian, not `sshd` — that's the RHEL/CentOS name. If a restart command ever says "Unit sshd.service not found," that's why.

> **Trap: socket activation on Ubuntu 22.04+:** On modern Ubuntu, SSH's actual listening port is often controlled by a separate `ssh.socket` unit, not `sshd_config`'s `Port` line — so restarting `ssh` after the `sed` edit above can silently do nothing, and you'll still see port 22 in use. Check with `sudo ss -tlnp | grep ssh`; if it's still on 22, run:
>
> **`shell`**
> ```bash
> sudo systemctl disable --now ssh.socket
> sudo systemctl enable --now ssh.service
> sudo systemctl restart ssh.service
> ```
>
> ![disabling ssh.socket and switching to ssh.service](../screenshots/05-ssh-socket-to-service.png)
> *Evidence — switched off socket activation*
>
> Then re-check with `ss` — you should see a new process ID and port 2022.
>
> ![ss -tlnp confirming sshd listening on port 2022](../screenshots/05-port-2022-listening.png)
> *Evidence — real SSH confirmed listening on 2022*

> **Alternatives:** Prefer not to touch iptables? `authbind` (grant the cowrie user rights to bind port 22 directly) and `setcap cap_net_bind_service=+ep` on the venv's python binary both work too — either way you still need to point `listen_endpoints` at port 22 and drop the redirect.


---

## <a id="phase-06"></a>Phase 06 — Lock down the network

*Runs on: honeypot-01 — your admin user*

A honeypot's job is to be broken into — that's on purpose. What isn't on purpose is letting it become a launchpad for attacking anything else. `ufw` (Uncomplicated Firewall) is Ubuntu's friendlier front end for the same iptables machinery you used in phase 5; here you're using it for allow/deny rules rather than redirects.

1. `ufw` isn't installed on a minimal Ubuntu Server image by default — install it first, or the commands below fail with "command not found":

   **`shell`**
   ```bash
   sudo apt update
   sudo apt install ufw -y
   ```

   ![apt install ufw output on honeypot-01](../screenshots/06-ufw-install.png)
   *Evidence — installing ufw on honeypot-01*

2. Find your interface name first if you're not sure — `ip a` from phase 1, the one that isn't `lo` (probably `enp0s1`, matching what you saw earlier). Then replace `WAZUH_MANAGER_IP` and `eth0` below with your real values. Run these in order — `default deny` first sets the baseline ("nothing gets in or out unless explicitly allowed"), then each `allow` line punches one specific hole in that wall: 22/2222 inbound so traffic can actually reach Cowrie, 1514/1515 outbound so the Wazuh agent (phase 10) can talk to its manager, 53/80/443 outbound for DNS lookups and package downloads. `ufw enable` at the end is what actually switches the firewall on — everything above it just staged the rules.

   **`shell`**
   ```bash
   sudo ufw default deny incoming
   sudo ufw default deny outgoing
   sudo ufw allow in on eth0 to any port 22 proto tcp
   sudo ufw allow in on eth0 to any port 2222 proto tcp
   sudo ufw allow out to WAZUH_MANAGER_IP port 1514 proto tcp
   sudo ufw allow out to WAZUH_MANAGER_IP port 1515 proto tcp
   sudo ufw allow out 53
   sudo ufw allow out 80,443/tcp
   sudo ufw enable
   ```

   ![ufw allow rules applied, scoped to a literal eth0 interface](../screenshots/06-ufw-rules-applied-buggy-eth0.png)
   *⚠ Captured before the interface-name bug was caught — these rules were scoped to a literal `eth0`, which didn't exist on this VM (the real interface was `enp0s1`), so none of them actually matched traffic. Left in as an honest record of the debugging trail — see the ufw troubleshooting note below.*

3. Confirm the rules actually took, and in the right order (ufw evaluates top-down):

   **`shell`**
   ```bash
   sudo ufw status verbose
   ```

   ![ufw status verbose still showing rules scoped to eth0](../screenshots/06-ufw-status-verbose-buggy-eth0.png)
   *⚠ Same pre-fix state — rules confirmed applied, but scoped to the wrong interface name*

> **Why this matters:** 1514/1515 are Wazuh's agent event and enrollment ports. 53/80/443 are just enough for package updates and DNS. Everything else outbound stays closed — the honeypot can be attacked, but it can't attack anything else.

> **Real bug: rules that silently do nothing:** `eth0` in the commands above is a placeholder — it needs to be replaced with your VM's actual interface name from `ip a`. On this build that turned out to be `enp0s1`, a common naming scheme on modern Ubuntu (predictable network interface names). Applying the rules with a literal, non-existent `eth0` doesn't error at all — `ufw` happily accepts and shows the rule — it just never matches any real traffic, since no interface by that name exists. The symptom was SSH connections timing out even after everything else was configured correctly. If you hit the same thing: check `sudo ufw status numbered`, delete the wrong-interface rules (highest rule number first, so the list doesn't renumber underneath you), and re-add them scoped to your real interface.


---

## <a id="phase-07"></a>Phase 07 — Run it as a service

*Runs on: honeypot-01 — your admin user*

Starting Cowrie by hand means it's gone the next time the box reboots. A systemd unit fixes that — it's a small text file that teaches systemd (the process manager running as PID 1 on the VM) how to start, stop, and supervise Cowrie like any other system service.

1. What the fields mean: `After=network.target` tells systemd not to even try starting Cowrie until networking is up. `Type=forking` matches how Cowrie actually starts — `bin/cowrie start` launches a process that forks into the background and exits, rather than running in the foreground forever, which is what most other `Type=` values expect. `User=`/`Group=cowrie` is the same least-privilege idea from phase 2, now enforced at the service level. `Restart=on-failure` with `RestartSec=5` means if Cowrie ever crashes, systemd waits 5 seconds and tries again automatically, rather than leaving your honeypot silently dead.

   Two details the common writeup gets wrong, both needed for this to actually start: the launcher `pip install -e .` (phase 3) generates lives inside the **virtualenv's** own `bin/` folder, not the repo's — so `ExecStart`/`ExecStop` need to point at `cowrie-env/bin/cowrie`. And systemd's default minimal `PATH` doesn't include that venv folder, which makes Cowrie's own internal `twistd` launch fail even though the binary is right there — the explicit `Environment="PATH=..."` line below fixes that.

   **`/etc/systemd/system/cowrie.service`**
   ```ini
   [Unit]
   Description=Cowrie SSH/Telnet Honeypot
   After=network.target

   [Service]
   Type=forking
   User=cowrie
   Group=cowrie
   WorkingDirectory=/home/cowrie/cowrie
   Environment="PATH=/home/cowrie/cowrie/cowrie-env/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/bin"
   ExecStart=/home/cowrie/cowrie/cowrie-env/bin/cowrie start
   ExecStop=/home/cowrie/cowrie/cowrie-env/bin/cowrie stop
   PIDFile=/home/cowrie/cowrie/var/run/cowrie.pid
   Restart=on-failure
   RestartSec=5

   [Install]
   WantedBy=multi-user.target
   ```

   ![nano view of the corrected cowrie.service unit file](../screenshots/07-systemd-unit-file-fixed.png)
   *Evidence — final, working cowrie.service unit file*

2. `daemon-reload` tells systemd to re-read unit files from disk — required any time you create or edit one, or it won't notice your new service exists. `enable` makes it start automatically on every future boot; `start` starts it right now, this once. Both are needed — `enable` alone doesn't start it immediately, and `start` alone won't survive a reboot.

   **`shell`**
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable cowrie
   sudo systemctl start cowrie
   ```

   ![daemon-reload, enable, and start of the cowrie service with no errors](../screenshots/07-systemd-enable-start.png)
   *Evidence — Cowrie service enabled and started cleanly*

> **Fixed vs. the common writeup:** If `systemctl status cowrie` shows `203/EXEC`, the unit is pointing at a `bin/cowrie` that doesn't exist — check with `ls /home/cowrie/cowrie/cowrie-env/bin/cowrie`; if it's missing, re-run `pip install -e .` as the cowrie user inside the activated venv (phase 3) to generate it. If status instead shows a bare `status=1` failure with no EXEC error, check `journalctl -xeu cowrie.service` for a `FileNotFoundError` on `twistd` — that's the missing `PATH` line above.


---

## <a id="phase-08"></a>Phase 08 — Rotate the logs

*Runs on: honeypot-01 — your admin user*

`cowrie.json` grows forever once real scanner traffic starts hitting port 22. Rotate it before it fills the disk. `logrotate` is Linux's standard tool for this — it runs once a day via cron and applies whatever rules you drop into `/etc/logrotate.d/`.

1. What each directive does: `daily` checks once a day whether it's time to rotate. `rotate 14` keeps 14 old rotated copies before deleting the oldest — about two weeks of history. `compress`/`delaycompress` gzip old logs to save space, but wait one extra rotation cycle before compressing the most recent one (some tools misbehave reading an already-gzipped file mid-write). `missingok` stops logrotate erroring out if Cowrie hasn't been started yet and the log doesn't exist. `notifempty` skips rotating an empty file — no point creating a new empty log every day if nothing's happening.

   **`/etc/logrotate.d/cowrie`**
   ```
   /home/cowrie/cowrie/var/log/cowrie/*.json
   /home/cowrie/cowrie/var/log/cowrie/*.log {
       daily
       rotate 14
       compress
       delaycompress
       missingok
       notifempty
       copytruncate
   }
   ```

   ![/etc/logrotate.d/cowrie config file on honeypot-01](../screenshots/08-logrotate-config.png)
   *Evidence — the logrotate config in place on honeypot-01*

> **Note:** `copytruncate` matters here — Cowrie keeps its log file handle open, so a plain rotate would silently stop writing until the next restart.


---

## <a id="phase-09"></a>Phase 09 — Start and check locally

*Runs on: honeypot-01 — your admin user*

Before wiring in Wazuh, confirm Cowrie is actually listening and logging — three separate, increasingly convincing checks.

1. `systemctl status` just asks systemd's opinion — is the service marked active. `ss -tlnp` checks reality at the OS level — is something genuinely bound to and listening on port 2222 (the `-p` shows you which process). `nc -zv` (netcat, "zero-I/O, verbose") actually attempts a connection to that port and reports whether it succeeded — the closest of the three to what a real attacker's port scanner does.

   **`shell`**
   ```bash
   sudo systemctl status cowrie
   ss -tlnp | grep 2222
   nc -zv 127.0.0.1 2222
   ```

   ![systemctl status, ss, and nc checks confirming Cowrie is listening on 2222](../screenshots/09-cowrie-status-checks.png)
   *Evidence — all three checks confirming Cowrie is up and listening*

2. Open a second Terminal tab and SSH into honeypot-01 again there too, so you have two sessions side by side. In tab A, tail the log (as your admin user, so it needs `sudo` to read into cowrie's home directory); in tab B, try a fake login and watch the event land in tab A:

   **`shell — tab A, honeypot-01`**
   ```bash
   sudo tail -f /home/cowrie/cowrie/var/log/cowrie/cowrie.json
   ```

   ![Live tail of cowrie.json showing a JSON event land in real time](../screenshots/09-live-json-log-tail.png)
   *Evidence — tab A, watching cowrie.json update live*

   **`shell — tab B, honeypot-01`**
   ```bash
   ssh -p 2222 root@127.0.0.1
   ```

   ![SSH session dropping into Cowrie's fake shell on port 2222](../screenshots/09-ssh-2222-fake-login.png)
   *Evidence — tab B, landing in Cowrie's fake shell*

3. Cowrie's actually running now — this is the moment to go back and retest phase 5's redirect. From your Mac: `ssh -p 22 root@192.168.64.11` should now drop you straight into the fake shell instead of refusing the connection.


---

## <a id="phase-10"></a>Phase 10 — Install the Wazuh manager

*Runs on: wazuh-manager — your admin user*

> 🔁 **Switch machines:** leave honeypot-01 where it is and SSH into **wazuh-manager** instead (or use its UTM console window) — `ssh your-username@wazuh-manager-ip`. Everything in this phase runs there.

Before honeypot-01 can register as an agent, something has to actually be listening on the other end. This phase installs the Wazuh **manager** — the server that receives events — plus the **indexer** (stores and searches them) and the **dashboard** (the web UI you'll use in phase 14), all three together on this one VM, using Wazuh's official all-in-one installer.

1. Download the installer script. Wazuh versions their download paths, so grab it from the version-specific URL rather than a generic alias that can go stale and silently break:

   **`shell — on wazuh-manager`**
   ```bash
   curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
   ```

2. Before running anything as root, spot-check that you actually downloaded a shell script and not an error page — a stale or mistyped URL sometimes silently returns an XML/HTML error instead of a clear failure:

   **`shell — on wazuh-manager`**
   ```bash
   head -3 wazuh-install.sh
   ```

   You want to see `#!/bin/bash` at the top. If you see `<?xml` instead, the URL is wrong — check Wazuh's current quickstart docs for the latest version path and try again.

3. `-a` tells the installer to do an "all-in-one" deployment — indexer, manager, and dashboard, all on this single VM, which is exactly right for a one-node lab like this. It runs several installers in sequence and takes a few minutes; let it finish completely without interrupting it.

   **`shell — on wazuh-manager`**
   ```bash
   sudo bash ./wazuh-install.sh -a
   ```

   ![A failed wazuh-install.sh run, captured before diagnosing the issue](../screenshots/10-wazuh-manager-install-failed-attempt.png)
   *⚠ Evidence, honestly — this is from a failed first attempt, kept here rather than swapped for a clean re-run. The installer isn't always a one-shot success; expect to re-run it after fixing whatever it complains about.*

4. Near the very end, the installer prints a generated `admin` username and password for the web dashboard — **copy that password somewhere safe now.** It's shown only this once; you'll need it in phase 14 to log in.

5. Confirm the manager is actually up and listening before moving on — this is exactly what honeypot-01 will be talking to in the next phase:

   **`shell — on wazuh-manager`**
   ```bash
   sudo systemctl status wazuh-manager
   sudo ss -tlnp | grep 1515
   ```

> **Missing from the common writeup:** Most Cowrie + Wazuh tutorials (including the one this runbook is based on) jump straight to installing the *agent* and registering it, without ever mentioning that the manager itself — indexer, manager, and dashboard — has to be installed on its own VM first. Skip this phase and `agent-auth` in the next one fails with "Unable to connect to enrollment service," since nothing is listening on port 1515 yet.


---

## <a id="phase-11"></a>Phase 11 — Install the Wazuh agent

*Runs on: honeypot-01 — your admin user*

> 🔁 **Switch machines:** the manager's up — head back to your **honeypot-01** session for this phase.

The agent installs on honeypot-01 and ships events to your Wazuh manager — this whole phase stays on honeypot-01. The agent is a small, separate program from Cowrie: its only job is watching log files and forwarding what it finds to the manager over an encrypted channel.

1. This block adds Wazuh's official package repository so `apt` knows where to find `wazuh-agent`, the same pattern as adding any third-party apt source: `curl | gpg --dearmor` downloads Wazuh's signing key and converts it to the binary format apt expects, saved to `/usr/share/keyrings/`; the `echo | tee` line writes the repository URL into apt's sources list, referencing that same key so apt can verify packages are genuinely from Wazuh and not tampered with; then a normal update + install.

   **`shell — on honeypot-01`**
   ```bash
   curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg --dearmor -o /usr/share/keyrings/wazuh.gpg
   echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | \
     sudo tee /etc/apt/sources.list.d/wazuh.list
   sudo apt update
   sudo apt install -y wazuh-agent
   ```

   ![wazuh-agent package installing on honeypot-01](../screenshots/11-wazuh-agent-install.png)
   *Evidence — wazuh-agent installed on honeypot-01*

2. Registration is what lets the manager trust this specific agent — without it, the manager has no way to know honeypot-01 is allowed to send it data. `-m` is the manager's address; `-A` is just a friendly name for this agent that you'll recognize in the Wazuh dashboard later. Replace with your manager's IP:

   **`shell`**
   ```bash
   sudo /var/ossec/bin/agent-auth -m WAZUH_MANAGER_IP -A honeypot-cowrie
   ```

   ![agent-auth output confirming a valid key was received from the manager](../screenshots/11-agent-auth-valid-key.png)
   *Evidence — agent-auth succeeding and receiving a valid key*

3. By default the agent watches nothing but its own system logs — this block is what tells it Cowrie's log file exists and is worth reading. `log_format json` matters beyond just "parse this as JSON": it makes the agent automatically break each JSON key (like `eventid`, `src_ip`, `username`) into its own field on arrival at the manager, which is exactly what phase 12's rules match against. Open the config file:

   **`shell — honeypot-01`**
   ```bash
   sudo nano /var/ossec/etc/ossec.conf
   ```

   Add this block inside the existing `<ossec_config>` tags, then save and exit:

   **`/var/ossec/etc/ossec.conf — on honeypot-01`**
   ```ini
   <localfile>
     <location>/home/cowrie/cowrie/var/log/cowrie/cowrie.json</location>
     <log_format>json</log_format>
   </localfile>
   ```

   While you're in there, scroll further down to the `<server>` block. The package ships with a literal, unsubstituted placeholder — `<address>MANAGER_IP</address>` — and the agent refuses to start with it left as-is (`Invalid server address found: 'MANAGER_IP'`). Replace it with your actual wazuh-manager IP:

   **`/var/ossec/etc/ossec.conf — on honeypot-01`**
   ```ini
   <server>
     <address>192.168.64.10</address>
     <port>1514</port>
     <protocol>tcp</protocol>
   </server>
   ```

   ![ossec.conf showing the localfile block pointed at cowrie.json](../screenshots/11-ossec-conf-localfile-block.png)
   *Evidence — the localfile block wired into ossec.conf*

4. **`shell`**
   ```bash
   sudo systemctl enable wazuh-agent
   sudo systemctl restart wazuh-agent
   ```

   ![wazuh-agent enabled and restarted cleanly on honeypot-01](../screenshots/11-wazuh-agent-enable-restart.png)
   *Evidence — wazuh-agent enabled and running*


---

## <a id="phase-12"></a>Phase 12 — Add alerting rules

*Runs on: wazuh-manager — your admin user*

> 🔁 **Switch machines:** close (or just tab away from) your honeypot-01 session and SSH into **wazuh-manager** instead — `ssh your-username@wazuh-manager-ip`. Everything in this phase runs there, not on honeypot-01.

This is the step that actually makes it a SOC lab. `log_format json` auto-decodes Cowrie's fields, but Wazuh still won't *alert* on any of them until you write rules that match. These go on the **manager**, not the agent.

1. Append a Cowrie rule group, keyed off Cowrie's `eventid` field. How Wazuh rules work, briefly: each `<rule id="">` is one thing to detect, with a `level` (0–15) that's roughly its severity — 0 means "don't alert, just categorize" (that's rule 100100 below, a base rule the others build on). `<if_sid>100100</if_sid>` is how the other rules chain off it — "only evaluate me if rule 100100 already matched," which keeps each child rule cheap to check and keeps all Cowrie events grouped under one parent. `<field name="eventid">` is a regex match against that specific decoded JSON field — this is what actually distinguishes "someone typed a wrong password" (level 5, routine) from "someone typed a *correct* password" (level 10, the one that should actually get your attention). Custom rule IDs conventionally start at 100000+ so they never collide with Wazuh's built-in rule set.

   **`/var/ossec/etc/rules/local_rules.xml — on the Wazuh manager`**
   ```xml
   <group name="cowrie,">

     <rule id="100100" level="0">
       <decoded_as>json</decoded_as>
       <field name="eventid">^cowrie\.</field>
       <description>Cowrie honeypot event.</description>
     </rule>

     <rule id="100101" level="5">
       <if_sid>100100</if_sid>
       <field name="eventid">^cowrie.login.failed$</field>
       <description>Cowrie: failed login from $(src_ip) as $(username)</description>
       <group>authentication_failed,</group>
     </rule>

     <rule id="100102" level="10">
       <if_sid>100100</if_sid>
       <field name="eventid">^cowrie.login.success$</field>
       <description>Cowrie: SUCCESSFUL login from $(src_ip) as $(username) — investigate</description>
       <group>authentication_success,</group>
     </rule>

     <rule id="100103" level="7">
       <if_sid>100100</if_sid>
       <field name="eventid">^cowrie.command.input$</field>
       <description>Cowrie: command run by attacker: $(input)</description>
     </rule>

     <rule id="100104" level="8">
       <if_sid>100100</if_sid>
       <field name="eventid">^cowrie.session.file_download$</field>
       <description>Cowrie: attacker downloaded a file into the honeypot</description>
     </rule>

     <rule id="100105" level="8">
       <if_sid>100100</if_sid>
       <field name="eventid">^cowrie.session.file_upload$</field>
       <description>Cowrie: attacker uploaded a file into the honeypot</description>
     </rule>

   </group>
   ```

   ![local_rules.xml created on the Wazuh manager with the Cowrie rule group](../screenshots/12-local-rules-xml-created.png)
   *Evidence — local_rules.xml written on wazuh-manager*

2. Sanity-check the rules before trusting them, rather than finding out during phase 13's live test. `wazuh-logtest` is an interactive tool — run it, paste in one real line copied from honeypot-01's `cowrie.json`, and it tells you exactly which rule (if any) matched, with the same decoding logic the real manager uses:

   **`shell — on the Wazuh manager`**
   ```bash
   sudo /var/ossec/bin/wazuh-logtest
   ```

3. Rule files are only read at startup, so a restart is required for the new rules to take effect — editing the XML file alone does nothing until this runs:

   **`shell — on the Wazuh manager`**
   ```bash
   sudo systemctl restart wazuh-manager
   ```

> **Fixed vs. the common writeup:** Field names come straight from Cowrie's JSON — double check `username`, `src_ip`, and `input` against your own `cowrie.json` output before relying on them, Cowrie's schema does shift slightly between versions.


---

## <a id="phase-13"></a>Phase 13 — Prove it end to end

*Runs on: attacker-01 to start, then honeypot-01 + browser*

> 🔁 **Switch machines:** this phase moves between all three — SSH into **attacker-01** for step 1, then follow the host tag on each step below.

A port check isn't a real test. Attack your own honeypot from **attacker-01** and follow the event all the way through.

1. **[attacker-01]** SSH into attacker-01, then from there try a failed login against honeypot-01's address on the shared network, port 22:

   **`shell — on attacker-01`**
   ```bash
   ssh root@HONEYPOT_SHARED_NET_IP
   # e.g. ssh root@192.168.64.5 — enter any wrong password
   ```

2. **[honeypot-01]** Back on your honeypot-01 session, confirm the event landed:

   **`shell — on honeypot-01`**
   ```bash
   sudo tail -5 /home/cowrie/cowrie/var/log/cowrie/cowrie.json
   ```

3. **[Browser]** In the Wazuh dashboard on your Mac, confirm rule `100101` fired (**Security events** → search `rule.id: 100101`) with the correct source IP.

4. **[attacker-01]** Repeat the SSH attempt with a credential Cowrie accepts by default (e.g. `root` / `123456` — check `etc/userdb.txt` on honeypot-01, which lists exactly which username/password combinations the fake shell will "let in" — deliberately including common weak ones, since that's what real credential-stuffing attacks try first) and confirm the higher-severity rule `100102` fires in the dashboard.

5. **[UTM app]** Roll back honeypot-01 to your phase-01 snapshot once you're satisfied — you don't need a "compromised" state sitting around.


---

## <a id="phase-14"></a>Phase 14 — Build the dashboard

*Runs on: Your Mac — browser, no SSH*

> 🔁 No terminal needed here — open `https://wazuh-manager-ip` in a browser on your Mac and log into the Wazuh dashboard.

Getting data in isn't the same as being able to see it. A few minutes here turns raw events into something you'd actually watch. Wazuh's dashboard is built on OpenSearch Dashboards (the same lineage as Kibana), so these concepts carry over to almost any SIEM you'll touch later.

1. **Discover** is the raw, searchable event stream — every field Wazuh has indexed, filterable and sortable, closest to "grep, but interactive." Open it and save a search filtered on `rule.groups: "cowrie"` so you're not wading through every other system event on the manager to find your honeypot's data.

2. A **visualization** turns that saved search into one specific chart. Build three from the Cowrie filter: top source IPs (who's hitting you most), top username/password pairs attempted (what credential lists attackers are running), and an events-over-time histogram split by `rule.level` (whether activity is steady background noise or spiking).

3. A **dashboard** is just a named canvas that pins multiple visualizations together in one view — pin all three, e.g. "Cowrie — SSH Honeypot", and that's the page you'd actually open day to day instead of re-building searches each time.


---

## <a id="phase-15"></a>Phase 15 — Ongoing care

*Runs on: mostly honeypot-01*

The lab isn't done at first light — a few habits keep it safe and useful once it's live.

1. **[honeypot-01]** Anything captured under `var/lib/cowrie/downloads` is treated as live malware — inspect it only inside an isolated, air-gapped analysis VM, never on honeypot-01 or your Mac.

2. **[both]** Keep Cowrie and Wazuh patched — `git pull` in the cowrie repo on honeypot-01, `apt upgrade` for the agent on honeypot-01 and the manager on wazuh-manager.

3. **[honeypot-01]** Watch disk usage on `var/log` even with rotation in place — a busy honeypot generates more than you'd expect.

4. **[honeypot-01]** Periodically re-check the ufw rules from phase 6 haven't drifted open.


---

Checkbox progress is stored in this browser only.
