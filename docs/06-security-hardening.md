
# Phase 6: Linux Security Hardening

## Objective

Reduce the attack surface of the Raspberry Pi
DNS security server through service auditing,
SSH hardening, and host-based firewall controls.

## Security Baseline

An initial security audit was conducted before
implementing configuration changes.

### Audit Commands

```bash
sudo ss -tulnp
systemctl list-units --type=service --state=running
sudo sshd -T
sudo nft list ruleset
command -v ufw
```

### Baseline Results

| Metric | Initial State |
|---|---|
| Running services | 21 |
| Listening network sockets | 20 |
| IPv4 listeners | Present |
| IPv6 listeners | Present |
| UFW | Not detected |
| nftables ruleset | Empty |
| SSH public-key authentication | Enabled |
| SSH password authentication | Disabled |
| SSH root login | without-password |
| Maximum SSH authentication attempts | 6 |

## Attack Surface Assessment

| Port | Protocol | Service |
|---|---|---|
| 22 | TCP | SSH |
| 53 | TCP/UDP | DNS |
| 80 | TCP | HTTP |
| 111 | TCP/UDP | RPC |
| 123 | UDP | NTP |
| 443 | TCP | HTTPS |
| 5353 | UDP | mDNS |
| 47316 | UDP | Avahi |
| 54810 | UDP | Avahi |

Wildcard IPv4 and IPv6 listeners were identified.

Listening sockets indicate potential network
exposure but do not independently establish
public internet reachability.

## Identified Hardening Opportunities

- Explicitly prohibit remote root authentication.
- Restrict SSH authentication attempts.
- Restrict SSH access to authorized users.
- Investigate unnecessary RPC and NFS services.
- Review Bluetooth and graphical services.
- Review Pi-hole NTP server requirements.
- Implement a default-deny inbound firewall.
- Account for IPv4 and IPv6 connectivity.
- Preserve required DNS and administrative services.

## Risk Mitigation Strategy

Configuration changes will be implemented
incrementally to reduce the risk of service
disruption and administrative lockout.

SSH configuration syntax and effective settings
will be validated before reloading the service.

An existing administrative session will remain
open while new connections are tested.

## Implementation Status

- Security baseline audit: Complete
- SSH hardening: In progress
- Unnecessary service reduction: Pending
- Firewall configuration: Pending
- Post-hardening validation: Pending


## Service Dependency Assessment

Active NFS mounts and RPC service dependencies
were investigated before modifying system services.

```bash
findmnt -t nfs,nfs4
systemctl list-dependencies --reverse rpcbind.service
systemctl list-dependencies --reverse rpcbind.socket
systemctl get-default
```

### Findings

- No active NFS mounts were detected.
- RPC dependencies primarily involved standard
  system targets and socket activation.
- The default boot target was graphical.target.
- Graphical and peripheral services were identified
  as potential hardening opportunities.

## Host-Based Firewall Installation

Uncomplicated Firewall (UFW) was installed to
implement host-based network access controls.

```bash
sudo apt install ufw -y
sudo ufw status verbose
grep '^IPV6=' /etc/default/ufw
```

### Installation Results

| Parameter | Result |
|---|---|
| UFW version | 0.36.2 |
| Initial firewall status | Inactive |
| IPv6 support | Enabled |
| iptables backend | nftables |

## Proposed Firewall Policy

- Deny unsolicited inbound traffic by default.
- Allow outbound traffic by default.
- Restrict SSH and web administration to the
  authorized administration client.
- Permit conventional DNS traffic from the
  local IPv4 subnet.
- Enable firewall logging.
- Account for IPv6 connectivity before activation.

Firewall activation and post-implementation
validation remain pending.


## Skills Demonstrated

- Linux security auditing
- Network socket enumeration
- Attack surface assessment
- SSH configuration analysis
- Access control assessment
- Service dependency analysis
- Security configuration management
