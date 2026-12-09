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

All activities were performed within a controlled, simulated lab environment.
