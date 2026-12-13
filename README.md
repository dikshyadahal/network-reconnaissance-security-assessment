
# Network Reconnaissance & Security Assessment Lab

## Project Overview

This project demonstrates network reconnaissance and basic security assessment in an isolated virtual lab. The objective was to identify a target machine, discover open ports, enumerate services, and document security observations with evidence and recommendations.

## Lab Environment

| Component | Details |
|---|---|
| Attacker machine | Kali Linux |
| Target machine | Metasploitable 2 |
| Virtualization | VMware Workstation |
| Kali IP | `192.168.88.128` |
| Target IP | `192.168.88.129` |

All activities were performed within my own isolated virtual lab.

## Tools Used

- **Nmap** – Host scanning and service version detection
- **Netcat** – Service banner inspection
- **curl** – HTTP response inspection
- **smbclient** – SMB share enumeration

## Assessment Workflow

1. Confirmed connectivity between Kali Linux and Metasploitable 2.
2. Performed an Nmap service/version scan.
3. Inspected FTP and SSH service banners.
4. Checked the HTTP response and server headers.
5. Enumerated SMB shares and tested anonymous access.
6. Documented observations, limitations, and recommendations.
## Nmap Scan Evidence

The following screenshot shows the Nmap service/version scan performed against the Metasploitable 2 target.

![Nmap Scan Screenshot](screenshots/nmap-scan.png)

## Key Findings

The Nmap scan identified **23 open TCP ports** on the target. Detailed service checks were performed on the following four services:

| Service | Observation |
|---|---|
| FTP (21) | vsftpd 2.3.4 service banner identified. |
| SSH (22) | OpenSSH 4.7p1 banner identified. |
| HTTP (80) | Apache 2.2.8 response and PHP version information observed. |
| SMB (139/445) | Anonymous login succeeded; the `tmp` share directory listing was accessible. |

### Important Security Observations

- FTP is an unencrypted protocol, so credentials and data may be exposed if transmitted over an untrusted network.
- Older service versions were observed and should be reviewed for known security issues.
- Anonymous SMB access to the `tmp` share was confirmed.
- SMB file read and write permissions were not tested.

**Note:** Version banners alone do not confirm that a service is vulnerable. Further validation would be required.

## Recommendations

- Prefer encrypted file transfer protocols such as SFTP or FTPS.
- Review and update outdated services.
- Disable anonymous SMB access unless explicitly required.
- Restrict access to unnecessary network services.
- Apply firewall rules and monitor service activity.

## Repository Structure

```text
network-reconnaissance-security-assessment/
├── README.md
├── scans/
│   └── nmap-results.txt
└── reports/
    ├── final-assessment-report.md
    ├── ftp-assessment.md
    ├── http-assessment.md
    ├── smb-assessment.md
    └── ssh-assessment.md
```

## Limitations

- Only four services received detailed checks.
- No password cracking or exploitation was performed.
- SMB file read/write permissions were not tested.
- Findings are based on observations from this lab environment.

## Learning Outcomes

- Practiced basic network reconnaissance using Nmap.
- Learned to inspect service banners and HTTP responses.
- Practiced SMB share enumeration.
- Documented security observations and recommendations.
