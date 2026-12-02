# 03 - Utilising WHOIS

## Overview

This section demonstrates how WHOIS data can support phishing investigations, malware analysis, and threat intelligence. It also covers installing and using the `whois` command-line utility and interpreting a WHOIS record.

## 1. WHOIS Use Cases

### Scenario 1 - Phishing Investigation

An email security gateway flags a suspicious email sent to multiple employees. The message impersonates the company's bank and asks recipients to follow a link to update account information.

The security analyst investigates the domain in the link with WHOIS. The record shows:

- **Registration Date:** The domain was registered only a few days earlier.
- **Registrant:** Registration details are hidden behind a privacy service.
- **Name Servers:** They are associated with a known bulletproof hosting provider often used for malicious activity.

Together, these observations raise suspicion of a possible phishing campaign. The analyst alerts the IT department so the domain can be blocked and employees can be warned.

Further investigation of the hosting provider and associated IP addresses may identify additional phishing domains or infrastructure used by the same threat actor.

**Analysis:** A recently registered domain, hidden registrant details, or a particular hosting provider are not proof of malicious activity individually. They are indicators to correlate with other evidence.

### Scenario 2 - Malware Analysis

A security researcher analyses malware that has infected several systems in a network. The malware communicates with a remote server to receive commands and exfiltrate stolen data.

The researcher performs a WHOIS lookup on the domain associated with the malware's Command-and-Control (C2) server. The record reveals:

- **Registrant:** The domain is registered to an individual using a free email service associated in the scenario with anonymity.
- **Location:** The registrant's address is in a country described by the scenario as having a high prevalence of cybercrime.
- **Registrar:** The domain was registered through a registrar described as having a history of lax abuse policies.

The researcher uses the WHOIS information to investigate the infrastructure and identify the hosting provider, which can then be notified about the malicious activity.

**Key term - C2 (Command and Control):** Infrastructure used by an operator to communicate with and issue commands to compromised systems. Malware may also use this channel to send stolen data out of the victim network.

**Analysis:** WHOIS details can provide investigative leads about C2 infrastructure. A registrant's location or use of a free email service is not, by itself, evidence that the registrant is malicious.

### Scenario 3 - Threat Intelligence Report

A cybersecurity firm tracks a sophisticated threat actor group known for targeting financial institutions. Analysts collect WHOIS data for multiple domains associated with the group's previous campaigns.

The analysis identifies patterns:

- **Registration Dates:** Domains are registered in clusters, often shortly before major attacks.
- **Registrants:** Different aliases and false identities are used.
- **Name Servers:** Multiple domains share name servers, suggesting potentially shared infrastructure.
- **Takedown History:** Many domains were taken down after attacks, indicating previous interventions by law enforcement or security teams.

These patterns help analysts build a profile of the group's **Tactics, Techniques, and Procedures (TTPs)**. The resulting threat intelligence report can include **Indicators of Compromise (IOCs)** derived from WHOIS data, which other organisations can use to detect or block related activity.

**Key terms:**
- **TTPs:** The tactics, techniques, and procedures used by a threat actor.
- **IOCs:** Observable indicators that may help identify malicious activity, such as domains or IP addresses associated with an incident.

## 2. Installing and Using WHOIS

Before using the `whois` command, verify that the utility is installed. On Debian-based Linux systems, install it with:

```bash
sudo apt update
sudo apt install whois -y
```

The basic syntax is:

```bash
whois <domain>
```

Example:

```bash
whois facebook.com
```

## 3. Example - facebook.com

The HTB example output includes these fields:

```text
Domain Name: FACEBOOK.COM
Registry Domain ID: 2320948_DOMAIN_COM-VRSN
Registrar WHOIS Server: whois.registrarsafe.com
Registrar URL: http://www.registrarsafe.com
Updated Date: 2024-04-24T19:06:12Z
Creation Date: 1997-03-29T05:00:00Z
Registry Expiry Date: 2033-03-30T04:00:00Z
Registrar: RegistrarSafe, LLC
Registrar IANA ID: 3237
Registrar Abuse Contact Email: abusecomplaints@registrarsafe.com
Registrar Abuse Contact Phone: +1-650-308-7004
Domain Status: clientDeleteProhibited
Domain Status: clientTransferProhibited
Domain Status: clientUpdateProhibited
Domain Status: serverDeleteProhibited
Domain Status: serverTransferProhibited
Domain Status: serverUpdateProhibited
Name Server: A.NS.FACEBOOK.COM
Name Server: B.NS.FACEBOOK.COM
Name Server: C.NS.FACEBOOK.COM
Name Server: D.NS.FACEBOOK.COM
DNSSEC: unsigned

Registry Registrant Organization: Meta Platforms, Inc.
Registrant Contact: Domain Admin
```

### Interpreting the Output

| WHOIS field | Example value | Meaning |
|---|---|---|
| Registrar | RegistrarSafe, LLC | Registrar through which the domain is registered |
| Registrar IANA ID | 3237 | Identifier assigned to the registrar |
| Creation Date | 1997-03-29 | Date the domain was created |
| Registry Expiry Date | 2033-03-30 | Registration expiry date shown in the example |
| Registrant Organization | Meta Platforms, Inc. | Organisation identified in the registrant data |
| Registrant Contact | Domain Admin | Contact label shown in the example |
| Name Servers | A-D.NS.FACEBOOK.COM | Name servers listed for the domain |
| Domain Status | Various client/server prohibited statuses | Restrictions intended to prevent unauthorised deletion, transfer, or updates |
| DNSSEC | unsigned | The record reports DNSSEC as unsigned |

The example associates the domain with Meta Platforms, Inc. and lists RegistrarSafe, LLC as the registrar.

The domain statuses shown indicate restrictions on deletion, transfer, and updates at the client and server levels. They are protective registration states, not vulnerabilities.

The name servers are all under the `facebook.com` namespace. The HTB material notes that this is consistent with the organisation managing its DNS infrastructure.

The WHOIS record may provide domain-related contact information, but it does not necessarily identify individual employees or reveal application vulnerabilities. WHOIS should be combined with other reconnaissance methods to build a more complete picture.

## 4. Practical Questions

The HTB exercise asks the learner to perform WHOIS lookups for:

1. `paypal.com` - Find the Registrar Internet Assigned Numbers Authority (IANA) ID number.
2. `tesla.com` - Find the administrative email contact.

Useful commands:

```bash
whois paypal.com
whois paypal.com | grep -i "IANA ID"

whois tesla.com
whois tesla.com | grep -i "Admin Email"
```

If a filtered command returns no output, inspect the complete WHOIS response and check the exact field labels returned by the registry or registrar. WHOIS formats and field availability can vary.

**Exercise answers are intentionally not recorded in these notes.** Add verified values after completing the HTB questions.

## 5. Pentester and Analyst Takeaways

- Use WHOIS to gather domain registration information and generate leads for further investigation.
- In phishing investigations, correlate registration age, registrant details, name servers, and hosting information.
- In malware analysis, WHOIS data can help investigate domains associated with C2 infrastructure.
- In threat intelligence, compare records across multiple domains to identify shared patterns and possible infrastructure relationships.
- Treat WHOIS observations as indicators, not standalone proof of malicious activity.
- Combine WHOIS with DNS, passive OSINT, infrastructure analysis, and other evidence.

## Operational Notice

The HTB page displayed a notice that the SG Exam VPN servers were under maintenance and instructed users to use the AU VPN servers instead.
