
# Phase 3: Pi-hole Deployment

## Objective

Deploy a dedicated DNS filtering and monitoring
service on a Raspberry Pi 5 to establish network
visibility and domain-based security controls.

## Installation Method

The official Pi-hole installation script was
downloaded and inspected before execution.

```bash
wget -O basic-install.sh https://install.pi-hole.net
less basic-install.sh
sudo bash basic-install.sh
```

Downloading and inspecting the script before
execution provides an opportunity to review
third-party code before granting elevated privileges.

This inspection does not constitute a full
security audit.

## Deployment Configuration

| Parameter | Configuration |
|---|---|
| Platform | Raspberry Pi 5 |
| Architecture | ARM64 |
| Network interface | wlan0 |
| DNS port | 53 |
| Upstream resolver | Cloudflare |
| Domain blocking | Enabled |
| Query logging | Enabled |
| Administration interface | Enabled |
| Privacy level | 0 |

## Installed Versions

| Component | Version |
|---|---|
| Pi-hole Core | v6.7 |
| Web Interface | v6.6.2 |
| FTL Engine | v6.9.1 |

## Service Verification

The following commands were executed to verify
the installation and service availability.

```bash
sudo pihole status
pihole -v
sudo systemctl status pihole-FTL --no-pager
```

### Verification Results

- FTL service active and running.
- DNS listening on port 53.
- IPv4 and IPv6 supported.
- TCP and UDP listeners operational.
- Domain blocking enabled.
- Automatic service startup enabled.
- Configuration file parsed successfully.

## Permission and Access Control

Executing the Pi-hole status command without
elevated privileges produced a permission warning
when accessing:

`/etc/pihole/pihole.toml`

The warning demonstrates restricted access to
application configuration files.

The appropriate troubleshooting approach is to
execute the authorized administrative command
with sudo rather than weakening file permissions.

## Administration Dashboard

The Pi-hole web administration interface was
successfully accessed from the administration
client over the local network.

The dashboard provides visibility into:

- Total DNS queries
- Blocked DNS queries
- Query history
- Client activity
- Domain filtering statistics

## Security Considerations

- No external port forwarding was configured.
- Household-wide DNS settings remain unchanged.
- Administrative credentials are excluded from
  project documentation.
- DNS logging will be limited to authorized testing.
- Pi-hole provides DNS-layer filtering but is not
  a replacement for a firewall or intrusion
  detection system.

## Skills Demonstrated

- DNS infrastructure deployment
- Linux service administration
- Application configuration
- TCP and UDP fundamentals
- Privilege management
- Service availability verification
- Security monitoring infrastructure

## Outcome

Successfully deployed and verified a functional
Pi-hole DNS filtering service on a headless
Raspberry Pi Linux server.

## Next Phase

Conduct controlled DNS resolution and domain
blocking tests using an authorized client.
