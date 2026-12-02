# Information Gathering - Web Edition

## Overview

Notes from the Hack The Box Academy **Information Gathering - Web Edition** module.

**HTB progress:** 3 / 19 sections completed (15.79%).

## Lessons

| # | Topic | Status |
|---|---|---|
| 01 | [Introduction](01-Introduction/README.md) | Completed |
| 02 | [WHOIS](02-WHOIS/README.md) | Completed |
| 03 | [Utilising WHOIS](03-Utilising-WHOIS/README.md) | Completed |
| 04–19 | Upcoming sections | Not started |

## Skills Practiced

- Distinguishing active and passive reconnaissance.
- Identifying assets, exposed information, and attack-surface clues.
- Querying WHOIS registration data from the terminal.
- Interpreting registrar, registration dates, name servers, domain status, and DNSSEC fields.
- Using WHOIS in phishing investigations, malware analysis, and threat intelligence.
- Correlating registration patterns and shared DNS infrastructure while distinguishing indicators from proof.

## Tools Used

- `whois`
- `grep`

## Key Takeaways

- Reconnaissance builds an initial picture of a target before vulnerability assessment.
- Active reconnaissance directly interacts with the target and is generally more detectable.
- Passive reconnaissance relies on public information and is generally stealthier.
- WHOIS provides registration-related information; DNS queries are used to retrieve DNS records and resolve domain names.
- WHOIS data can support investigations of phishing domains, malware C2 infrastructure, and threat actor infrastructure.
- Name-server information can guide further infrastructure reconnaissance, but does not by itself identify the web-hosting provider.
- WHOIS observations should be correlated with other evidence before drawing conclusions.
