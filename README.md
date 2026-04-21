# Identity and Access Management Hands-on Labs 1 to 12

This repository contains the documentation package for an Identity and Access Management (IAM) lab submission covering Linux-focused hands-on exercises from Lab 1 through Lab 12. The work centers on core IAM administration tasks such as sudo delegation, password policy enforcement, account aging, breach-aware password checking, privileged file auditing, ACL-based sharing, and SELinux type enforcement.

The submission is primarily documentation and evidence rather than source code. Its main purpose is to show the lab scope, the environments used, the commands followed, the adaptations made where platform differences existed, and the screenshots captured during execution.

## Submission Information

- **Student:** KEWANAGANG MUHAMMED NURDIN
- **Matricule:** UBA25EP109
- **Course:** Identity and Access Management
- **Lecturer:** Prof. Tchakounte Franklin

## Repository Contents

```text
.
|-- assets/
|   |-- report-evidence/
|   `-- screenshots-evidence/
|-- Linux_IAM_Lab_1_to_12_Report.pdf
|-- screenshots.pdf
`-- README.md
```

### Files

- `Linux_IAM_Lab_1_to_12_Report.pdf`  
  Main lab report containing the write-up for Labs 1 to 12, including objectives, commands, observations, adaptation notes, and conclusion.

- `screenshots.pdf`  
  Supporting visual evidence captured from the lab environment. Some screenshots are composite views of multiple related steps.

- `assets/report-evidence/`  
  Cropped PNG evidence pages extracted from the main lab report PDF.

- `assets/screenshots-evidence/`  
  Cropped PNG pages extracted from `screenshots.pdf` so they can render directly inside this README.

- `README.md`  
  This guide, intended to help a reviewer quickly understand the structure and content of the submission.

## Visual Evidence Gallery

The images below were extracted from the original PDF files and saved as PNGs so they can be viewed directly inside this README. Blank pages and non-image-only pages were omitted from the extracted gallery.

### Extracted from `Linux_IAM_Lab_1_to_12_Report.pdf`

<details open>
<summary><strong>Report Evidence Pages</strong></summary>

<p><strong>Report page 4</strong></p>
<p><img src="assets/report-evidence/linux-iam-lab-1-to-12-report-page-04.png" alt="Extracted evidence from report page 4" width="900"></p>

<p><strong>Report page 6</strong></p>
<p><img src="assets/report-evidence/linux-iam-lab-1-to-12-report-page-06.png" alt="Extracted evidence from report page 6" width="900"></p>

<p><strong>Report page 7</strong></p>
<p><img src="assets/report-evidence/linux-iam-lab-1-to-12-report-page-07.png" alt="Extracted evidence from report page 7" width="900"></p>

<p><strong>Report page 9</strong></p>
<p><img src="assets/report-evidence/linux-iam-lab-1-to-12-report-page-09.png" alt="Extracted evidence from report page 9" width="900"></p>

<p><strong>Report page 13</strong></p>
<p><img src="assets/report-evidence/linux-iam-lab-1-to-12-report-page-13.png" alt="Extracted evidence from report page 13" width="900"></p>

<p><strong>Report page 14</strong></p>
<p><img src="assets/report-evidence/linux-iam-lab-1-to-12-report-page-14.png" alt="Extracted evidence from report page 14" width="900"></p>

<p><strong>Report page 19</strong></p>
<p><img src="assets/report-evidence/linux-iam-lab-1-to-12-report-page-19.png" alt="Extracted evidence from report page 19" width="900"></p>

<p><strong>Report page 21</strong></p>
<p><img src="assets/report-evidence/linux-iam-lab-1-to-12-report-page-21.png" alt="Extracted evidence from report page 21" width="900"></p>

</details>

### Extracted from `screenshots.pdf`

<details open>
<summary><strong>Screenshots PDF Pages</strong></summary>

<p><strong>Screenshots page 2</strong></p>
<p><img src="assets/screenshots-evidence/screenshots-page-02.png" alt="Extracted screenshots page 2" width="900"></p>

<p><strong>Screenshots page 3</strong></p>
<p><img src="assets/screenshots-evidence/screenshots-page-03.png" alt="Extracted screenshots page 3" width="900"></p>

<p><strong>Screenshots page 4</strong></p>
<p><img src="assets/screenshots-evidence/screenshots-page-04.png" alt="Extracted screenshots page 4" width="900"></p>

<p><strong>Screenshots page 5</strong></p>
<p><img src="assets/screenshots-evidence/screenshots-page-05.png" alt="Extracted screenshots page 5" width="900"></p>

</details>

## Overview

The lab series explores practical IAM controls in Linux administration. Across the 12 exercises, the submission demonstrates or documents the following themes:

- least privilege and delegated administration with `sudo`
- authentication hardening through sudo timer control
- encrypted home directory concepts
- password complexity enforcement using PAM quality rules
- password aging and account life-cycle management
- breached-password detection using the Pwned Passwords API
- login lockout policy concepts with `pam_tally2`
- centralized and distributed identity management
- SUID and SGID audit practices
- filesystem protection using `chattr` and `lsattr`
- controlled collaboration with groups and ACLs
- mandatory access control with SELinux type labels

## Environment and Tools Used

### Primary Environment

- **Main working platform:** Kali Linux in Oracle VirtualBox

### Target Platforms Referenced by the Lab Sheet

- Ubuntu 22.04
- AlmaLinux 9
- CentOS 7/8/9

### Main Tools and Commands

- `sudo`, `visudo`
- `useradd`, `adduser`, `usermod`, `passwd`, `chage`
- `ecryptfs-utils`
- `libpam-pwquality`
- `curl`
- `find`
- `chattr`, `lsattr`
- `setfacl`, `getfacl`
- VirtualBox snapshots

## Important Note on Adaptation

Several labs in the original handout were written for distributions other than the available Kali Linux VM. Where exact one-to-one execution was not possible, equivalent Linux administrative techniques were used and the differences were documented clearly in the report.

This means the submission should be read as:

- a record of what was **fully demonstrated**
- a record of what was **adapted faithfully**
- a record of what was **documented honestly when platform support was unavailable**

That distinction matters in labs involving `eCryptfs`, `pam_tally2`, FreeIPA/AdSys, and SELinux, all of which can depend strongly on the underlying distribution and installed services.

## Lab-by-Lab Summary

| Lab | Topic | Core IAM / Security Idea | Outcome |
|---|---|---|---|
| 1 | Assigning Limited Sudo Privileges | Least privilege through delegated administrative access | Completed on Kali using local test users and a `sysadmins` group |
| 2 | Disabling the Sudo Timer | Hardening privileged execution by removing cached authentication | Completed by setting `Defaults timestamp_timeout=0` |
| 3 | Creating an Encrypted Home Directory with `adduser` | Protecting user data through home-directory encryption | Partially completed; process documented, but Kali lacked full `eCryptfs` support |
| 4 | Setting Password Complexity Criteria | Enforcing strong passwords centrally through PAM quality policy | Documented with correct workflow using `libpam-pwquality` |
| 5 | Setting Account and Password Expiry Data | Account life-cycle and password-aging control | Substantially achieved using `chage` and account status inspection |
| 6 | Detecting Compromised Passwords | Checking candidate passwords against known breach data | Documented workflow using the Pwned Passwords API and helper script |
| 7 | Configuring `pam_tally2` | Temporary account lockout after repeated failures | Platform-specific process documented for CentOS-style PAM configuration |
| 8 | Distributed Identity Management | Centralized user, policy, and authentication management | Architecture-oriented documentation for FreeIPA and AdSys workflows |
| 9 | Searching for SUID and SGID Files | Auditing privileged executables for security risk | Documented scan-and-compare procedure using `find` |
| 10 | Using File Attributes with `chattr` and `lsattr` | Filesystem-level protection beyond normal permissions | Successfully demonstrated with immutable file behavior |
| 11 | Creating a Shared Group Directory | Controlled collaboration using groups, ACLs, SGID, and sticky-bit concepts | Adapted demonstration using ACLs and group-based access on Kali |
| 12 | SELinux Type Enforcement | Mandatory access control using type labels | Correct CentOS/AlmaLinux workflow documented, including `chcon` and `restorecon` |

## Per-Lab Highlights

### Lab 1: Assigning Limited Sudo Privileges

- Created local test users such as `alice`, `bob`, `intern`, and `tempuser`
- Created a `sysadmins` group
- Used `visudo` to delegate sudo permissions safely
- Verified privileges with `sudo -l -U alice`

### Lab 2: Disabling the Sudo Timer

- Edited `sudoers` safely with `visudo`
- Applied `Defaults timestamp_timeout=0`
- Demonstrated the principle that every privileged action should require fresh authentication

### Lab 3: Encrypted Home Directory

- Attempted the Ubuntu-style encrypted home workflow
- Installed `ecryptfs-utils`, `rsync`, and `lsof`
- Documented failure points:
  - `adduser --encrypt-home` unsupported in the available environment
  - `eCryptfs` kernel module unavailable on the running Kali kernel

### Lab 4: Password Complexity

- Installed `libpam-pwquality`
- Applied policy controls such as:
  - `minlen = 19`
  - `minclass = 3`
  - `maxclassrepeat = 5`
- Tested weak and stronger password patterns to demonstrate policy intent

### Lab 5: Account and Password Expiry

- Used `chage -l` to inspect aging policy
- Applied `chage -M 90 -W 7 alice`
- Used `passwd -S` to inspect account state
- Included supporting administrative handling of a test user account

### Lab 6: Compromised Password Detection

- Queried the Pwned Passwords API using SHA-1 hash prefix matching
- Used the lecturer-provided helper script `pwnedpasswords.sh`
- Documented the principle that a password may appear strong but still be unsafe if it has already been exposed in public breaches

### Lab 7: `pam_tally2` Lockout Policy

- Recorded the expected CentOS 7 workflow
- Included the lockout rule:

```text
auth required pam_tally2.so deny=4 even_deny_root unlock_time=1200
```

- Documented reset and review steps with `pam_tally2`
- Noted that newer Debian-family systems often use different PAM layouts and tools such as `faillock`

### Lab 8: Distributed Identity Management

- Explained the role of FreeIPA in centralized Linux identity services
- Noted AdSys as a policy-management mechanism for Ubuntu in directory-based environments
- Framed the exercise as an architecture and deployment workflow rather than a single-VM local task

### Lab 9: SUID and SGID Audit

- Used `find / -type f -perm /6000 -ls` to inventory privileged files
- Documented the comparison of result sets before and after creating a test file
- Connected the exercise to privilege-escalation auditing

### Lab 10: File Attributes

- Protected `/data/payroll.txt` using the immutable attribute
- Used `chattr +i` and `chattr -i`
- Demonstrated that filesystem attributes can block changes even when normal permission changes might otherwise be attempted

### Lab 11: Shared Group Access

- Adapted the original shared-directory exercise into a Kali-based ACL and group-sharing demonstration
- Used group ownership and ACL entries such as:

```text
sudo chown root:sysadmins /data/payroll.txt
sudo setfacl -m u:alice:rw /data/payroll.txt
sudo getfacl /data/payroll.txt
```

- Preserved the core collaboration and least-access ideas even though the exact original `/sales` scenario was not reproduced in screenshots

### Lab 12: SELinux Type Enforcement

- Documented the expected RHEL-family workflow for Apache content labeling
- Included:
  - package installation
  - service startup
  - firewall opening
  - label inspection with `ls -Z`
  - label change with `chcon -t tmp_t`
  - recovery with `restorecon`

This lab highlights that file ownership and mode bits are not the whole story when SELinux is enforcing policy.

## What This Submission Demonstrates

Taken together, the labs show practical understanding of:

- privilege delegation
- sudo policy control
- password hardening
- account life-cycle management
- breach-aware password checking
- lockout policy concepts
- audit techniques for privileged files
- filesystem immutability and protection
- fine-grained collaborative access with ACLs
- mandatory access control concepts

## Limitations

The submission intentionally records a few limitations rather than hiding them:

- some labs were written for Ubuntu, CentOS, or AlmaLinux rather than Kali Linux
- not every lab has direct screenshot evidence in the current file set
- some workflows were documented accurately but not fully executed because of missing platform support or service requirements
- the helper script referenced in Lab 6 is described in the report but is not included in this repository

These limits are already explained inside the report and do not invalidate the educational objectives of the lab package.

## How to Review This Submission

For the quickest review flow:

1. Start with `README.md` for the structure and context.
2. Open `Linux_IAM_Lab_1_to_12_Report.pdf` for the detailed write-up.
3. Use `screenshots.pdf` as the visual evidence companion.
4. Pay special attention to the adaptation notes for Labs 3, 7, 8, and 12.

## Suggested Academic Framing

This repository can be described as:

> A documented IAM laboratory portfolio showing both practical Linux security administration and responsible reporting of platform-specific adaptations.

## Conclusion

This lab package covers the foundational building blocks of Linux IAM practice: delegated privilege, authentication hardening, password policy, account management, privileged-file auditing, file protection, controlled collaboration, and mandatory access control. Even where exact distribution-specific reproduction was not possible, the report preserves the intended commands, observations, and reasoning in a clear and academically honest way.
<!--  -->