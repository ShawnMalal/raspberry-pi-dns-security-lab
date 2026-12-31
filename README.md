
# Raspberry Pi Network Monitoring & DNS Security Lab

![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Platform](https://img.shields.io/badge/Platform-Raspberry%20Pi%205-red)
![OS](https://img.shields.io/badge/OS-Raspberry%20Pi%20OS-blue)
![Security](https://img.shields.io/badge/Focus-Network%20Security-blue)
![License](https://img.shields.io/github/license/ShawnMalal/raspberry-pi-dns-security-lab)

## Project Overview

A hands-on cybersecurity home lab designed to implement
and validate defensive network security controls using
a Raspberry Pi 5.

This project demonstrates practical experience in Linux
system administration, DNS security, network traffic
analysis, host-based firewall administration, system
hardening, and security event investigation.

Security controls were implemented and evaluated through
controlled DNS testing, packet capture, network service
enumeration, and firewall log correlation.

## Key Results

| Security Metric | Before | After | Improvement |
|---|---|---|---|
| Listening network sockets | 20 | 16 | 20% reduction |
| Running services | 21 | 18 | 14.3% reduction |
| Maximum SSH authentication attempts | 6 | 3 | 50% reduction |
| Remote root authentication | Key-based permitted | Disabled | Hardened |
| Host-based firewall | Inactive | Active | Implemented |
| Explicit firewall allow rules | 0 | 5 | Restricted access |
| RPC port 111 | Closed* | Filtered | Firewall enforcement |

*The pre-firewall Nmap scan was performed after
unnecessary service removal.

Additional achievements:

- Validated DNS filtering using controlled domain tests.
- Captured and analyzed DNS query-response transactions.
- Implemented source-based administrative access controls.
- Investigated 10 logged blocked TCP packets.
- Correlated firewall events with authorized Nmap activity.
- Verified persistent firewall startup configuration.

## Network Architecture

```mermaid
flowchart TD
    Internet["Internet / Cloudflare DNS"]
    Router["Router - Wi-Fi / DHCP"]
    Mac["macOS Administrative Client"]
    Windows["Windows DNS Testing Client"]

    subgraph Pi["Raspberry Pi 5"]
        Firewall["UFW Host-Based Firewall"]
        DNS["Pi-hole DNS Filtering"]
        SSH["OpenSSH Server"]
        Web["Pi-hole Web Administration"]
        Logs["DNS and Firewall Logs"]

        Firewall --> DNS
        Firewall --> SSH
        Firewall --> Web
        DNS --> Logs
        Firewall --> Logs
    end

    Internet <--> Router
    Router <--> Mac
    Router <--> Windows
    Router <--> Firewall

    Mac -.->|"SSH / DNS / HTTP(S)"| Firewall
    Windows -.->|"DNS only - configured policy"| Firewall
```

The Raspberry Pi operates as a dedicated DNS filtering
and monitoring server within an authorized wireless
local area network.

Administrative access is restricted to a designated
client, while IPv4 DNS services are available to the
local subnet.

## Technologies and Tools

| Category | Technology |
|---|---|
| Hardware | Raspberry Pi 5, 4 GB RAM |
| Storage | 64 GB SanDisk microSD |
| Operating System | Raspberry Pi OS, 64-bit |
| Administration Client | macOS |
| Testing Client | Windows |
| Remote Administration | OpenSSH |
| Authentication | Ed25519 SSH keys |
| DNS Security | Pi-hole |
| Upstream DNS | Cloudflare |
| Packet Capture | tcpdump |
| Protocol Analysis | Wireshark |
| Network Enumeration | Nmap |
| Host-Based Firewall | UFW |
| Security Logging | systemd journal |
| Database Inspection | SQLite |
| Version Control | GitHub |

## Implementation

### Phase 1 - Linux Server Setup

- Installed and configured Raspberry Pi OS.
- Established headless remote administration.
- Implemented SSH public-key authentication.
- Verified system resources and connectivity.

### Phase 2 - Network Configuration

- Configured wireless network connectivity.
- Inspected IPv4 and IPv6 addressing.
- Verified routing and network interfaces.
- Configured a DHCP reservation for consistent
  server addressing.

### Phase 3 - Pi-hole Deployment

- Installed and configured Pi-hole.
- Configured Cloudflare as the upstream DNS resolver.
- Enabled DNS query logging and domain filtering.
- Verified DNS service availability.

### Phase 4 - DNS Security Testing

- Tested legitimate DNS resolution.
- Verified blocklist-based domain filtering.
- Implemented a controlled custom denylist rule.
- Validated filtering behavior and rule removal.
- Correlated DNS test results with Pi-hole query logs.

### Phase 5 - Packet Capture and Analysis

- Captured DNS traffic using tcpdump.
- Inspected packet captures using Wireshark.
- Analyzed DNS transaction IDs, transport protocols,
  response codes, and query-response timing.
- Verified synthesized DNS blocking responses.

### Phase 6 - Linux Security Hardening

- Audited listening sockets and running services.
- Disabled unnecessary services.
- Hardened the effective OpenSSH configuration.
- Disabled remote root authentication.
- Implemented a default-deny inbound firewall policy.
- Configured source-based administrative access.
- Conducted pre-firewall and post-firewall Nmap scans.
- Investigated and correlated firewall security events.
- Verified firewall startup configuration.

## Security Testing and Validation

### DNS Filtering

| Test | Observed Result |
|---|---|
| example.com | Successfully resolved |
| google.com | Successfully resolved |
| doubleclick.net | Blocked - 0.0.0.0 |
| example.org with custom denylist | Blocked - 0.0.0.0 |
| example.org after rule removal | Resolution restored |

Controlled DNS tests demonstrated successful domain
filtering without preventing legitimate DNS resolution.

### Network Service Enumeration

TCP connect scans and service version detection were
performed using Nmap before and after UFW activation.

| Port | Service | Pre-Firewall | Post-Firewall |
|---|---|---|---|
| 22/tcp | SSH | Open | Open |
| 53/tcp | DNS | Open | Open |
| 80/tcp | HTTP | Open | Open |
| 111/tcp | RPC | Closed | Filtered |
| 443/tcp | HTTPS | Open | Open |

Scans were conducted from the authorized administrative
client.

Required services remained accessible while unauthorized
traffic targeting port 111 was filtered.

### Firewall Access Control

| Service | Administrative Client | Other IPv4 LAN Clients |
|---|---|---|
| SSH - TCP 22 | Allowed | Denied |
| DNS - TCP/UDP 53 | Allowed | Allowed |
| HTTP - TCP 80 | Allowed | Denied |
| HTTPS - TCP 443 | Allowed | Denied |
| RPC - TCP 111 | Denied | Denied |

The table represents the configured firewall policy.

DNS functionality was successfully tested from a
secondary Windows client.

### Security Event Investigation

Kernel firewall logs were examined following controlled
network service enumeration.

| Event Attribute | Observed Value |
|---|---|
| Action | UFW BLOCK |
| Interface | wlan0 |
| Protocol | TCP |
| Destination port | 111 |
| TCP flag | SYN |
| Distinct source ports | 2 |
| Logged blocked packets | 10 |

The firewall events were correlated with authorized
Nmap scanning activity using timestamps, source
addresses, and destination ports.

The activity was classified as controlled network
service discovery rather than a malicious incident.

MITRE ATT&CK mapping:

- [T1046 - Network Service Discovery](https://attack.mitre.org/techniques/T1046/)

## Security Controls Implemented

- SSH public-key authentication
- Remote root login prevention
- SSH authentication attempt restrictions
- Unnecessary service reduction
- Default-deny inbound firewall policy
- Source-based administrative access control
- DNS domain filtering
- DNS query logging
- Host-based firewall logging
- Persistent firewall startup configuration

These controls demonstrate a defense-in-depth approach
to securing a Linux-based network service.

## Technical Documentation

Detailed implementation procedures, command outputs,
security findings, and validation results are available
in the following documents.

| Phase | Documentation |
|---|---|
| 01 | [Linux Server Setup](docs/01-linux-server-setup.md) |
| 02 | [Network Configuration](docs/02-network-configuration.md) |
| 03 | [Pi-hole Deployment](docs/03-pihole-installation.md) |
| 04 | [DNS Security Testing](docs/04-dns-security-testing.md) |
| 05 | [Packet Capture and Analysis](docs/05-packet-analysis.md) |
| 06 | [Linux Security Hardening](docs/06-security-hardening.md) |

## Supporting Evidence

The [screenshots directory](screenshots/) contains
supporting evidence collected throughout the project.

Evidence includes system configuration, DNS filtering,
packet analysis, network enumeration, and security
validation where documented.

## Skills Demonstrated

### Network Security

- DNS security and filtering
- TCP/IP networking
- Network service enumeration
- Packet capture and protocol analysis
- Host-based firewall administration
- Network access control

### Linux Security

- Linux system administration
- SSH configuration and authentication
- Service management
- Attack surface reduction
- Security configuration auditing

### Security Operations

- Security log analysis
- Security event correlation
- Defensive security validation
- MITRE ATT&CK technique mapping
- Technical investigation and documentation

## Lessons Learned

- Listening services and externally accessible services
  are not necessarily equivalent.
- Service removal and firewall enforcement provide
  complementary layers of protection.
- DNS filtering decisions can be validated through
  packet-level analysis and application logs.
- Firewall events require contextual investigation
  before being classified as malicious activity.
- Security controls should be validated after
  implementation rather than assumed to be effective.

## Limitations

- Testing was conducted in a controlled personal
  network rather than an enterprise environment.
- Network service enumeration covered selected
  TCP ports rather than a comprehensive assessment.
- IPv6-specific firewall restrictions were not
  independently validated.
- Firewall startup configuration was verified,
  but post-hardening reboot behavior was not tested.
- Detailed secondary-client administrative port
  test results were not retained.
- DNS filtering does not replace endpoint protection,
  intrusion detection, or comprehensive threat monitoring.

## Author

**Shawn Malal**

B.S. Mathematics-Computer Science  
University of California, San Diego

[LinkedIn](https://www.linkedin.com/in/shawn-malal-319aab245/)

## Disclaimer

All testing was conducted within an authorized
personal network for educational and defensive
cybersecurity purposes.
