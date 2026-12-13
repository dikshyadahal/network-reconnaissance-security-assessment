# Network Reconnaissance & Security Assessment Lab

## 1. Project Overview
This project performs network reconnaissance and basic security assessment
against a deliberately vulnerable Metasploitable 2 virtual machine.

All testing was conducted inside my own VMware lab.

## 2. Lab Environment

| Component | Details |
|---|---|
| Attacker Machine | Kali Linux |
| Target Machine | Metasploitable 2 |
| Kali IP | 192.168.88.128 |
| Target IP | 192.168.88.129 |
| Virtualization | VMware Workstation |

## 3. Network Discovery

- Confirmed connectivity between Kali and Metasploitable 2 using ping.
- Performed service version detection using Nmap.
- Identified 23 open TCP ports.

## 4. Service Assessment

### FTP
- Service: vsFTPd 2.3.4
- Port: 21
- FTP service responded with a server banner.
- Plain FTP does not encrypt credentials or data.

### SSH
- Service: OpenSSH 4.7p1
- Port: 22
- SSH server banner was received.
- Version requires security review.

### HTTP
- Service: Apache 2.2.8 (Ubuntu)
- PHP Version: 5.2.4
- HTTP response: 200 OK
- Older software versions require security review.

### SMB
- Service: Samba 3.0.20
- Ports: 139 and 445
- Anonymous login was successful.
- The tmp share was accessible anonymously.
- Directory listing was possible without credentials.
- File read/write permissions were not tested.

## 5. Key Security Observations

1. Anonymous SMB access was accepted.
2. The SMB tmp share allowed directory listing without credentials.
3. FTP uses an unencrypted protocol.
4. Older Apache, PHP, SSH and Samba versions were identified.

These observations indicate areas requiring further security verification.
They do not individually confirm every possible vulnerability.

## 6. Recommendations

- Disable anonymous SMB access if unnecessary.
- Restrict SMB access to trusted systems.
- Review file-sharing permissions.
- Use SFTP or FTPS instead of plain FTP.
- Upgrade outdated software.
- Disable unnecessary services.
- Monitor authentication and service access logs.

## 7. Limitations

- File read/write permissions on SMB were not tested.
- No exploitation was performed.
- Findings are based on initial reconnaissance and service checks.
- Further vulnerability verification is pending.

## 8. Conclusion

This lab provided practical experience in network discovery,
port scanning, service enumeration and basic security assessment.

The project is intended for learning ethical cybersecurity testing
in an isolated virtual environment.
