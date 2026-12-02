# Section 04 - DNS

## Overview

DNS (Domain Name System) translates human-readable domain names into IP addresses so computers can communicate with the correct hosts. It acts like the Internet's navigation system: users request names, while network communication relies on numerical IP addresses.

## How DNS Resolution Works

1. The computer checks its local DNS cache.
2. If the answer is not cached, it asks a DNS resolver, often provided by the ISP.
3. The resolver begins recursive resolution by querying a root name server.
4. The root server directs it to the relevant Top-Level Domain (TLD) name server, such as `.com`.
5. The TLD server points it to the domain's authoritative name server.
6. The authoritative server returns the relevant DNS record.
7. The resolver returns and caches the result; the computer can then connect to the destination IP.

## Hosts File

The hosts file provides local hostname-to-IP mappings and can override normal DNS resolution.

- Windows: `C:\\Windows\\System32\\drivers\\etc\\hosts`
- Linux/macOS: `/etc/hosts`

Format:

```text
<IP Address> <Hostname> [<Alias> ...]
```

Examples:

```text
127.0.0.1       localhost
192.168.1.10    devserver.local
127.0.0.1       myapp.local
0.0.0.0         unwanted-site.com
```

Editing requires administrator/root privileges. Changes take effect immediately. In HTB labs, a hostname can be mapped to a target IP in `/etc/hosts` when name-based access is required.

## DNS Zones and Zone Files

A DNS zone is a managed portion of the domain namespace. A zone file stores the resource records for that zone.

Simplified example based on the Academy material:

```dns
$TTL 3600
@       IN SOA   ns1.example.com. admin.example.com. (
                2024060401
                3600
                900
                604800
                86400 )

@       IN NS    ns1.example.com.
@       IN NS    ns2.example.com.
@       IN MX 10 mail.example.com.
www     IN A     192.0.2.1
mail    IN A     198.51.100.1
ftp     IN CNAME www.example.com.
```

The example defines authoritative name servers (NS), a mail server (MX), address records (A), and an alias (CNAME).

## DNS Record Types

| Record | Purpose |
|---|---|
| A | Maps a hostname to an IPv4 address |
| AAAA | Maps a hostname to an IPv6 address |
| CNAME | Creates an alias pointing to another hostname |
| MX | Identifies mail servers for a domain |
| NS | Identifies/delegates to authoritative name servers |
| TXT | Stores text, often for verification or security policies such as SPF |
| SOA | Stores administrative information about a DNS zone |
| SRV | Defines the hostname and port for a specific service |
| PTR | Maps an IP address to a hostname for reverse DNS |

The `IN` class shown in records means Internet. Other classes exist, but are rarely used in modern configurations.

## Why DNS Matters for Web Reconnaissance

- **Asset discovery:** Records can expose subdomains, mail servers, name servers, and aliases to older infrastructure.
- **Infrastructure mapping:** NS records can provide clues about DNS providers; A records can identify IP addresses for hosts such as load balancers.
- **Change monitoring:** New subdomains or TXT records can reveal changes in infrastructure or third-party services.

DNS findings are leads for further investigation, not proof of a vulnerability. Correlate them with other evidence.

## Practical Commands

Query an IPv4 A record:

```bash
dig inlanefreight.com A +short
```

Reverse DNS lookup for an IP address (PTR):

```bash
dig -x 134.209.24.248 +short
```

Alternative:

```bash
host 134.209.24.248
```

A direct query such as `dig inlanefreight.com PTR` asks for a PTR record on the domain name itself; it is not the reverse lookup requested when starting with an IP address.

Useful output fields:
- `status: NOERROR`: the DNS query completed without a DNS error; it does not guarantee an answer was returned.
- `ANSWER: 0`: no answer records were returned for that query.
- `NXDOMAIN`: the queried DNS name does not exist.
- `PTR`: the reverse-DNS record type that returns a hostname.

## Pentester Notes

- DNS is a reconnaissance source, not just a name-resolution service.
- Distinguish forward lookups (name to address) from reverse lookups (address to name).
- A CNAME pointing to outdated infrastructure can identify an asset worth investigating.
- An IP shared by multiple hostnames does not prove that the hosts run the same application.
- Treat DNS observations as clues and validate them before drawing conclusions.

## Section Status

Theory documented from HTB Academy Section 04 - DNS. Practical command examples are included; only results explicitly observed during the lab should be treated as confirmed findings.
