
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

### Objective

Validate administrator-defined DNS filtering
rules through baseline testing, policy enforcement,
event correlation, and policy rollback.

### Methodology

1. Establish baseline DNS resolution for example.org.
2. Create an exact domain denylist rule in Pi-hole.
3. Repeat the DNS query to verify enforcement.
4. Correlate client-side results with Pi-hole logs.
5. Remove the custom denylist rule.
6. Verify restoration of normal DNS resolution.

The following command was used during each stage:

```bash
dig @192.168.1.243 example.org
```

### Experimental Results

| Stage | Timestamp (PST) | DNS Response | Result |
|---|---|---|---|
| Baseline | 12:41:38 | Valid IPv4 addresses | PASS |
| Enforcement | 12:43:31 | 0.0.0.0 | PASS |
| Rollback | 12:44:27 | Original IPv4 addresses | PASS |

### Response Time Observations

| Stage | Client Query Time | Pi-hole Processing Time |
|---|---|---|
| Baseline | 41 ms | 15.6 ms |
| Enforcement | 53 ms | 0.8 ms |
| Rollback | 190 ms | 0.8 ms |

These measurements represent individual observations
and are not intended as a performance benchmark.

### Security Event Correlation

Pi-hole query logs were inspected to correlate
client-side DNS requests with server-side events.

The timestamps, requested domains, record types,
client identifiers, and filtering statuses were
consistent with the controlled experiment.

### Extended DNS Error Analysis

The blocked response contained Extended DNS Error
code 15 and a denylist indicator, confirming
administrator-defined policy enforcement.

The rollback response contained Extended DNS Error
code 3 and a TTL of zero, indicating a stale
cached DNS response.

### Security Findings

- Custom DNS filtering policies were successfully enforced.
- Client-side activity was correlated with server-side logs.
- Existing blocklists and custom deny rules were distinguished.
- DNS resolution was successfully restored after policy rollback.
- DNS caching behavior was observed and analyzed.

## Skills Demonstrated

- DNS protocol analysis
- DNS record interpretation
- Command-line network diagnostics
- Blocklist validation
- Defensive security control testing
- Security policy verification
  
### Outcome

All three stages of the controlled experiment passed.

The experiment demonstrated the complete lifecycle
of a DNS security policy, including baseline testing,
implementation, validation, monitoring, and rollback.
