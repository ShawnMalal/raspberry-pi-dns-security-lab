
# Phase 5: Network Packet Capture and Analysis

## Objective

Capture and analyze DNS network traffic to validate
DNS filtering behavior at the packet level and
develop network security investigation skills.

## Tools

- tcpdump
- Wireshark
- dig
- OpenSSH
- SCP

## Capture Methodology

Packet capture was performed on the Raspberry Pi
wireless network interface.

A capture filter restricted monitoring to DNS
traffic associated with the authorized test client.

```bash
sudo tcpdump -i wlan0 -nn -vv \
'port 53 and host <client-ip>'
```

Three controlled DNS queries were generated
from the macOS administration client.

## Capture Results

| Metric | Result |
|---|---|
| Packets captured | 6 |
| DNS requests | 3 |
| DNS responses | 3 |
| Packets dropped by kernel | 0 |
| Transport protocol | UDP |
| DNS service port | 53 |

## DNS Transaction Analysis

| Domain | Transaction ID | Result | Response interval |
|---|---|---|---|
| example.com | 51341 | Allowed | 13.776 ms |
| doubleclick.net | 10362 | Blocked | 0.262 ms |
| example.org | 60521 | Allowed | 16.589 ms |

Response intervals were calculated using
server-side packet capture timestamps.

These observations are not intended as a
formal performance benchmark.

## Protocol Analysis

The captured traffic demonstrated:

- IPv4 source and destination addressing.
- UDP transport and temporary client ports.
- DNS communication over port 53.
- Matching DNS transaction identifiers.
- IPv4 address record queries.
- EDNS protocol extensions.
- UDP checksum validation.

## Blocked Traffic Investigation

The doubleclick.net response contained a null
IPv4 address of 0.0.0.0.

The response also included Extended DNS Error
code 15 and a gravity filtering indicator.

This independently validated Pi-hole blocklist
enforcement at the network packet level.

## Security Findings

- DNS requests and responses were successfully
  correlated using transaction identifiers.
- Allowed and blocked traffic was distinguished.
- Packet-level evidence corroborated earlier
  application-level DNS filtering tests.
- Local blocklist enforcement produced a rapid
  DNS response in the observed transaction.

## Wireshark Analysis

Status: In progress.

The next stage involves exporting a PCAP file,
securely transferring it to the administration
client, and performing graphical protocol analysis.

## Limitations

The capture was restricted to conventional DNS
traffic associated with an authorized client.

Encrypted DNS and unrelated network traffic
were outside the scope of this experiment.

## Skills Demonstrated

- Network traffic monitoring
- Packet capture filtering
- TCP/IP protocol analysis
- DNS transaction correlation
- Network security investigation
- Command-line network diagnostics
