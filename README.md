# Securing the Disconnected
### Benchmarking Intrusion Detection Under Remote Territory Network Conditions

## Overview

Free, industry-standard intrusion detection tools like Suricata are widely deployed on the assumption that "installed = protected." This project tests that assumption directly, under conditions that matter for the Northern Territory specifically: small organisations (remote clinics, councils, mining and agriculture sites) running on constrained hardware, often behind slow, high-latency satellite links, without a dedicated security team to configure and maintain their tooling.

**Research question:** How well does a free, industry-standard IDS (Suricata) actually detect common reconnaissance activity when run close to how an under-resourced organisation would really deploy it — and how does that performance change once you add the network conditions (latency, packet loss, low bandwidth) typical of remote NT connectivity?

We're comparing three conditions head to head:
- **Suricata, left untouched** (default configuration, as most under-resourced orgs would run it)
- **Suricata, properly tuned** by someone who understands its rule set
- **A lightweight custom detector**, purpose-built to avoid the blind spots this project has already uncovered in the default tool

## Lab architecture

All testing happens inside a fully isolated virtual lab — no traffic ever leaves the private test network:

| VM | Role | OS |
|---|---|---|
| Attacker | Runs simulated attacks (nmap, Hydra, hping3) | Kali Linux |
| Target | The "victim" server (SSH + FTP) | Rocky Linux |
| IDS host | Runs Suricata (and later, the custom detector) | Ubuntu (Wazuh manager base) |

All three sit on an isolated `192.168.50.0/24` network segment, disconnected from the internet during actual test runs.

## Findings so far

### 1. Lab validated end-to-end

Network interfaces confirmed, attack tooling confirmed present on Kali (`nmap`, `hydra`, `hping3`), and target services (`sshd`, `vsftpd`) confirmed running on Rocky.

![Wazuh manager network interfaces and Suricata config test](docs/screenshots/01-wazuh-manager-network-interfaces.png)
![Kali attack tools confirmed installed](docs/screenshots/02-kali-attack-tools-confirmed.png)
![Rocky target services running](docs/screenshots/03-rocky-target-services-running.png)

Suricata's alerting pipeline was independently confirmed working end-to-end using the standard validation test (triggering the well-known `GPL ATTACK_RESPONSE id check returned root` signature against a local test HTTP response) — ruling out a broken lab before drawing any conclusions from the actual experiment.

### 2. Default Suricata missed a standard port scan entirely

A completely ordinary `nmap -sS` SYN scan was run against the target. Despite Suricata running with a fully updated, current Emerging Threats Open ruleset (52,000+ signatures loaded, 375 of them in the SCAN category), **zero alerts were generated.**

![Baseline nmap scan against the target](docs/screenshots/04-nmap-scan-baseline.png)
![Suricata generates no alert under default configuration](docs/screenshots/05-suricata-no-alert-default-config.png)

### 3. Root cause identified

Inspecting the loaded ruleset directly showed two compounding issues:
- The specific Nmap-detection signatures (`ET SCAN NMAP -sS window ...`, `GPL SCAN nmap ...`) were **commented out — disabled by default** in the ruleset as shipped.
- Even enabled, those signatures are scoped `$EXTERNAL_NET -> $HOME_NET` — i.e. they only fire on traffic assumed to originate *outside* the network. Since both attacker and target sat inside the same private `192.168.50.0/24` range under Suricata's default `HOME_NET` definition, the attacker was itself being classified as "internal," making the signatures structurally unable to fire regardless of whether they were enabled.

### 4. Tuned configuration retested — still no detection

The scan-detection signatures were enabled, and `HOME_NET` was corrected so the target was properly treated as the protected zone and the attacker as external.

![Fixing the HOME_NET zone definition and re-enabling scan rules](docs/screenshots/06-suricata-tuning-homenet-fix.png)
![Retesting the scan after tuning](docs/screenshots/07-nmap-scan-retest-after-tuning.png)
![Suricata still generates no alert after tuning](docs/screenshots/08-suricata-still-no-alert-after-tuning.png)

Despite both fixes, the scan was **still not detected** — a third, deeper issue remained.

### 5. Root cause #3 — the running process wasn't listening on the right interface at all

A live packet capture (`tcpdump`) confirmed Nmap's SYN packets were arriving with `win 1024` — an *exact* match for the enabled `ET SCAN NMAP -sS window 1024` signature — which ruled out signature staleness as the explanation and raised the real question: if the rule should match, why wasn't it firing?

The answer: Suricata is managed by a **systemd service** (`suricata.service`) configured to auto-restart. Every time the engine was manually restarted with the correct `-i ens37` flag during testing, systemd silently killed that process and relaunched its own default-configured instance in the background — one bound to `eth0`, an interface that **does not exist** on this VM (its real interfaces are `ens33` and `ens37`). The restart counter had silently climbed to 26 by the time this was caught. Every earlier "no detection" result was real, but for a reason unrelated to the rules or zoning: the actual running engine was never seeing the lab's traffic in the first place.

### 6. Fix confirmed — detection now works

The interface was corrected in `suricata.yaml`'s `af-packet` section and the service restarted properly through systemd rather than fought against manually:

![Correcting the interface and restarting via systemd](docs/screenshots/09-interface-fix-and-service-restart.png)
![Final validation scan](docs/screenshots/10-final-nmap-scan.png)
![Suricata now correctly detects the scan — six alerts fired](docs/screenshots/11-suricata-detection-confirmed.png)

The same `nmap -sS` scan now triggers **six real alerts**, including the predicted `ET SCAN NMAP -sS window 1024` signature and five further "suspicious inbound" alerts for ports the scan happened to touch (MySQL, VNC, PostgreSQL, Oracle, MSSQL). The tuned configuration is now a confirmed, working, reproducible baseline.

## Why this matters

The "default Suricata missed the scan" result turned out to have **three independent, compounding causes**: disabled detection rules, a network-zone definition that made internal reconnaissance invisible, and a background service silently overriding configuration changes to listen on a non-existent interface. Any single one of these would have been enough to cause a miss; together, they represent exactly the kind of layered, easy-to-get-wrong deployment complexity a small organisation without a dedicated security administrator would struggle to fully diagnose — a properly working IDS deployment has more failure points than "install it and it works." That's the real motivating case for this project: even once the "obvious" problems are fixed, getting free security tooling to actually work takes real expertise most under-resourced sites don't have on staff.

## Next steps

- [x] Confirm root cause of missed detection (three compounding issues — see Findings)
- [ ] Add second attack scenario: Hydra brute-force against SSH
- [ ] Add third attack scenario: periodic beacon-style traffic
- [ ] Build the lightweight custom detector (Scapy + flow-feature anomaly detection)
- [ ] Simulate NT network conditions (`tc netem`) — baseline / moderate (LEO satellite) / severe (GEO satellite, ~600–750ms latency, modelled on NBN Sky Muster)
- [ ] Run full comparison matrix: 2+ tools × 3 network profiles × 3 attack types
- [ ] Analyze results, build the final comparison chart and write-up

## Ethics & safety note

All attack simulation (nmap, Hydra, hping3) runs exclusively inside an isolated virtual lab with no route to the internet or any production system. No tools or techniques here are directed at any system outside this controlled environment.
