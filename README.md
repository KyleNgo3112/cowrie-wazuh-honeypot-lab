# Cowrie SSH Honeypot + Wazuh SIEM Lab

A hands-on SOC lab built entirely on an isolated virtual network: a [Cowrie](https://github.com/cowrie/cowrie) SSH/Telnet honeypot feeds attacker activity into a [Wazuh](https://wazuh.com/) SIEM, which decodes it, matches it against custom detection rules, and surfaces it as alerts — end to end, from a fake login to a MITRE-mapped alert on a dashboard.

Built solo on macOS using three UTM virtual machines on a private, non-internet-facing shared network — safe to attack and break without any real exposure.

## Architecture

```
attacker-01  →  port 22 redirected to Cowrie on :2222  →  cowrie.json (audit log)
                                                                   │
                                                    Wazuh agent tails + ships it
                                                                   │
                                                                   ▼
                                            Wazuh manager (custom rules + decoders)
                                                                   │
                                                                   ▼
                                                    Wazuh indexer + dashboard
```

| VM | Role |
|---|---|
| `honeypot-01` | Runs Cowrie (fake SSH server on :2222, real SSH moved to :2022, port 22 redirected via iptables) and the Wazuh agent |
| `wazuh-manager` | Wazuh manager + indexer + dashboard (all-in-one install), custom detection rules |
| `attacker-01` | Plays "the internet" — simulates real attacker behavior against the honeypot |

## What it detects

Custom rules in [`rules/local_rules.xml`](rules/local_rules.xml), all decoded from Cowrie's JSON event log and mapped to MITRE ATT&CK:

| Rule ID | Level | What it catches | MITRE |
|---|---|---|---|
| 100100 | 0 | Base Cowrie event (parent rule) | — |
| 100101 | 5 | Failed login attempt | T1110 — Brute Force |
| 100102 | 10 | **Successful** login (the one that matters) | T1110 |
| 100103 | 7 | Any command the attacker types | T1059 — Command & Scripting Interpreter |
| 100104 | 8 | File downloaded into the honeypot | T1105 — Ingress Tool Transfer |
| 100105 | 8 | File uploaded into the honeypot | T1105 |
| 100106 | 10 | **Correlated** brute-force: 6+ failed logins from the same IP in 120s | T1110 |
| 100107 | 12 | Payload-staging commands (`wget`, `curl`, `chmod +x`, `base64 -d`, `nc -e`) | T1105 |

Rule `100106` is the interesting one — it's not matching a single event, it's correlating a *pattern* across multiple events from the same source IP within a time window, which is a step closer to how real detection engineering works than simple one-to-one field matching.

## Proof it works

A real attack chain, run from `attacker-01` against the honeypot, captured start to finish:

**1. The honeypot looks convincing enough to interact with**

![Fake login shell](screenshots/09-ssh-2222-fake-login.png)

**2. Cowrie logs every action as structured JSON in real time**

![Live JSON log](screenshots/09-live-json-log-tail.png)

**3. The Wazuh agent registers and connects to the manager**

![Agent registration](screenshots/11-agent-auth-valid-key.png)

**4. Custom rules get loaded on the manager**

![local_rules.xml created](screenshots/12-local-rules-xml-created.png)

**5. The systemd service runs Cowrie persistently, surviving reboots**

![Fixed systemd unit](screenshots/07-systemd-unit-file-fixed.png)

More screenshots covering every build phase are in [`screenshots/`](screenshots/).

## Build phases

The full step-by-step build — every command, every config file, why each piece exists — is documented as a runbook: [`docs/runbook.md`](docs/runbook.md). Rough shape:

1. Plan the topology (3 isolated VMs)
2. Create a dedicated, unprivileged `cowrie` user
3. Install Cowrie into its own Python virtualenv
4. Configure Cowrie (hostname, listener, JSON logging)
5. Expose port 22 via iptables redirect (real SSH moved to :2022 first)
6. Lock the network down with `ufw` (deny-by-default, only what's needed open)
7. Run Cowrie as a systemd service
8. Rotate logs with `logrotate`
9. Start it and verify locally
10. Install the Wazuh manager (indexer + manager + dashboard, all-in-one)
11. Install and register the Wazuh agent on the honeypot
12. Write and load custom alerting rules
13. Prove it end to end with a real simulated attack
14. Build an OpenSearch Dashboards view
15. Ongoing care (log rotation, patching, re-checking firewall rules)

## Real bugs found and fixed along the way

Building this surfaced several gaps in the common Cowrie + Wazuh writeups that are worth calling out — this is the actual debugging trail, not a sanitized "it just worked" narrative:

- **`ufw` rules silently doing nothing** — rules scoped to a literal `eth0` interface name that didn't exist on the VM (the real one was `enp0s1`). No error, just traffic that never matched — a good reminder to always verify assumed values with `ip a` rather than copy-pasting example interface names.
- **`systemd` unit pointing at a launcher that doesn't exist** — `pip install -e .` generates its console-script entry point inside the **virtualenv's** own `bin/`, not the repo's `bin/`. Fixed by pointing `ExecStart`/`ExecStop` at `cowrie-env/bin/cowrie`.
- **`twistd: command not found` despite the binary existing** — systemd's default minimal `PATH` doesn't include a venv's `bin/` directory, so Cowrie's own internal `os.execvp('twistd', ...)` call failed. Fixed with an explicit `Environment="PATH=..."` line in the unit file.
- **Missing entirely: installing the Wazuh manager itself** — most tutorials jump straight from "install the agent" to "register the agent," silently assuming a manager is already running somewhere. Without it, `agent-auth` fails with "Unable to connect to enrollment service."
- **`ossec.conf`'s unsubstituted `MANAGER_IP` placeholder** — the shipped default config has a literal placeholder string in the `<server><address>` block that has to be manually replaced, or the agent refuses to start.
- **Wazuh's default rule engine doesn't support PCRE-style escapes** — a rule using `\+` in a field regex needs `type="pcre2"` explicitly added to the `<field>` tag, or `wazuh-analysisd` refuses to load the whole rules file.

## Tech stack

Cowrie (SSH/Telnet honeypot) · Wazuh 4.14 (manager, indexer, agent, OpenSearch Dashboards) · Ubuntu Server 24.04 · UTM (Apple Virtualization) · iptables / ufw · systemd

## Disclaimer

Built and run entirely on an isolated, non-internet-facing virtual network for personal learning. Not deployed against any production or real-internet-facing system. Anything the honeypot captures is treated as hostile and never executed outside a sandboxed, air-gapped analysis environment.
