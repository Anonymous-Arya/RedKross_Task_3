# AI-Enabled Fileless Malware Research

> RedKross Research Foundation | Cybersecurity Malware Research Internship | Milestone Task 3
> Author: **[Your Name]** | Student ID: **[Your ID]** | Date: December 2026

## 1. Project Overview
This repository documents **defensive research** on four malware classes that combine *fileless* techniques with an *AI layer* (an LLM or ML component used for adaptive decisions, command generation or evasion):

| # | Topic | Where the malware lives | Doc |
|---|-------|-------------------------|-----|
| 1 | AI Registry-Resident Fileless Malware | Windows Registry values + in-memory execution | [docs/01](docs/01_registry_resident_fileless.md) |
| 2 | AI In-Memory Credential Stealer | Process memory (LSASS, browsers) | [docs/02](docs/02_inmemory_credential_stealer.md) |
| 3 | AI Fileless Backdoor | Memory + WMI / registry / task config | [docs/03](docs/03_fileless_backdoor.md) |
| 4 | AI Browser-Process Resident Malware | Browser process, extensions, debug port | [docs/04](docs/04_browser_process_resident.md) |

**No functional malware is included.** The repo contains analysis, kill chains, IoCs, detection rules and read-only hunting scripts only.

## 2. Evidence Labels (used throughout)
- **[Observed]** - technique seen in real, publicly documented campaigns.
- **[Emerging]** - AI use reported by vendors/CERTs, often experimental.
- **[Conceptual]** - hypothetical variant built by combining known techniques; no public evidence.

## 3. Architecture of the Research

```
 Threat modelling  ->  Behaviour analysis  ->  Telemetry mapping  ->  Detection rules  ->  Validation  ->  Mitigation
 (docs/, kill chains)  (per-topic docs)       (Sysmon/ETW IDs)       (YARA + Sigma)       (scripts/)      (docs/mitigations.md)
```

Generic model of an AI-enabled fileless threat:

```
 Initial access -> In-memory loader -> [AI decision layer] -> Capability module -> Persistence (registry/WMI) -> C2 / exfil
                                        (LLM API or local model:
                                         what to run, what to steal,
                                         how to evade)
```

## 4. Repository Structure
```
README.md
docs/        topic analyses, kill_chains.md, mitigations.md
iocs/        behavioural indicators of compromise
detection/   yara/ (1 file, 4 rules)  sigma/ (8 rules)
scripts/     registry_hunt.ps1 (read-only), sysmon_triage.py + sample_events.jsonl
```

## 5. How to Use
1. Read the four topic docs, then `docs/kill_chains.md`.
2. Load the Sigma rules into your SIEM (convert with `sigma-cli`) and the YARA rules into your scanner.
3. In an **isolated lab VM**, run `python scripts/sysmon_triage.py scripts/sample_events.jsonl` to see the detection logic fire on synthetic events.
4. Run `scripts/registry_hunt.ps1` on a test Windows VM to list suspicious registry values (read-only).

## 6. Ethics & Safety
All work was done conceptually or in an authorised, isolated lab. No samples, credentials or live infrastructure are included.
