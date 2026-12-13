x# Network Reconnaissance & Security Assessment Lab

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

## 3.1 Nmap Port Findings

The Nmap service/version scan identified the following 23 open TCP ports on the Metasploitable 2 target.

| Port | Service | Detected Version |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 |
| 23 | Telnet | Linux telnetd |
| 25 | SMTP | Postfix smtpd |
| 53 | DNS | ISC BIND 9.4.2 |
| 80 | HTTP | Apache 2.2.8 |
| 111 | RPC | rpcbind 2 |
| 139 | SMB | Samba 3.X–4.X |
| 445 | SMB | Samba 3.X–4.X |
| 512 | rexec | netkit-rsh rexecd |
| 513 | rlogin | OpenBSD or Solaris rlogind |
| 514 | tcpwrapped | Version not identified |
| 1099 | Java RMI | GNU Classpath grmiregistry |
| 1524 | bindshell | Metasploitable root shell |
| 2049 | NFS | Versions 2–4 |
| 2121 | FTP | ProFTPD 1.3.1 |
| 3306 | MySQL | MySQL 5.0.51a |
| 5432 | PostgreSQL | PostgreSQL 8.3.0–8.3.7 |
| 5900 | VNC | Protocol 3.3 |
| 6000 | X11 | Access denied |
| 6667 | IRC | UnrealIRCd |
| 8009 | AJP13 | Apache Jserv Protocol 1.3 |
| 8180 | HTTP | Apache Tomcat/Coyote 1.1 |

**Note:** These are Nmap service-detection observations. Only FTP, SSH, HTTP, and SMB received additional manual service checks. The remaining services were not individually assessed.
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
