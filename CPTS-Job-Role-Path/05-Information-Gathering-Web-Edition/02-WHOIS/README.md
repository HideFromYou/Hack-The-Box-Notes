# 02 - WHOIS

## Overview

WHOIS is a query/response protocol used to access databases containing information about registered Internet resources. It is primarily associated with domain names, but can also provide information about IP address blocks and Autonomous Systems (AS).

It can be thought of as a public directory for looking up who registered or is responsible for an Internet resource.

## Basic Usage

Query a domain from the terminal:

```bash
whois inlanefreight.com
```

The HTB example includes fields such as:

```text
Domain Name: inlanefreight.com
Registry Domain ID: 2420436757_DOMAIN_COM-VRSN
Registrar WHOIS Server: whois.registrar.amazon
Registrar URL: https://registrar.amazon.com
Updated Date: 2023-07-03T01:11:15Z
Creation Date: 2019-08-05T22:43:09Z
```

## Common WHOIS Fields

| Field | Meaning |
|---|---|
| Domain Name | The domain being queried |
| Registrar | The company through which the domain was registered |
| Registrant Contact | The person or organisation that registered the domain |
| Administrative Contact | The person responsible for domain administration |
| Technical Contact | The person responsible for technical matters |
| Creation Date | When the domain was registered |
| Expiration Date | When the registration is due to expire |
| Name Servers | DNS servers associated with the domain |

Not every record exposes all contact details. Privacy services and redaction may hide registrant, administrative, or technical contact information.

## History of WHOIS

HTB highlights Elizabeth Feinler, a computer scientist who helped shape early Internet information services. In the 1970s, Feinler and her team at the Stanford Research Institute's Network Information Center (NIC) developed a directory to track network resources on ARPANET, including users, hostnames, and domain names. This was an early precursor to today's WHOIS directory.

## Why WHOIS Matters for Web Recon

### 1. Identifying Key Personnel
WHOIS records may reveal names, email addresses, or phone numbers for people responsible for a domain. This can support organisational reconnaissance and help identify potential social-engineering or phishing targets during an authorised assessment.

### 2. Discovering Network Infrastructure
Technical details such as name servers and related IP information provide clues about the target's infrastructure and may guide further reconnaissance.

### 3. Historical Data Analysis
Historical WHOIS services, such as WhoisFreaks, can show changes in domain ownership, contact details, or technical configuration over time. This can help trace changes in an organisation's digital presence.

## Practical Exercise - HTB

Command executed:

```bash
whois inlanefreight.com
```

### Observations from the terminal output

| Field | Observed value | Interpretation |
|---|---|---|
| Domain Name | INLANEFREIGHT.COM | Domain queried |
| Registrar | Amazon Registrar, Inc. | Registrar is Amazon Registrar |
| Registrar IANA ID | 468 | Registrar identifier |
| Creation Date | 2019-08-05 | Domain registration creation date |
| Updated Date | 2026-07-01 | Update date shown in the user's terminal output |
| Registry Expiry Date | 2027-08-05 | Expiration date shown in the user's terminal output |
| Name Servers | Four AWSDNS name servers | Indicates use of Amazon DNS name-server infrastructure |
| Domain Status | clientTransferProhibited | Transfer of the domain is restricted by the registrar |
| DNSSEC | unsigned | The record reports DNSSEC as unsigned |

The output also displayed the registrar's abuse contact. Registrant and administrative/technical contact details were not visible in the captured output.

### Pentester Interpretation

- The AWSDNS name servers indicate that the domain uses Amazon DNS infrastructure (commonly associated with Route 53).
- This does **not** prove that the website itself is hosted on AWS. DNS hosting and web hosting are separate.
- `clientTransferProhibited` is a domain transfer restriction; by itself, it is not evidence of a vulnerability.
- `DNSSEC: unsigned` means the WHOIS record reports the domain as unsigned. This is an observation to record, not proof on its own of an exploitable weakness.
- WHOIS registration data is different from DNS resolution data. WHOIS describes registration-related information; DNS queries retrieve DNS records and resolve names.

## Operational Note

The HTB notice stated that the Singapore (SG) Exam VPN servers were under maintenance and instructed users to use the Australia (AU) VPN servers instead.

## Key Takeaways

- WHOIS is useful for domain, IP block, and AS registration reconnaissance.
- Important fields include registrar, registrant/contacts, registration dates, and name servers.
- Historical WHOIS data can reveal changes over time.
- Treat exposed data as leads for further verification, not as proof of a vulnerability.
