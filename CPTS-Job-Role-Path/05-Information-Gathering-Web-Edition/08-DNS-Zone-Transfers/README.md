# Section 08 - DNS Zone Transfers

## Overview

Brute force is not the only way to find subdomains. A DNS zone transfer is a less invasive and often more efficient method, if the target DNS server is misconfigured.

## What Is a Zone Transfer

A zone transfer is a wholesale copy of all DNS records in a zone (a domain and its subdomains) from one name server to another. It keeps DNS servers consistent and redundant. If it is not secured, an unauthorised party can download the entire zone file.

### How It Works

1. **Zone transfer request (AXFR):** the secondary server asks the primary server for a full zone transfer.
2. **SOA record transfer:** the primary server (after possibly authenticating the secondary) answers with its Start of Authority record. The SOA serial number tells the secondary whether its data is current.
3. **DNS records transmission:** the primary server sends all records one by one (A, AAAA, MX, CNAME, NS, and others).
4. **Zone transfer complete:** the primary server signals the end of the transfer.
5. **Acknowledgement (ACK):** the secondary server confirms receipt, which completes the process.

## The Vulnerability

The risk lies in who is allowed to request a transfer. In the early days of the internet, answering any client was common practice. A server that still does this gives anyone a complete map of the DNS infrastructure:

| Information | Why it matters |
|---|---|
| **Subdomains** | A complete list, including ones not linked from the website: development servers, staging environments, admin panels |
| **IP addresses** | Possible targets for further reconnaissance |
| **Name server records** | Reveal the hosting provider and possible misconfigurations |

## Remediation

Most administrators have fixed this. Modern DNS servers allow zone transfers only to trusted secondary servers. Misconfigurations still happen through human error or outdated practices, so attempting a zone transfer (with authorisation) remains a valuable reconnaissance step. Even a failed attempt can show how the DNS server is configured.

## Exploiting Zone Transfers

```bash
dig axfr @<nameserver> <domain>
```

| Part | Meaning |
|---|---|
| `axfr` | Requests a full zone transfer |
| `@<nameserver>` | The name server responsible for the zone |
| `<domain>` | The zone to copy |

The Academy demonstrates this against `zonetransfer.me`, a service set up on purpose to show the risks of zone transfers, using the name server `nsztm1.digi.ninja`. The response contains the SOA record followed by records such as HINFO, TXT, MX, A, NS, SRV, PTR, and AFSDB, and ends with the transfer statistics (number of records, messages, and bytes).

If the server refuses the transfer, no records are returned.

## Pentester Mindset

- Try a zone transfer early: if it fails it costs almost nothing, and if it works it replaces a long brute-force run.
- Find the name servers first (`dig ns <domain>`), then request the transfer from each one. Different name servers can have different rules.
- Read the whole output, especially TXT records and any sub-zone names such as `internal`. A sub-zone can be requested separately.
- Only run it against systems you are authorised to test.

## Section Status

Theory notes are based on HTB Academy Section 08 - DNS Zone Transfers. No lab answers are recorded here because none were provided as verified results for this section.
