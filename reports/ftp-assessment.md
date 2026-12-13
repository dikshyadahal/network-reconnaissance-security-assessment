

# FTP Service Assessment

## Target
- IP Address: 192.168.88.129
- Port: 21/TCP
- Service: FTP
- Detected Version: vsFTPd 2.3.4

## Test Performed
Connected to the FTP service using Netcat:

```bash
nc -nv 192.168.88.129 21
```

## Observed Evidence

```text
(UNKNOWN) [192.168.88.129] 21 (ftp) open
220 (vsFTPd 2.3.4)
```

## Observation
The FTP service is accessible from the Kali Linux lab machine and identifies itself as vsFTPd 2.3.4.

## Potential Security Concern
Traditional FTP does not encrypt login credentials or transferred data. This may expose sensitive information if used across an untrusted network.

## Risk Assessment

**Preliminary Risk:** Medium — requires further validation.

**Reasoning:**
- The FTP service is reachable from the Kali Linux lab machine.
- The service identifies itself as vsFTPd 2.3.4.
- Traditional FTP does not encrypt credentials or transferred data.
- No login credentials or file transfers were tested.

**Testing Limitation:**
This assessment confirms service availability and its banner only. It does not confirm anonymous login, credential exposure, or a specific exploitable vulnerability.


## Recommended Mitigation
- Prefer SFTP or FTPS.
- Restrict FTP access to trusted systems.
- Disable anonymous access unless explicitly required.
- Keep the FTP service updated.

## Assessment Status
Service identified. Further security verification is pending.

## Environment
Testing performed in an isolated Metasploitable 2 virtual lab.
