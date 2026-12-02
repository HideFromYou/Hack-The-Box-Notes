# 01 - Introduction

## Overview

Web reconnaissance is the systematic collection of information about a target website or web application. It is part of the Information Gathering phase and prepares the tester for later vulnerability assessment and exploitation.

## Goals of Web Reconnaissance

1. **Identifying Assets** - Discover publicly accessible web pages, subdomains, IP addresses, and technologies.
2. **Discovering Hidden Information** - Look for exposed backup files, configuration files, and internal documentation.
3. **Analysing the Attack Surface** - Understand technologies, configurations, and possible entry points.
4. **Gathering Intelligence** - Collect relevant information about personnel, email addresses, and behaviour patterns that may inform further assessment.

Attackers can use reconnaissance to tailor attacks. Defenders can use the same process to identify and remediate weaknesses proactively.

## Types of Reconnaissance

### Active Reconnaissance

Active reconnaissance involves directly interacting with the target.

| Technique | Purpose / Example | Tools | Detection Risk (HTB) |
|---|---|---|---|
| Port Scanning | Identify open ports and services, e.g. HTTP/HTTPS | Nmap, Masscan, Unicornscan | High |
| Vulnerability Scanning | Probe for known vulnerabilities and misconfigurations | Nessus, OpenVAS, Nikto | High |
| Network Mapping | Map network paths, devices, and topology | Traceroute, Nmap | Medium to High |
| Banner Grabbing | Retrieve service banners and software information | Netcat, curl | Low |
| OS Fingerprinting | Identify the target operating system (e.g. Nmap `-O`) | Nmap, Xprobe2 | Low (as classified in the HTB table) |
| Service Enumeration | Identify service versions (e.g. Nmap `-sV`) | Nmap | Low |
| Web Spidering | Crawl pages, directories, and files | Burp Suite Spider, OWASP ZAP Spider, Scrapy | Low to Medium |

Active reconnaissance can provide a direct and detailed view, but direct traffic may trigger monitoring systems or raise suspicion.

### Passive Reconnaissance

Passive reconnaissance gathers information without directly interacting with the target system, relying on publicly available sources.

| Technique | Purpose / Example | Tools / Sources | Detection Risk (HTB) |
|---|---|---|---|
| Search Engine Queries | Find public websites, profiles, and news | Google, DuckDuckGo, Bing, Shodan | Very Low |
| WHOIS Lookups | Retrieve domain registration information | `whois`, online WHOIS services | Very Low |
| DNS Analysis | Identify DNS records, mail servers, and infrastructure | `dig`, `nslookup`, `host`, dnsenum, fierce, dnsrecon | Very Low |
| Web Archive Analysis | Review historical website snapshots | Wayback Machine | Very Low |
| Social Media Analysis | Gather publicly available organisational and personnel information | LinkedIn, Twitter, Facebook, OSINT tools | Very Low |
| Code Repository Analysis | Search public repositories for exposed credentials or code issues | GitHub, GitLab | Very Low |

Passive reconnaissance is generally stealthier, but its results are limited to information already available through public sources.

## Key Distinction

- **Active:** directly interacts with the target; generally more detectable.
- **Passive:** uses public information without directly contacting the target; generally less detectable.

## Pentester Takeaways

- Build an overview of the target before testing individual weaknesses.
- Identify assets, exposed information, technologies, and possible entry points.
- Choose reconnaissance methods with awareness of the engagement scope and detection risk.
- HTB introduces WHOIS as the first topic in this module.
