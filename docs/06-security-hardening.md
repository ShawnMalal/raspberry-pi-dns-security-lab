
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


## Service Attack Surface Reduction

Unnecessary services were identified through
network socket enumeration and service dependency
analysis.

The following services were no longer running
during the post-hardening audit:

- rpcbind
- nfs-blkmap
- bluetooth
- lightdm

Required DNS, SSH, and wireless networking
services remained operational.

### Before-and-After Comparison

| Metric | Before | After | Reduction |
|---|---|---|---|
| Running services | 21 | 18 | 14.3% |
| Listening sockets | 20 | 16 | 20.0% |

PackageKit appeared in the subsequent service
audit, resulting in a net reduction of three
running services.

TCP and UDP port 111 were no longer listening
on IPv4 or IPv6 following service reduction.

## Firewall Rule Configuration

UFW was configured with a default-deny inbound
policy and a default-allow outbound policy.

Administrative access was restricted to the
authorized administration client's IPv4 address.

| Service | Port | Protocol | Authorized Source |
|---|---|---|---|
| SSH | 22 | TCP | Administration client |
| HTTP | 80 | TCP | Administration client |
| HTTPS | 443 | TCP | Administration client |
| DNS | 53 | UDP | Local IPv4 subnet |
| DNS | 53 | TCP | Local IPv4 subnet |

Firewall logging was configured at the low level.

IPv6 firewall support remained enabled.

## Administrative Connectivity

An IPv4 SSH session was successfully established
before firewall activation to reduce the risk of
administrative lockout.


## Final Access Control Validation

A Windows computer was used as a non-administrative
client to validate DNS functionality independently
of the administrative MacBook.

DNS resolution was successfully tested using nslookup.

The firewall policy separates administrative access
from ordinary DNS client access, implementing the
principle of least privilege.

## Phase 6 Conclusion

The Raspberry Pi was hardened through service
reduction, SSH configuration management, and
host-based firewall enforcement.

Key achievements:

- Reduced listening network sockets by 20%.
- Reduced running services by 14.3%.
- Reduced maximum SSH authentication attempts by 50%.
- Disabled remote root authentication.
- Implemented five explicit firewall allow rules.
- Verified firewall enforcement using Nmap.
- Investigated ten logged blocked TCP packets.
- Validated DNS functionality from a secondary client.

The project demonstrates practical defense-in-depth,
network access control, and security event analysis.


## Final System Verification

Following implementation of the Linux hardening
and firewall policies, final system verification
was performed on December 30, 2026.

| Security Component | Result |
|---|---|
| UFW firewall status | Active |
| Default inbound policy | Deny |
| Default outbound policy | Allow |
| Firewall startup configuration | Enabled |
| Firewall logging | Enabled (low) |
| Explicit inbound allow rules | 5 |
| Emergency rollback timer | Not scheduled |
| Pi-hole FTL | Operational |
| DNS filtering | Enabled |
| Default boot target | multi-user.target |

The firewall was configured to start automatically
during system boot. No emergency firewall rollback
timer remained scheduled.

Pi-hole continued listening on TCP and UDP port 53,
with DNS filtering enabled following implementation
of the security hardening controls.

## Final Security Outcomes

- Reduced listening network sockets from 20 to 16.
- Reduced running services from 21 to 18.
- Reduced maximum SSH authentication attempts
  from 6 to 3.
- Disabled remote root authentication.
- Restricted administrative network access.
- Implemented default-deny inbound firewall policies.
- Validated firewall enforcement using Nmap.
- Investigated 10 logged blocked TCP packets.
- Confirmed DNS resolution from a secondary client.
- Configured persistent firewall startup.

## Validation Limitations

Firewall startup configuration was verified through
systemctl. A post-hardening reboot test was not
performed during this verification.

IPv6-specific access restrictions were not
independently tested.

Secondary-client DNS resolution was confirmed,
but detailed administrative port test results
were not retained.

## Conclusion

The Raspberry Pi DNS security lab successfully
implements multiple complementary security controls
through service reduction, secure authentication,
DNS filtering, network access restrictions,
and host-based firewall monitoring.

Phase 6 Status: COMPLETE



## Skills Demonstrated

- Linux security auditing
- Network socket enumeration
- Attack surface assessment
- SSH configuration analysis
- Access control assessment
- Service dependency analysis
- Security configuration management
