# Linux File Integrity Monitoring (FIM) Lab

**Date:** December 8, 2026  
**Author:** Joshua Langley  
**Category:** Cybersecurity | Digital Forensics | Incident Response

## Overview

This hands-on lab demonstrates how Linux commands and SHA-256 hashing can be used to detect unauthorized file modifications, deletions, and creations within a simulated environment.

## Objectives

- Establish a file integrity baseline.
- Generate and verify SHA-256 hashes.
- Simulate unauthorized configuration changes.
- Detect and investigate integrity violations.
- Collect and preserve investigation evidence.

## Tools and Commands

- Linux
- Bash
- `sha256sum` – Generate cryptographic file hashes.
- `sha256sum -c` – Verify hashes against an established baseline.
- `diff -u` – Compare original and current file snapshots.
- `tee` – Display and save investigation output.
- `ls -l` – Review file permissions, ownership, and timestamps.

## Lab Process

1. Created a simulated Linux environment containing three security configuration files.
2. Generated SHA-256 hashes to establish a baseline.
3. Verified that all original files passed integrity checks.
4. Simulated unauthorized changes by modifying, deleting, and creating files.
5. Compared the current environment against the original baseline.
6. Collected investigation logs and documented the findings.

## Results

| File | Status | Finding |
|---|---|---|
| sshd_config | Modified | Root login configuration changed from no to yes. |
| security.conf | Deleted | Simulated firewall configuration removed. |
| rogue.conf | Created | Unauthorized configuration file introduced. |
| users.conf | Unchanged | Original file integrity maintained. |

All three simulated unauthorized changes were successfully identified through hash verification and snapshot comparison.

## Lessons Learned

- SHA-256 hashing provides a reliable method for verifying file integrity against a trusted baseline.
- Even minor file modifications produce different cryptographic hashes.
- Baseline hash verification alone does not detect newly created files.
- Comparing snapshots provides additional visibility into unauthorized activity.
- Security baselines must be protected against unauthorized modification.
- Linux troubleshooting and command accuracy are important during security investigations.

## Future Improvements

- Automate integrity checks using Bash scripting.
- Generate timestamped security alerts.
- Schedule recurring integrity scans.
- Integrate monitoring with a SIEM platform such as Wazuh.

## Conclusion

This lab strengthened my practical understanding of Linux, cryptographic hashing, file integrity monitoring, and digital forensic investigation. It also demonstrated how foundational Linux utilities can be used to identify unauthorized changes and collect evidence during a security incident.

# Incident Report — Simulated Linux File Integrity Violation

## 1. Incident record

| Field | Details |
| --- | --- |
| Incident ID | FIM-2026-1208-01 (lab-assigned) |
| Date | December 8, 2026 |
| Analyst | Joshua Langley |
| Incident type | Simulated unauthorized file modification, deletion and creation |
| Environment | Isolated Linux lab directory containing mock configuration files |
| Exercise status | Detection and evidence collection completed |
| Overall illustrative severity | High |
| Production impact | None; no live services or accounts were modified |

## 2. Executive summary

A controlled file integrity monitoring exercise was performed to evaluate whether SHA-256 checksum verification and file snapshot comparison could detect unauthorized changes to security-related files. A verified baseline containing three files was established before the simulated incident.

The subsequent investigation confirmed one deleted file, one modified file, one newly created file and one unchanged file. The checksum verification detected the deletion and modification; comparison of the original and current snapshots identified the unexpected new file. Verification results and snapshot differences were recorded for review.

The exercise successfully demonstrated integrity violation detection. No real intrusion, unauthorized access, firewall failure or data compromise was established.

## 3. Scope and timeline

Scope: `~/labs/files-integrity-lab/monitored/` and its associated `evidence/` directory. The mock files were intentionally changed by the analyst for this exercise.

All times below are local Eastern Standard Time (UTC-05:00), based on the terminal screenshot and file timestamps. Minute-level events are approximate where exact times are not visible.

| Date / time | Activity | Evidence |
| --- | --- | --- |
| Dec 8, 20:18:03 | Final pre-incident checksum manifest generated | Baseline timestamp in unified diff |
| After 20:18, before 20:21 | Three original files verified successfully; simulated changes then introduced | [Baseline and simulation screenshot](Screenshot2.png) |
| Dec 8, 20:21 | Checksum verification output saved | `verification.log` modification time |
| Dec 8, 20:21:41 | Current checksum manifest generated | Current snapshot timestamp in unified diff |
| Dec 8, 20:22 | Snapshot differences saved | `changes.diff` modification time |

An earlier setup attempt involved filename and redirection errors. The final baseline was rebuilt and all three files were verified before the recorded simulation. The earlier `baseline.sha56` file is not used as the authoritative baseline.

## 4. Technical findings

### Finding 1 — Deleted security configuration

- **File:** `monitored/security.conf`
- **Original contents:** `firewall=enabled`
- **Observed result:** `FAILED open or read`; terminal also reported `No such file or directory`.
- **Analysis:** Present in the baseline but absent from the current snapshot. The file was intentionally deleted during the simulation.
- **Potential impact:** Loss of a real security configuration could affect control availability or behavior, depending on the application. No operational firewall impact occurred here.
- **Illustrative severity:** High.

### Finding 2 — Modified SSH configuration

- **File:** `monitored/sshd_config`
- **Original contents:** `PermitRootLogin no`
- **Modified contents:** `PermitRootLogin yes`
- **Observed result:** `FAILED`; original and current SHA-256 hashes differ.
- **Analysis:** The file remains present but its contents were modified.
- **Potential impact:** If applied to a live SSH service, permitting root login could increase exposure to privileged access, depending on the effective configuration and authentication controls. No live SSH configuration was modified or reloaded in this exercise.
- **Illustrative severity:** High.

### Finding 3 — Unexpected file creation

- **File:** `monitored/rogue.conf`
- **Contents:** `unauthorized account`
- **Observed result:** Present in current snapshot; absent from baseline.
- **Analysis:** The original checksum verification did not report the file because it only checks listed entries. Snapshot comparison detected its creation.
- **Potential impact:** Unexpected files may indicate unauthorized changes, persistence attempts or policy violations, depending on their contents and whether an application uses them. No actual account was created and no persistence was demonstrated here.
- **Illustrative severity:** Medium.

### Finding 4 — Unchanged user configuration

- **File:** `monitored/users.conf`
- **Contents:** `admin:authorized`
- **Observed result:** `OK`; matching hashes in both manifests.
- **Analysis:** No content change was detected for this file at the time of verification. This does not establish that all user accounts, permissions or system activity were unchanged.
- **Illustrative severity:** None.

## 5. File hash evidence

SHA-256 values below are transcribed from the supplied terminal screenshots. A missing value indicates the file was absent from that snapshot. The digests can also be reproduced from the mock file contents documented in the README, including the trailing newline written by `echo`.

| File | Baseline SHA-256 | Current SHA-256 |
| --- | --- | --- |
| `security.conf` | `f9906af395d0ee704a68d793b52136ba5a2539b58b92fb5187c9cf5e0a0a3127` | Absent |
| `sshd_config` | `44c91857f34b1ec68e246ebcbad66c4b9380b41c3490c719bdfd6696ba7b40b5` | `e7be8a5b180550215af6a66239c484957fea9f7f8102b15185b0361b53c30657` |
| `rogue.conf` | Absent | `e7159ec2361a411c12f67bf38f6d3f0776ebf26582f2277d9e5f7264031a47f1` |
| `users.conf` | `5ce461ba0d604d91af3aba39e29a69d27032e58fb20f8863056efd5affdb7130` | `5ce461ba0d604d91af3aba39e29a69d27032e58fb20f8863056efd5affdb7130` |

## 6. Investigation evidence inventory

| Artifact | Recorded purpose |
| --- | --- |
| `evidence/baseline.sha256` | Original verified file checksums |
| `evidence/current.sha256` | Current file checksums following simulation |
| `evidence/verification.log` | Checksum verification output and errors |
| `evidence/changes.diff` | Original and current snapshot differences |
| [Setup screenshot](Screenshot1.png) | Environment creation and initial troubleshooting |
| [Baseline screenshot](Screenshot2.png) | Successful verification and simulated changes |
| [Investigation screenshot](Screenshot3.png) | Detection, comparison and evidence inventory |

![Final investigation evidence](Screenshot3.png)

The exercise retained local evidence artifacts. The original raw evidence files should be copied from the lab machine for the portfolio; the screenshots are not a substitute for those originals. Formal evidence hashing, access logging and chain-of-custody documentation were not performed.

## 7. Root cause and impact assessment

**Root cause:** The analyst deliberately changed the mock files as part of a controlled simulation. In a real incident, checksum mismatches alone would not establish the actor, cause, intent or time of modification. Additional authentication logs, file metadata, process records and other telemetry would be necessary.

**Observed impact:** Integrity of two original mock files was affected, and an unexpected file appeared. The remaining original file matched its baseline. No confidentiality breach, production service disruption or actual privilege escalation was observed.

## 8. Recommended response and remediation

For an analogous real-world incident, the following actions would be appropriate, subject to organizational incident response procedures:

1. Preserve relevant file copies, baseline records, logs and metadata before remediation.
2. Investigate whether the changes were authorized, including review of change tickets and privileged access records.
3. Assess exposure and contain affected systems when warranted.
4. Restore deleted or modified configurations from a verified, trusted source and quarantine unexpected files as appropriate after evidence preservation.
5. Recheck file integrity and validate the affected services and security controls.
6. Document root cause, strengthen baseline protection and implement alerting for future unauthorized changes.

These steps are recommendations. Containment, restoration, eradication and post-restoration verification were not executed as part of the documented lab.

## 9. Closure and lessons learned

The exercise achieved its detection and evidence-collection objectives. All three planned unauthorized changes were identified. The most important lesson was that checking existing hashes is not sufficient to identify newly created files; a separate inventory or snapshot comparison is necessary.

A protected baseline, automated monitoring, explicit error handling and centralized logging would improve the reliability of this method in a larger environment. The lab remains a manual simulation and does not establish the effectiveness of a production FIM deployment.
