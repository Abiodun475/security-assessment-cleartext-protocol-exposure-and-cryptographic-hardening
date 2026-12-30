# Commands and Payloads

Listed in the order they appear in the article. Usernames are replaced with placeholders. The article does not give the full Telnet, FTP, SSH or SCP connection commands.

## 1. HTTP request

Requests a file from the web server, sent by hand over Telnet.

```http
GET /flag.thm HTTP/1.1
```

## 2. FTP file download

Downloads a file at the FTP prompt.

```text
get ftp_flag.thm
```

## 3. SMTP commands

Set the sender and recipient, then start the message body; addresses are not shown in the article.

```text
mail from:
rcpt to:
data
```

## 4. POP3 login

Sends the username and password in plaintext (masked).

```text
USER ****
PASS *****
```

## 5. Kernel release check

Prints the remote host's kernel release over SSH.

```bash
uname -r
```

## 6. SSH hardening

Disables root and password logins, limits users and sets the key exchange and ciphers. Line breaks were restored from the original article, where some settings had run onto comment lines.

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

## 7. SIEM filter

Alerts on and blocks legacy protocol ports.

```text
# SIEM Detection Filter Logic:
Traffic Direction: Internal-to-External OR Zone-to-Zone
Target Flag == Destination Ports (23, 110, 21) -> ALERT & BLOCK
```

## 8. Nginx hardening

Removes the version number from Nginx responses. Line breaks were restored from the original article, where some settings had run onto comment lines.

```nginx
# Hide exact version strings in application response profiles
server_tokens off;
```

## 9. Detection: Telnet usage

Search pattern for Telnet usage.

```text
destination_port=23
```

## 10. Detection: POP3 authentication

Search pattern for POP3 authentication.

```text
destination_port=110
```

## 11. Detection: FTP authentication

Search pattern for FTP authentication.

```text
destination_port=21
```

## 12. Detection: Cleartext credential patterns

Search pattern for cleartext credential patterns.

```text
USER *
PASS *
```

## 13. Detection: Unencrypted SMTP usage

Search pattern for unencrypted smtp usage.

```text
destination_port=25
```
