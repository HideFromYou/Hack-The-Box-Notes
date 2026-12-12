# Section 07 - Subdomain Bruteforcing

## Overview

Subdomain brute-force enumeration is an active discovery technique. It tests a pre-defined list of candidate names against the target domain and keeps the ones that resolve.

## The Four Steps

1. **Wordlist selection:** choose the list of candidate names.
   - **General-purpose:** broad lists of common names (`dev`, `staging`, `blog`, `mail`, `admin`, `test`). Useful when the naming conventions are unknown.
   - **Targeted:** built for an industry, technology, or naming pattern. More efficient and gives fewer false positives.
   - **Custom:** built from specific keywords, patterns, or intelligence gathered elsewhere.
2. **Iteration and querying:** a tool appends each word to the main domain (`dev.example.com`, `staging.example.com`).
3. **DNS lookup:** each candidate is queried, typically for an A or AAAA record, to see whether it resolves.
4. **Filtering and validation:** resolving names are kept as valid subdomains. They can be validated further, for example by opening them in a browser.

## Tools

| Tool | Description |
|---|---|
| `dnsenum` | Comprehensive DNS enumeration tool with dictionary and brute-force support |
| `fierce` | Recursive subdomain discovery with wildcard detection |
| `dnsrecon` | Combines multiple DNS reconnaissance techniques with customisable output formats |
| `amass` | Actively maintained subdomain discovery tool, integrates with other tools and many data sources |
| `assetfinder` | Simple, lightweight subdomain finder using various techniques |
| `puredns` | Flexible DNS brute-forcing tool that resolves and filters results effectively |

## dnsenum

`dnsenum` is a command-line tool written in Perl for DNS reconnaissance. Its main functions:

- **DNS record enumeration:** A, AAAA, NS, MX, and TXT records.
- **Zone transfer attempts:** tries zone transfers against the discovered name servers automatically.
- **Subdomain brute-forcing:** tests names from a wordlist.
- **Google scraping:** finds extra subdomains through search results.
- **Reverse lookup:** finds domains associated with an IP address.
- **WHOIS lookups:** gathers ownership and registration details.

### Example

```bash
dnsenum --enum inlanefreight.com -f /usr/share/seclists/Discovery/DNS/subdomains-top1million-20000.txt -r
```

| Part | Meaning |
|---|---|
| `--enum` | Shortcut that enables a set of tuning options |
| `-f <wordlist>` | Wordlist used for brute-forcing (here the SecLists top 20,000 subdomains; adjust the path to your SecLists installation) |
| `-r` | Recursive brute-forcing: when a subdomain is found, its own subdomains are enumerated as well |

The output lists the host's addresses first, then the subdomains found by brute force (for example `www` and `support`) with their TTL, record type, and IP address.

## Pentester Mindset

- Brute force sends many queries to the target's DNS infrastructure, so it is active and detectable. Get authorisation first and respect rate limits.
- The quality of the result depends on the wordlist. If one list finds nothing, try another one.
- Combine tools: they use different logic and wordlists, and one can find names the other misses.
- Combine brute force with passive sources (certificate transparency logs, search engines) from Section 06.
- Confirm that a discovered host really belongs to the organisation and is in scope before testing it.

## Section Status

Theory notes are based on HTB Academy Section 07 - Subdomain Bruteforcing. No lab answers are recorded here because none were provided as verified results for this section.
