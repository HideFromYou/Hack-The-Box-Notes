# Section 06 - Subdomains

## Overview

A subdomain is an extension of a primary domain that is often used to organise separate website sections or services.

Examples:

- `blog.example.com` - blog
- `shop.example.com` - online store
- `mail.example.com` - email services

## Why Subdomains Matter in Web Reconnaissance

Subdomains may host resources that are not directly linked from the main website. The Academy highlights four areas of interest:

1. **Development and staging environments:** These may have weaker security controls or expose information while new features are being tested.
2. **Hidden login portals:** Administrative panels or login pages may exist on separate hostnames.
3. **Legacy applications:** Forgotten applications may run outdated software with known vulnerabilities.
4. **Sensitive information:** Misconfigured subdomains may expose confidential documents, internal data, or configuration files.

These are potential investigation leads, not proof that a subdomain is vulnerable.

## Subdomain Enumeration

Subdomain enumeration is the systematic identification and listing of subdomains belonging to a target domain.

From a DNS perspective, subdomains are commonly represented by:

- **A records:** Map a hostname to an IPv4 address.
- **AAAA records:** Map a hostname to an IPv6 address.
- **CNAME records:** Create aliases that point to another hostname or domain.

## Active Subdomain Enumeration

Active enumeration directly interacts with the target domain's DNS infrastructure.

### DNS Zone Transfer

A zone transfer attempts to retrieve DNS zone data from a name server. If a server is misconfigured and permits an unauthorised transfer, it may disclose a list of records and subdomains. The Academy notes that this is rarely successful because servers are generally configured to restrict unauthorised transfers.

### Brute-Force Enumeration

Brute-force enumeration systematically tests possible subdomain names against the target. Tools use wordlists containing common or customised names.

Tools mentioned in the Academy include:

- `dnsenum`
- `ffuf`
- `gobuster`

## Passive Subdomain Enumeration

Passive enumeration uses external information sources without directly querying the target's DNS servers.

### Certificate Transparency (CT) Logs

CT logs are public repositories of SSL/TLS certificates. A certificate's Subject Alternative Name (SAN) field may list multiple domain names, revealing subdomains associated with the organisation.

### Search Engines

Search engines such as Google and DuckDuckGo can be queried with operators such as:

```text
site:example.com
```

This restricts results to pages associated with the specified domain.

### Online DNS Databases and Tools

External services aggregate DNS information from multiple sources. They can provide subdomain leads without direct interaction with the target's DNS servers.

## Active vs Passive

| Aspect | Active | Passive |
|---|---|---|
| Direct interaction with target DNS | Yes | No |
| Detectability | Generally higher | Generally lower |
| Control over discovery | More direct | Depends on external sources |
| Coverage | Can be more comprehensive | May miss existing subdomains |
| Examples | Zone transfer attempts, brute force | CT logs, search engines, DNS databases |

The Academy recommends combining both approaches for more thorough subdomain discovery.

## Pentester Mindset

- Subdomains expand the organisation's externally visible attack surface.
- Prioritise findings such as staging systems, administrative portals, legacy applications, and exposed files for authorised validation.
- A discovered hostname is an asset lead, not automatically a vulnerability.
- Keep track of the discovery source (DNS query, CT log, search engine, or third-party database) so findings can be validated and reproduced.

## Section Status

Theory notes are based on HTB Academy Section 06 - Subdomains. No specific target subdomain findings or lab answers are recorded here because none were provided as verified results for this section.
