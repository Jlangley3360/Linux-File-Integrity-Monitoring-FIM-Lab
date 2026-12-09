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

# Security Incident Report – File Integrity Violation

## Incident Information

- **Incident ID:** INC-001
- **Date:** December 8, 2026
- **Analyst:** Joshua Langley
- **Incident Type:** Unauthorized File Modification
- **Simulated Severity:** High
- **Environment:** Linux Cybersecurity Lab
- **Status:** Investigation Complete

## Executive Summary

A simulated security incident was conducted within a controlled Linux environment to evaluate the effectiveness of SHA-256 hashing and file integrity monitoring.

During the investigation, three unauthorized changes were identified involving the modification of an SSH configuration file, deletion of a firewall configuration file, and creation of an unauthorized configuration file.

## Incident Timeline

| Time (EST) | Event |
|---|---|
| 8:18 PM | Original file integrity baseline established. |
| After 8:18 PM | Unauthorized file changes simulated. |
| 8:21 PM | Integrity violations detected and verification results recorded. |
| 8:21 PM | Current file snapshot generated. |
| 8:22 PM | Baseline comparison and investigation evidence saved. |

## Technical Findings

### Finding 1: Unauthorized SSH Configuration Modification

- **Affected File:** sshd_config
- **Severity:** High
- **Description:** The simulated PermitRootLogin setting was changed from no to yes.
- **Detection Method:** SHA-256 checksum mismatch.
- **Potential Impact:** If applied to a production SSH service, this change could increase the risk of unauthorized privileged access.

### Finding 2: Security Configuration Deletion

- **Affected File:** security.conf
- **Severity:** High
- **Description:** The simulated firewall configuration file was deleted.
- **Detection Method:** File integrity verification returned a failed read error.
- **Potential Impact:** Loss of security configuration or disruption of protective controls in a production environment.

### Finding 3: Unauthorized File Creation

- **Affected File:** rogue.conf
- **Severity:** Medium
- **Description:** An unauthorized configuration file containing simulated account information was created.
- **Detection Method:** Comparison of baseline and current file snapshots.
- **Potential Impact:** Potential unauthorized configuration changes or persistence if associated with an active service.

### Finding 4: Unchanged File

- **Affected File:** users.conf
- **Status:** Integrity Verified
- **Description:** The file maintained its original SHA-256 hash. No content modifications were detected.

## Evidence Collected

- baseline.sha256 – Original file integrity baseline.
- current.sha256 – Post-incident file snapshot.
- verification.log – Integrity verification results.
- changes.diff – Comparison of original and current file hashes.
- Terminal screenshots documenting the investigation.

## Recommended Remediation

1. Preserve investigation evidence.
2. Restore modified configurations from trusted backups.
3. Recover deleted security configuration files.
4. Investigate and remove unauthorized files.
5. Restrict write permissions on critical configuration files.
6. Protect security baselines from unauthorized modification.
7. Implement automated file integrity monitoring.
8. Forward integrity alerts to a centralized SIEM platform.

## MITRE ATT&CK Relevance

The simulated activity demonstrates concepts associated with:

- **T1565.001:** Stored Data Manipulation
- **T1070.004:** File Deletion
- **T1562.001:** Impair Defenses

These mappings are illustrative of potential adversary behavior rather than confirmed attack techniques.

## Conclusion

The investigation successfully identified all three simulated unauthorized changes using SHA-256 hash verification and file snapshot comparison.

The results demonstrate the importance of file integrity monitoring, security baseline protection, and forensic evidence collection in cybersecurity operations.

No production systems were affected. Remediation and automated monitoring were recommended but not implemented as part of this lab.

All activities were performed within a controlled, simulated lab environment.
