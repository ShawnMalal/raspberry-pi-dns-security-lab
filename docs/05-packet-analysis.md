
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

### PCAP Collection and Transfer

A second controlled DNS packet capture was
saved in PCAP format using tcpdump.

The capture was securely transferred from
the Raspberry Pi to the macOS administration
client using SCP and opened in Wireshark.

### Capture Verification

| Metric | Result |
|---|---|
| Capture file | dns-baseline.pcap |
| Total packets | 6 |
| DNS transactions | 3 |
| DNS requests | 3 |
| DNS responses | 3 |

### Transaction Correlation

| Domain | Transaction ID | Response interval |
|---|---|---|
| example.com | 0xb189 | 20.393 ms |
| doubleclick.net | 0xd707 | 0.134 ms |
| example.org | 0xf163 | 16.575 ms |

DNS requests and responses were correlated
using matching transaction identifiers.

Response intervals were calculated using
packet capture timestamps.

### Protocol Layer Inspection

The captured DNS request demonstrated
multiple network protocol layers:

- Layer 2: Ethernet II frame representation
- Layer 3: IPv4 addressing
- Layer 4: UDP transport
- Layer 7: DNS application protocol

The doubleclick.net query originated from
temporary UDP port 51345 and was directed
to the DNS server on port 53.


### Display Filter Analysis

Wireshark display filters were used to isolate
DNS requests, responses, individual transactions,
and null IPv4 blocking responses.

| Filter | Purpose |
|---|---|
| `dns` | Display DNS traffic |
| `dns.flags.response == 0` | Isolate DNS requests |
| `dns.flags.response == 1` | Isolate DNS responses |
| `dns.qry.name == "doubleclick.net"` | Investigate a specific domain |
| `dns.a == 0.0.0.0` | Identify null IPv4 responses |
| `dns.id == 0xd707` | Correlate a DNS transaction |

### Blocked DNS Response Investigation

Packet 4 was inspected to verify DNS filtering
at the protocol level.

| Field | Observed Value |
|---|---|
| Transaction ID | 0xd707 |
| DNS flags | 0x8580 |
| Response code | NOERROR |
| Domain | doubleclick.net |
| Record type | A |
| Answer address | 0.0.0.0 |
| DNS TTL | 2 seconds |
| Response interval | 134 microseconds |

The response transaction identifier matched
the original DNS request in packet 3.

The null IPv4 answer independently confirmed
Pi-hole's DNS blocking behavior.

### Multi-Source Telemetry Correlation

DNS filtering behavior was validated using
four complementary sources:

- dig command-line DNS responses
- Pi-hole application query logs
- tcpdump network packet captures
- Wireshark protocol inspection

This approach demonstrated how application-level
security events can be corroborated using
independent network-level evidence.


### Outcome

Successfully captured, transferred, filtered,
and analyzed DNS network traffic.

Packet-level analysis independently validated
the effectiveness of the configured DNS
filtering control.

Phase 5 completed.


## Skills Demonstrated

- Network traffic monitoring
- Packet capture filtering
- TCP/IP protocol analysis
- DNS transaction correlation
- Network security investigation
- Command-line network diagnostics
