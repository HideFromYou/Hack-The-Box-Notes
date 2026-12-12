# Section 10 - Certificate Transparency Logs

## Overview

SSL/TLS certificates verify a website's identity and encrypt traffic. Issuing certificates is not foolproof: rogue or mis-issued certificates can be used to impersonate sites, intercept data, or spread malware. Certificate Transparency (CT) logs exist to make that visible.

## What Are CT Logs

CT logs are public, append-only ledgers of issued SSL/TLS certificates. Every time a Certificate Authority (CA) issues a certificate, it must submit it to multiple CT logs. Independent organisations run the logs and anyone can inspect them.

| Purpose | Explanation |
|---|---|
| **Early detection of rogue certificates** | Owners and researchers can spot suspicious or mis-issued certificates and get them revoked quickly |
| **CA accountability** | A CA that breaks the rules leaves public evidence, which can lead to sanctions or loss of trust |
| **Strengthening the Web PKI** | Public oversight improves the integrity of the trust system behind secure communication |

## CT Logs and Web Recon

Brute forcing depends on the wordlist. CT logs do not guess: they are a historical record of certificates issued for a domain and its subdomains.

- Finds subdomains that are not easy to guess.
- Finds subdomains that are no longer active, or that had old/expired certificates. These can still run outdated software or configurations that may be vulnerable.
- Fully passive: the target is never contacted.

## Searching CT Logs

| Tool | Key features | Pros | Cons |
|---|---|---|---|
| **crt.sh** | Web interface, simple search by domain, certificate details and SAN entries | Free, easy, no registration | Limited filtering and analysis |
| **Censys** | Search engine for internet-connected devices, advanced filtering by domain, IP, certificate attributes, API access | Extensive data and filters | Requires registration (free tier available) |

## crt.sh from the Terminal

```bash
curl -s "https://crt.sh/?q=<domain>&output=json" | jq -r '.[] | select(.name_value | contains("<keyword>")) | .name_value' | sort -u
```

| Part | Meaning |
|---|---|
| `curl -s "https://crt.sh/?q=<domain>&output=json"` | Fetches the crt.sh results for the domain as JSON (`-s` hides the progress bar) |
| `jq -r '.[]'` | Iterates over every certificate entry; `-r` prints raw strings without quotes |
| `select(.name_value \| contains("<keyword>"))` | Keeps only entries whose `name_value` (domain or subdomain) contains the keyword |
| `.name_value` | Prints just the name |
| `sort -u` | Sorts alphabetically and removes duplicates |

The Academy example searches `facebook.com` for the keyword `dev`. The result includes wildcard entries (`*.dev.facebook.com`) and hosts such as `secure.dev.facebook.com` and `newdev.facebook.com`.

## Pentester Mindset

- Use CT logs early: they are passive and give a broad, historical subdomain list.
- Wildcard entries (`*.example.com`) show that a wildcard certificate exists, not the real hostnames behind it.
- Search for interesting keywords (`dev`, `test`, `staging`, `admin`, `vpn`) to pick out the likely weak spots.
- A name in a log does not mean the host is alive. Resolve each name afterwards and check it is in scope.
- Combine with brute forcing and zone transfers: each method finds different subdomains.

## Section Status

Theory notes are based on HTB Academy Section 10 - Certificate Transparency Logs. No lab answers are recorded here.
