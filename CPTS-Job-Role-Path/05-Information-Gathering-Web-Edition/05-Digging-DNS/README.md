# Section 05 - Digging DNS

## Overview

This section moves from DNS fundamentals to practical tools and techniques used to leverage DNS for web reconnaissance.

## DNS Reconnaissance Tools

| Tool | Key features | Use cases |
|---|---|---|
| `dig` | Supports multiple query types (A, MX, NS, TXT, etc.) and detailed output | Manual DNS queries, zone-transfer attempts where permitted, troubleshooting, and record analysis |
| `nslookup` | Simpler DNS lookup tool, primarily for A, AAAA, and MX records | Basic DNS queries and quick resolution/mail-server checks |
| `host` | Streamlined lookup tool with concise output | Quick A, AAAA, and MX checks |
| `dnsenum` | Automated DNS enumeration, dictionary attacks, brute-forcing, and zone-transfer attempts | Subdomain discovery and DNS information gathering |
| `fierce` | DNS reconnaissance and subdomain enumeration, including recursive search and wildcard detection | Identifying subdomains and potential targets |
| `dnsrecon` | Combines multiple DNS reconnaissance techniques and supports different output formats | Comprehensive DNS enumeration |
| `theHarvester` | OSINT tool that gathers information from multiple sources, including email addresses and DNS-related data | Collecting email addresses, employee information, and related domain intelligence |
| Online DNS lookup services | Web interfaces for DNS lookups | Convenient basic lookups when command-line tools are unavailable |

## The Domain Information Groper: dig

The `dig` command (Domain Information Groper) is a flexible utility for querying DNS servers and retrieving DNS records. Its detailed and customisable output makes it useful for manual DNS reconnaissance and troubleshooting.

### Common dig Commands

| Command | Description |
|---|---|
| `dig domain.com` | Performs a default A-record lookup |
| `dig domain.com A` | Retrieves the IPv4 A record |
| `dig domain.com AAAA` | Retrieves the IPv6 AAAA record |
| `dig domain.com MX` | Retrieves mail-exchange records |
| `dig domain.com NS` | Identifies name servers for the domain |
| `dig domain.com TXT` | Retrieves TXT records |
| `dig domain.com CNAME` | Queries the CNAME record |
| `dig domain.com SOA` | Retrieves the Start of Authority record |
| `dig @1.1.1.1 domain.com` | Sends the query to the specified DNS server (1.1.1.1) |
| `dig +trace domain.com` | Shows the DNS resolution path |
| `dig -x 192.168.1.1` | Performs a reverse lookup for an IP address |
| `dig +short domain.com` | Displays concise answer output |
| `dig +noall +answer domain.com` | Displays only the answer section |
| `dig domain.com ANY` | Requests available record information; many servers ignore ANY queries to reduce load and abuse (RFC 8482) |

### Operational Caution

Some DNS servers can detect and block excessive queries. Respect rate limits and obtain permission before conducting extensive DNS reconnaissance.

## Reading dig Output

The Academy demonstrates:

```bash
dig google.com
```

The example output includes:

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 16449
;; flags: qr rd ad; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0

;; QUESTION SECTION:
;google.com. IN A

;; ANSWER SECTION:
google.com. 0 IN A 142.251.47.142

;; Query time: 0 msec
;; SERVER: 172.23.176.1#53(172.23.176.1) (UDP)
;; MSG SIZE rcvd: 54
```

### Header

- `opcode: QUERY`: identifies the operation as a DNS query.
- `status: NOERROR`: the DNS query completed without a DNS error.
- `id`: unique identifier for this DNS transaction.
- `qr`: response flag; the message is a response.
- `rd`: recursion desired; the client requested recursive resolution.
- `ad`: authentic-data flag; the resolver indicates that the data is authentic according to DNSSEC validation.
- `QUERY`, `ANSWER`, `AUTHORITY`, and `ADDITIONAL` counts show the number of records in each section.

The example also displays: `WARNING: recursion requested but not available`. This indicates that recursion was requested but the responding server does not offer it.

### Question Section

`google.com. IN A` identifies the question: retrieve the IPv4 A record for google.com.

### Answer Section

`google.com. 0 IN A 142.251.47.142` is the returned record in the Academy example.

- `A`: IPv4 address record.
- `0`: TTL value shown in the example, indicating the remaining cache lifetime reported by that response.
- `142.251.47.142`: returned IPv4 address in the Academy example.

### Footer

- `Query time`: time taken to process and receive the query response.
- `SERVER`: DNS server that provided the response and its port.
- `WHEN`: timestamp of the query.
- `MSG SIZE rcvd`: size of the received DNS message.

### OPT Pseudosection and EDNS

An OPT pseudo-section may appear in dig output. It is associated with Extension Mechanisms for DNS (EDNS), which supports additional DNS capabilities, including larger message sizes and DNSSEC-related support.

## Concise Output with +short

When only the answer is needed, use:

```bash
dig +short hackthebox.com
```

The Academy example returned:

```text
104.18.20.126
104.18.21.126
```

A domain can return multiple IP addresses.

## Pentester Notes

- Choose the DNS record type according to the information you need: A/AAAA for addresses, MX for mail servers, NS for name servers, TXT for text-based configuration, and SOA for zone administration details.
- Use `@server` when you need to query a particular DNS resolver.
- Use `+trace` to inspect the resolution path.
- Use `-x` for reverse DNS lookups when starting from an IP address.
- Use `+short` or `+noall +answer` to reduce output when parsing results.
- An ANY query is not guaranteed to return all records; many DNS servers ignore or limit it.
- Excessive DNS queries may be detected or rate-limited. Perform reconnaissance only with authorisation and within the agreed scope.

## Section Status

Notes document the HTB Academy Section 05 - Digging DNS material and its command examples. The Google and Hack The Box outputs above are examples supplied by the Academy, not results independently observed in the user's lab.
