# Information Gathering - Web Edition

## Overview

Notes from the Hack The Box Academy **Information Gathering - Web Edition** module.

**HTB progress:** 10 / 19 sections completed (52.63%).  
**Repository documentation:** Sections 01–10 documented.

## Lessons

| # | Topic | Status |
|---|---|---|
| 01 | [Introduction](01-Introduction/README.md) | Completed |
| 02 | [WHOIS](02-WHOIS/README.md) | Completed |
| 03 | [Utilising WHOIS](03-Utilising-WHOIS/README.md) | Completed |
| 04 | [DNS](04-DNS/README.md) | Documented |
| 05 | [Digging DNS](05-Digging-DNS/README.md) | Documented |
| 06 | [Subdomains](06-Subdomains/README.md) | Documented |
| 07 | [Subdomain Bruteforcing](07-Subdomain-Bruteforcing/README.md) | Documented |
| 08 | [DNS Zone Transfers](08-DNS-Zone-Transfers/README.md) | Documented |
| 09 | [Virtual Hosts](09-Virtual-Hosts/README.md) | Documented |
| 10 | [Certificate Transparency Logs](10-Certificate-Transparency-Logs/README.md) | Documented |
| 11–19 | Upcoming sections | Not started |

## Skills Practiced

- Distinguishing active and passive reconnaissance.
- Identifying assets, exposed information, and attack-surface clues.
- Querying WHOIS registration data from the terminal.
- Understanding DNS resolution, hosts files, DNS zones, and common DNS record types.
- Distinguishing active and passive subdomain enumeration techniques.
- Interpreting registrar, registration dates, name servers, domain status, and DNSSEC fields.
- Using WHOIS in phishing investigations, malware analysis, and threat intelligence.
- Correlating registration patterns and shared DNS infrastructure while distinguishing indicators from proof.

## Tools Used

- `whois`
- `grep`
- `dig`
- `host`
- `dnsenum`
- `nslookup`
- `fierce`
- `dnsrecon`
- `theHarvester`

## Key Takeaways

- Reconnaissance builds an initial picture of a target before vulnerability assessment.
- Active reconnaissance directly interacts with the target and is generally more detectable.
- Passive reconnaissance relies on public information and is generally stealthier.
- WHOIS provides registration-related information; DNS queries are used to retrieve DNS records and resolve domain names.
- WHOIS data can support investigations of phishing domains, malware C2 infrastructure, and threat actor infrastructure.
- Name-server information can guide further infrastructure reconnaissance, but does not by itself identify the web-hosting provider.
- WHOIS observations should be correlated with other evidence before drawing conclusions.
- DNS records and subdomain discovery expand the picture of a target's externally visible infrastructure; findings require validation.
