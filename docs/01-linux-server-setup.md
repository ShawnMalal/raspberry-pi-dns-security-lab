
# Phase 1: Linux Server Setup

## Objective

Configure a headless Raspberry Pi 5 running Linux with secure remote administration through SSH public-key authentication.

## 1. Operating System Installation

Raspberry Pi Imager was used to install Raspberry Pi OS Lite (64-bit) onto a 64 GB microSD card.

Configuration:

- Hostname: dns-security-lab
- Architecture: ARM64 (aarch64)
- SSH: Enabled
- Authentication: Public key
- Initial network connection: Wi-Fi

## 2. SSH Key Generation

An Ed25519 SSH key pair was generated on macOS.

```bash
ssh-keygen -t ed25519 -C "dns-security-lab" -f ~/.ssh/dns_security_lab
```

The public key was configured on the Raspberry Pi. The private key remained on the administration client and was protected with a passphrase.

## 3. Remote Administration

A successful SSH connection was established using:

```bash
ssh -o IdentitiesOnly=yes -i ~/.ssh/dns_security_lab <username>@dns-security-lab.local
```

This enabled remote Linux administration without requiring a dedicated monitor or keyboard.

## 4. Troubleshooting and Security Investigation

### Public-Key Authentication Failure

Initial SSH connection attempts returned:

```text
Permission denied (publickey)
```

Verbose SSH debugging was used to confirm that:

- The Raspberry Pi was reachable.
- TCP port 22 was accessible.
- The SSH server was operational.
- The client offered an Ed25519 key.
- Authentication was initially unsuccessful.

The correct username and working authentication configuration were subsequently established.

### SSH Command Syntax Error

An incorrect SSH option caused the client to interpret a configuration parameter as a hostname.

The corrected debugging command was:

```bash
ssh -v -o ConnectTimeout=10 -o IdentitiesOnly=yes -i ~/.ssh/dns_security_lab <username>@dns-security-lab.local
```

### SSH Host Key Verification Failure

A subsequent connection generated the warning:

```text
WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!
```

The client detected a change in the server's host key.

The outdated known_hosts entry was removed, and the new host key was accepted before successfully authenticating.

Security consideration: Unexpected host key changes should be independently verified before acceptance because they may indicate a man-in-the-middle attack.

## 5. System Verification

The following Linux commands were used to inspect system resources and network configuration.

| Command | Purpose |
|---|---|
| whoami | Identify the current user |
| hostname | Identify the server hostname |
| free -h | Inspect memory utilization |
| df -h / | Inspect filesystem utilization |
| ip -br addr | Identify network interfaces |
| ip route | Inspect the routing table |

### System Results

| Resource | Result |
|---|---|
| Total memory | 3.9 GiB |
| Available memory | 3.6 GiB |
| Swap | 2.0 GiB |
| Filesystem capacity | 58 GB |
| Available storage | 51 GB |
| Storage utilization | 9% |

### Initial Network Configuration

| Parameter | Result |
|---|---|
| Active interface | wlan0 |
| Ethernet interface | eth0 (down) |
| IPv4 assignment | DHCP |
| Subnet prefix | /24 |

Public IPv6 addresses and other unnecessary network identifiers have been omitted for privacy.

## 6. Security Concepts Learned

- Asymmetric cryptography
- SSH public-key authentication
- Server identity verification
- Man-in-the-middle attack prevention
- Linux command-line administration
- Network interface identification
- DHCP and IP addressing
- Authentication troubleshooting

## Outcome

Successfully established a remotely accessible Raspberry Pi Linux server with Ed25519 public-key authentication.

System resources were verified and determined to be sufficient for the planned DNS security and network monitoring workloads.

## Next Phase

Configure Ethernet connectivity, establish a DHCP reservation, and deploy Pi-hole.
