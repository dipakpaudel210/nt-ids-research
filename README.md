# Securing the Disconnected
### Benchmarking Intrusion Detection Under Remote Territory Network Conditions

**CDU IT Code Fair 2026 — Three Minutes, One Big Idea research competition**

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

Despite both fixes, the scan was **still not detected**.

### 5. Working hypothesis — signature staleness

The remaining `-sS` signatures match on an *exact* TCP window size (e.g. `window:2048`, `window:1024`), values that reflect Nmap's behaviour circa 2010, when these signatures were written. Nmap 7.95 (the current version used in testing) very likely no longer produces those exact legacy window values, meaning even a fully enabled, correctly zoned, purpose-built signature can still miss a real scan simply because the scanning tool's fingerprint has drifted from what a 15-year-old rule expects.

**Next validation step:** a live packet capture (`tcpdump`) to confirm the actual TCP window size Nmap 7.95 sends, compared against the hardcoded values the rules require — turning this from a hypothesis into direct evidence.

## Why this matters

This is not a lab-configuration mistake — it's a real, demonstrated gap in how a widely-deployed, free, "industry standard" tool performs when run the way an under-resourced organisation actually would run it: installed, updated, and largely left alone. That's directly relevant to the kind of remote NT infrastructure (clinics, councils, small operations) this project is aimed at, and it's the motivating case for building a lightweight, purpose-built detector rather than assuming an off-the-shelf tool is sufficient.

## Next steps

- [ ] Confirm the TCP window-size hypothesis via packet capture
- [ ] Add second attack scenario: Hydra brute-force against SSH
- [ ] Add third attack scenario: periodic beacon-style traffic
- [ ] Build the lightweight custom detector (Scapy + flow-feature anomaly detection)
- [ ] Simulate NT network conditions (`tc netem`) — baseline / moderate (LEO satellite) / severe (GEO satellite, ~600–750ms latency, modelled on NBN Sky Muster)
- [ ] Run full comparison matrix: 2+ tools × 3 network profiles × 3 attack types
- [ ] Analyze results, build the final comparison chart for the 3MT presentation

## Competition context

Built for CDU's **Three Minutes, One Big Idea** research competition (inspired by the international 3 Minute Thesis format). Submission deadline: **20 Oct 2026**. First Round: **22 Oct 2026**. Final Round: **5 Nov 2026**, CDU IT Code Fair.

## Ethics & safety note

All attack simulation (nmap, Hydra, hping3) runs exclusively inside an isolated virtual lab with no route to the internet or any production system. No tools or techniques here are directed at any system outside this controlled environment.
