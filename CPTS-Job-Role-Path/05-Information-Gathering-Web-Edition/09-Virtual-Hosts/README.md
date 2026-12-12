# Section 09 - Virtual Hosts

## Overview

After DNS sends traffic to the right server, the web server decides how to handle each request. Apache, Nginx, and IIS can host many websites on one server through virtual hosting. This section covers how that works and how to discover hidden virtual hosts (VHosts).

## How Virtual Hosts Work

A web server tells sites apart on the same IP address using the HTTP **Host header**, which every browser request includes.

| Concept | Description |
|---|---|
| **Subdomain** | An extension of a main domain (`blog.example.com`). Normally has its own DNS record, pointing to the same or a different IP |
| **Virtual host (VHost)** | A web server configuration that lets one server host several sites. Can be tied to a domain (`example.com`) or a subdomain (`dev.example.com`), each with its own settings |

If a VHost has no DNS record, it can still be reached by mapping the name to the IP in the local hosts file (`/etc/hosts`), which bypasses DNS.

Many sites have non-public subdomains that never appear in DNS. **VHost fuzzing** finds public and non-public subdomains and VHosts by testing many hostnames against one known IP.

Example Apache name-based configuration:

```apacheconf
<VirtualHost *:80>
    ServerName www.example1.com
    DocumentRoot /var/www/example1
</VirtualHost>

<VirtualHost *:80>
    ServerName www.example2.org
    DocumentRoot /var/www/example2
</VirtualHost>
```

Different domains on the same server are served by matching the Host header to `ServerName`.

## Server VHost Lookup

1. The browser sends an HTTP request to the IP of the domain.
2. The request carries the domain in the Host header.
3. The web server compares the Host header with its virtual host configuration.
4. It serves files from the matching document root.

The Host header works as a switch that selects which site is returned.

## Types of Virtual Hosting

| Type | How it distinguishes sites | Pros | Cons |
|---|---|---|---|
| **Name-based** | HTTP Host header | Most common, cheap, one IP is enough | Needs server support; limitations with SSL/TLS |
| **IP-based** | A unique IP per site | Works with any protocol, better isolation | Needs many IPs, expensive, less scalable |
| **Port-based** | Different ports on the same IP (80, 8080) | Useful when IPs are limited | Less common; port must be in the URL |

## Virtual Host Discovery Tools

| Tool | Description |
|---|---|
| **gobuster** | Directory brute-forcer that also has a `vhost` mode; fast, custom wordlists |
| **Feroxbuster** | Rust-based, supports recursion, wildcard discovery, filters |
| **ffuf** | Fast web fuzzer; can fuzz the Host header |

### gobuster

It sends requests with different Host headers to one IP and analyses the responses. Preparation:

1. **Target identification:** find the web server IP through DNS lookups or other recon.
2. **Wordlist preparation:** a ready list such as SecLists, or a custom one based on the target's industry and naming conventions.

```bash
gobuster vhost -u http://<target_IP> -w <wordlist> --append-domain
```

| Flag | Meaning |
|---|---|
| `vhost` | Virtual host mode |
| `-u` | Target URL (IP or hostname, with port if not 80) |
| `-w` | Wordlist |
| `--append-domain` | Appends the base domain to each word. Required in newer Gobuster versions; older ones did this by default |
| `-t` | Number of threads (faster) |
| `-k` | Ignore SSL/TLS certificate errors |
| `-o` | Save output to a file |

Academy example:

```bash
gobuster vhost -u http://inlanefreight.htb:81 -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt --append-domain
```

Output lines look like `Found: forum.inlanefreight.htb:81 Status: 200 [Size: 100]`.

## Pentester Mindset

- A VHost can exist with no DNS record at all, so DNS enumeration alone misses it.
- Add each discovered name to `/etc/hosts` with the target IP, then browse it.
- Compare `Status` and `Size` in the output: responses that differ from the default site are the real hits.
- VHost fuzzing creates a lot of traffic and can be detected by an IDS or WAF. Get authorisation first.

## Section Status

Theory notes are based on HTB Academy Section 09 - Virtual Hosts. No lab answers are recorded here.
