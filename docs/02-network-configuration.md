
# Phase 2: Network Configuration

## Objective

Establish reliable wireless connectivity and consistent IPv4 addressing for a Raspberry Pi-based DNS security server.

## Network Infrastructure

| Component | Specification |
|---|---|
| Router | Spectrum SBE1V1K |
| Server | Raspberry Pi 5 |
| Network interface | wlan0 |
| Connection type | Wi-Fi |
| Frequency band | 5 GHz |
| IPv4 assignment | DHCP |
| Subnet prefix | /24 |
| MTU | 1500 bytes |

## Architectural Decision

Wireless connectivity was selected due to the
unavailability of a wired Ethernet connection.

Although Ethernet is generally preferable for
production DNS infrastructure, wireless connectivity
is sufficient for the scope of this controlled
cybersecurity lab.

## Network Interface Verification

The following commands were executed to inspect
network interfaces and wireless connectivity.

```bash
ip -br addr
ip route
nmcli device status
iw dev wlan0 link
cat /sys/class/net/wlan0/address
```

Results confirmed that wlan0 was the active
network interface and eth0 was unavailable.

## Wireless Performance

| Metric | Result |
|---|---|
| Signal strength | -44 dBm |
| Frequency | 5220 MHz |
| Receive link rate | 433.3 Mbps |
| Transmit link rate | 433.3 Mbps |

The wireless connection demonstrated excellent
signal strength and sufficient link capacity for
the planned DNS monitoring workload.

## IP Address Management

The Raspberry Pi receives its IPv4 address
through DHCP.

A router-side DHCP reservation is the preferred
method for maintaining a consistent DNS server
address while minimizing IP address conflicts.

A DHCP reservation was successfully configured
through the My Spectrum application.

The Raspberry Pi retained its assigned IPv4
address following a system reboot, confirming
persistent network connectivity.

Operating system packages were also successfully
updated prior to DNS service deployment.

## Reboot and Connectivity Testing

The Raspberry Pi was restarted to evaluate
network persistence.

```bash
sudo reboot
```

After restarting, remote administration was
successfully re-established through SSH.

The IPv4 address was verified using:

```bash
ip -4 addr show wlan0
```

### Verification Results

- Wireless connectivity restored successfully.
- SSH public-key authentication remained operational.
- IPv4 address remained unchanged after reboot.
- Network interface remained operational.

## Security Considerations

- No external port forwarding is required.
- DNS services will initially be limited to
  authorized local network clients.
- Household-wide DNS settings will remain unchanged
  during initial testing.
- Public IP addresses, MAC addresses, and wireless
  network identifiers are omitted from documentation.

## Limitations

Wireless connectivity introduces potential
interference and availability concerns compared
with wired Ethernet.

Packet capture will primarily focus on traffic
originating from or destined for the Raspberry Pi,
rather than unrestricted network-wide visibility.

## Skills Demonstrated

- Linux network administration
- Wireless network diagnostics
- IPv4 addressing and subnetting
- DHCP fundamentals
- Network interface management
- Connectivity verification
- Infrastructure troubleshooting

## Outcome

Successfully verified wireless network connectivity,
SSH persistence, and IPv4 address retention
following a system reboot.

## Next Phase

Confirm persistent IP address allocation and deploy
Pi-hole for DNS filtering and security monitoring.
