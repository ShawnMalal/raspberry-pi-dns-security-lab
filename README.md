
# Raspberry Pi Network Monitoring & DNS Security Lab

![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)
![Platform](https://img.shields.io/badge/Platform-Raspberry%20Pi%205-red)
![OS](https://img.shields.io/badge/OS-Raspberry%20Pi%20OS-blue)

## Project Overview

A hands-on cybersecurity home lab designed to explore DNS security, network monitoring, Linux system administration, and network traffic analysis using a Raspberry Pi 5.

The project simulates security monitoring and defensive networking practices in a controlled home network environment.

## Objectives

- Configure and administer a headless Linux server.
- Implement secure SSH public-key authentication.
- Deploy Pi-hole for DNS filtering and monitoring.
- Analyze network traffic using Wireshark and tcpdump.
- Investigate suspicious DNS activity.
- Implement Linux security hardening measures.
- Develop Python scripts for DNS log analysis.
- Document technical findings and troubleshooting procedures.

## Hardware and Software

| Component | Specification |
|---|---|
| Server | Raspberry Pi 5 |
| Memory | 4 GB RAM |
| Storage | 64 GB SanDisk microSD |
| Operating System | Raspberry Pi OS Lite (64-bit) |
| Administration Client | macOS |
| Testing Client | Windows |
| Remote Access | OpenSSH / Ed25519 |
| DNS Filtering | Pi-hole (planned) |
| Packet Analysis | Wireshark / tcpdump (planned) |
| Scripting | Python |

## Project Progress

- [x] Install Raspberry Pi OS
- [x] Configure SSH key-based authentication
- [x] Establish remote Linux administration
- [x] Verify system resources
- [x] Inspect network configuration
- [x] Verify operating system updates
- [x] Configure wireless network connectivity
- [x] Configure DHCP reservation
- [x] Deploy Pi-hole
- [x] Configure DNS filtering
- [x] Conduct DNS security testing
- [x] Perform packet capture and analysis
- [ ] Implement Linux security hardening
- [ ] Develop Python log analysis scripts

## Technical Documentation

- [Phase 1: Linux Server Setup](docs/01-linux-server-setup.md)
- [Phase 2: Network Configuration](docs/02-network-configuration.md)
- [Phase 3: Pi-hole Deployment](docs/03-pihole-installation.md)
- [Phase 4: DNS Security Testing](docs/04-dns-security-testing.md)
- [Phase 5: Packet Analysis](docs/05-packet-analysis.md)

## Skills Demonstrated

- Linux system administration
- SSH public-key authentication
- Ed25519 cryptography
- Network configuration
- TCP/IP fundamentals
- Technical troubleshooting
- System resource monitoring

## Author

Shawn Malal

B.S. Mathematics–Computer Science, UC San Diego

## Disclaimer

This project is conducted on an authorized personal network for educational and defensive cybersecurity purposes.
