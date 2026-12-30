# Security Assessment: Cleartext Protocol Exposure and Cryptographic Hardening

> **Legal disclaimer:** This project and accompanying documentation are intended strictly for educational and authorized security research purposes within controlled, isolated lab environments. No real world enterprise infrastructure or production environments were targeted. All sensitive data, network parameters, and machine identifiers have been completely sanitized or redacted. This content is provided to demonstrate network traffic analysis, cleartext protocol vulnerabilities, and defensive hardening configurations for learning purposes only.

## Overview

A network assessment of common application-layer protocols and the risks of cleartext transmission. Monitoring traffic through unsecured services (HTTP, FTP, SMTP, POP3) shows how easily sensitive data can be captured.

## Objectives

- Analyze protocol structures under simulated operational conditions.
- Demonstrate the security risks of cleartext communications.
- Implement security engineering fixes.

## Tools and Environment

| Item | Detail |
|---|---|
| Assessment phase | Network security assessment and protocol hardening review |
| Methodologies | Cleartext session interception, cryptographic hardening, secure file transfer (SFTP/SCP), traffic filtering verification |
| Tools | Telnet, FTP client, Wireshark, `ssh`, `scp`, tcpdump |
| Environment | Controlled, isolated lab |
| Remediation priority | High (protocol deprecation and cryptographic enforcement) |

## Method

IP addresses, hostnames and usernames are replaced with placeholders. All commands are collected in [commands.md](commands.md).

### 1. HTTP enumeration and banner analysis

Telnet was used to open a direct TCP connection to the web server on port 80 and send a raw request:

```http
GET /flag.thm HTTP/1.1
```

| Observation | Value |
|---|---|
| Server | `nginx/1.18.0 (Ubuntu)` |
| Content type | `application/octet-stream` |

Application data was retrievable over an unencrypted session.

### 2. FTP inspection

Using known credentials, a session was opened to `<FTP_SERVER_IP>`. FTP has no transport-layer encryption, so authentication, directory listings and file transfers cross the network in the clear. A file was retrieved over a binary-mode data connection and recovered in plaintext:

```text
get ftp_flag.thm
```

### 3. SMTP session capture

A raw connection to port 25 exposed the server banner:

```text
220 <SMTP_HOSTNAME> ESMTP Postfix (Ubuntu)
```

The server accepted these commands in plain text, without message integrity checks:

```text
mail from:
rcpt to:
data
```

### 4. POP3 authentication

A manual Telnet connection to port 110 showed the login passing in plaintext (values masked):

```text
USER ****
PASS *****
+OK logged in.
```

### 5. Packet capture analysis

Wireshark and tcpdump can capture and reconstruct unencrypted sessions. The username and password fields were visible in the packet payload, so anyone on an intermediate network path could obtain them.

### 6. Secure shell validation

An SSH session to the target host kept credentials and commands encrypted. The kernel release was checked:

```bash
uname -r
```

Result: `5.15.0-119-generic`

### 7. Secure file transfer

FTP was replaced with `scp` over SSH (port 22). The file `book.txt` was copied from the remote host to the local machine: 415 KB at 70.4 MB/s.

## Results

| Finding | Severity | Description | Risk |
|---|---|---|---|
| Cleartext credential disclosure (POP3 / FTP) | High | Credentials were transmitted without encryption and observable in captured traffic. | Attackers with network visibility could gain unauthorized access. |
| Verbose software banners (HTTP / SMTP) | Medium | Services returned software details such as `nginx/1.18.0` and `ESMTP Postfix (Ubuntu)`. | Attackers can quickly map hosts to known bugs or exploits. |
| Insecure transport (ports 23 / 25) | Medium | Unencrypted Telnet management traffic and unauthenticated SMTP relays were allowed across internal zones. | Credential sniffing, data manipulation and man-in-the-middle attacks. |

**Assessment outcomes:** four legacy protocols transmitting data without encryption were identified, credential exposure was demonstrated through packet capture, and SSH and SCP were validated as replacements.

**Business impact:** exposed credentials, unauthorized access, lateral movement, possible regulatory violations, loss of confidentiality and integrity, and a larger attack surface.

**Relevant MITRE ATT&CK techniques:** T1040 (Network Sniffing), T1078 (Valid Accounts), T1557 (Adversary-in-the-Middle).

## Remediation

**Deprecate legacy protocols:** disable unencrypted services and use encrypted equivalents (SFTP, SCP, encrypted mail protocols).

**Harden SSH** (`/etc/ssh/sshd_config`):

```text
# Disable root access and password authentication
PermitRootLogin no
PasswordAuthentication no
# Restrict access to explicit user groups
AllowUsers <USER_1> <USER_2>
# Configure modern, secure cryptographic primitives
KexAlgorithms curve25519-sha256@libssh.org
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com
```

**Monitor and filter:** use firewall rules, IDS/IPS policies and SIEM detections to block legacy protocols.

```text
# SIEM Detection Filter Logic:
Traffic Direction: Internal-to-External OR Zone-to-Zone
Target Flag == Destination Ports (23, 110, 21) -> ALERT & BLOCK
```

**Hide server versions** (Nginx):

```nginx
# Hide exact version strings in application response profiles
server_tokens off;
```

Line breaks were restored from the original article, where some settings had run onto comment lines.

### Detection opportunities

**Telnet usage**

```text
destination_port=23
```

**POP3 authentication**

```text
destination_port=110
```

**FTP authentication**

```text
destination_port=21
```

**Cleartext credential patterns**

```text
USER *
PASS *
```

**Unencrypted SMTP usage**

```text
destination_port=25
```

## Lessons Learned

- **Encryption gaps:** default settings often leave cleartext options enabled, exposing authentication data to basic packet capture.
- **Interception is simple:** standard capture tools can reconstruct logins, commands and transferred data when encryption is absent.
- **Defense in depth:** firewalls are not enough if internal traffic is unencrypted; encryption must be enforced at the application layer.

## Original Article

[Security Assessment: Cleartext Protocol Exposure and Cryptographic Hardening](https://medium.com/@abiodun475/security-assessment-cleartext-protocol-exposure-and-cryptographic-hardening-bf78e83fb13d)
