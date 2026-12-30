
# Phase 4: DNS Security Testing

## Objective

Validate DNS resolution, domain filtering, and
security policy enforcement through controlled
client-side testing.

## Test Environment

- Administration client: macOS
- DNS server: Raspberry Pi 5
- DNS filtering service: Pi-hole v6
- Testing utility: dig
- DNS transport: UDP
- DNS service port: 53

## Baseline DNS Testing

Explicit DNS queries were directed to the
Pi-hole server without modifying system-wide
or household DNS settings.

```bash
dig @192.168.1.243 example.com
dig @192.168.1.243 google.com
dig @192.168.1.243 doubleclick.net
```

## Test Results

| Domain | Expected | Actual | Result |
|---|---|---|---|
| example.com | Allowed | Valid IPv4 addresses | PASS |
| google.com | Allowed | Valid IPv4 address | PASS |
| doubleclick.net | Blocked | 0.0.0.0 | PASS |

## DNS Response Analysis

| Domain | Response status | Query time |
|---|---|---|
| example.com | NOERROR | 66 ms |
| google.com | NOERROR | 25 ms |
| doubleclick.net | NOERROR | 180 ms |

Response times represent individual observations
rather than a formal performance benchmark.

## Blocklist Enforcement

The doubleclick.net query returned:

```text
doubleclick.net. 2 IN A 0.0.0.0
```

The DNS response also included Extended DNS
Error code 15 and a gravity filtering message.

This confirmed that Pi-hole enforced its
configured domain blocklist.

## Security Findings

- Legitimate DNS queries resolved successfully.
- Blocklisted domains received blocking responses.
- All test queries were answered by Pi-hole.
- A NOERROR response does not necessarily
  indicate that a domain was permitted.
- DNS filtering provides a defensive control
  against configured unwanted domains.

## Custom Security Policy Experiment

Status: In progress.

The next experiment will validate custom domain
blocking, query log correlation, and policy
rollback using a harmless example domain.

## Limitations

DNS filtering is not a comprehensive intrusion
detection or prevention system.

Clients using alternative DNS resolvers or
direct IP connections may bypass DNS filtering.

## Skills Demonstrated

- DNS protocol analysis
- DNS record interpretation
- Command-line network diagnostics
- Blocklist validation
- Defensive security control testing
- Security policy verification
