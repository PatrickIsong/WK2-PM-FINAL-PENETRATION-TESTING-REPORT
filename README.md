  # WK2-PM-FINAL-PENETRATION-TESTING-REPORT
FOOTPRINTING AND NETWORK SCANNING PHASES

Pentester Name : Patrick Isong

Date: 17 August 2026

Modules completed

W2-PM1 (Multiple Kali Tools)

W2-PM5 (Zenmap Scanning)

Client/Target
1. Networkwalks (secured written permission already)

2. My own local LAN Network

Permission secured from client?

Yes

1. Liability Disclaimer

I have performed these activities only on the systems & devices where I had secured written permission or the devices/systems that I own myself. All these materials are for education and research purpose only. Do not use anything from here to break the law. The instructor, the authors and Networkwalks are not responsible for what you do with this knowledge. Every action you take is your own responsibility. Misuse can lead to criminal charges, heavy fines, loss of your job and a permanent record. In most countries unauthorised access is a crime even when nothing is damaged.

2. Introduction

This report documents the reconnaissance (footprinting) and network scanning activities conducted as part of Week 2 of the Cybersecurity & Ethical Hacking internship program at Networkwalks.The assessment covers two primary activities:

Footprinting of the authorized target domain networkwalks.com using multiple Kali Linux tools.
Network discovery of the author’s local LAN using Zenmap (Nmap GUI).

The objective was to demonstrate the progression from passive/public information gathering to active host discovery, while documenting findings, potential risks, and recommended mitigations.All commands were executed in a controlled lab environment. Each step includes the tool used, observed results, and an assessment of the information’s value from an attacker’s perspective.

3. Tools Used

Tools and Purpose

Kali Linux & Windows

Operating systems used for reconnaissance activities

WHOIS

Find domain registration details (owner, dates, name servers).

whatweb

Fingerprint web technologies (server, CMS, plugins, IP).

nslookup

Resolve the domain name to its IP address using DNS.

curl -I

Read the HTTP response headers of the website.

wafw00f

Detect whether a Web Application Firewall protects the site.

dnsrecon

Enumerate all DNS records (NS, MX, SPF, TXT, SRV).

Zenmap (Nmap GUI)

Scan the local subnet to find live hosts, IPs and MAC addresses.

Windows CMD

Local IP and MAC address identification

4. Activities Performed
4.1 Footprinting & Reconnaissance (networkwalks.com)

Reconnaissance was performed against the authorized domain using six Kali Linux tools. The following information was collected:

WHOIS : Retrieved domain registration details and identified the authoritative name servers.

WhatWeb : Identified the technology stack, including WordPress 7.0.4 and WP Download Manager 3.3.58, along with additional server and plugin information.

nslookup: Resolved the domain to the IP address 192.232.216.135.

curl -I : Retrieved HTTP response headers and revealed the WordPress REST API endpoint /wp-json/.

wafw00f : Detected the presence of a Web Application Firewall: ModSecurity (SpiderLabs).

dnsrecon : Enumerated DNS records, including name servers, mail servers (MX), SPF/TXT records, service records (SRV), and DNS software information

4.2 Network Scanning with Zenmap (Local LAN)

Network discovery was performed on my local network using Zenmap.

The local IP address and subnet were identified using the Windows ipconfig command.
A Ping Scan was executed against the local subnet to discover live hosts.
Four live hosts were identified 
10.0.0.1
10.0.0.4
10.0.0.19
10.0.0.5

Corresponding MAC addresses were collected.
A network topology map was generated in Zenmap and exported to PDF.

5. Risk Analysis / Impact

   The findings below are based solely on information-gathering and host-discovery activities. No exploitation or vulnerability validation was performed.

 1. Web technology and version information exposed
      
Evidence: WhatWeb identified WordPress and WP Download Manager
Potential Impact: Facilitates targeted research and potential identification of known issues
Risk Level: Medium

2. Public IP address of the web server identified
   
Evidence: nslookup resolved the domain to 192.232.216.135
Potential Impact: Provides network location information for further mapping
Risk Level: Low

3. Technical information disclosed via HTTP headers
   
Evidence: curl revealed HTTP headers and the /wp-json/ endpoint
Potential Impact: Assists technology fingerprinting and further enumeration
Risk Level: Low

4. WAF technology identified
   
Evidence: wafw00f detected ModSecurity (SpiderLabs)
Potential Impact: Reveals aspects of the security architecture
Risk Level: Low

5. DNS infrastructure details exposed
   
Evidence: dnsrecon returned NS, MX, SPF/TXT, and SRV records
Potential Impact: Helps build a broader view of the organization’s infrastructure
Risk Level: Medium

6. Multiple live hosts visible on local network
   
Evidence: Zenmap discovered four active hosts
Potential Impact: Unknown or unauthorized devices may exist on the network
Risk Level: Medium

Risk Level Key: Critical | Medium | Low

These observations represent information disclosure and visibility issues rather than confirmed vulnerabilities. Additional authorized testing would be required to determine whether any of the identified information can be leveraged for exploitation.

6. Recommendations
   
Based on the findings, the following recommendations are provided:

Minimize Public Technology Disclosure

Regularly review the amount of technology and version information exposed by the website and associated services.

Maintain Software Updates

Ensure CMS platforms, plugins, and related components are kept up to date and monitored against current security advisories.

Review HTTP Response Headers

Configure the web server to reduce unnecessary technical information in HTTP headers where feasible.

Audit DNS Records Periodically

Review public DNS records to ensure only necessary services and information are exposed.

Maintain and Tune the WAF

Keep ModSecurity (or equivalent) enabled, properly configured, and regularly updated.

Conduct Regular Internal Network Discovery

Perform authorized internal scans to maintain an accurate inventory of active devices.

Investigate Unknown Devices

Any unexpected host discovered during network scanning should be investigated and verified.

Maintain Accurate Network Documentation

Keep network topology diagrams and device inventories current.

Always Obtain Proper Authorization

Reconnaissance and scanning activities must only be performed against systems and networks for which explicit permission has been granted.

7. Conclusion
   
During Week 2 of the Cybersecurity & Ethical Hacking internship, footprinting and network scanning activities were successfully completed.

The footprinting phase demonstrated how publicly available information about a domain can be systematically collected using standard Kali Linux tools. The network scanning phase showed how live hosts, IP addresses, and MAC addresses can be discovered on a local network, along with the generation of a network topology map. These exercises reinforced that thorough information gathering is a critical foundation of any security assessment. Clear documentation of methodology, findings, risk, and recommendations is essential for producing useful security reports.

All activities were conducted strictly within the authorized scope of the educational program.

8. Evidence

WHOIS output

<img width="379" height="185" alt="Screenshot 2026-11-13 234928" src="https://github.com/user-attachments/assets/00ac2a68-3970-40ca-b1b4-56e767b043f6" />
<img width="475" height="254" alt="Screenshot 2026-11-13 235252" src="https://github.com/user-attachments/assets/89d8dcaf-426f-43b6-aeae-f8d1e225b465" />
<img width="449" height="349" alt="Screenshot 2026-11-13 235309" src="https://github.com/user-attachments/assets/e3501160-5cb8-4d7d-8249-b3309e2bba9c" />


WhatWeb results

<img width="638" height="117" alt="Screenshot 2026-11-14 000015" src="https://github.com/user-attachments/assets/c0fae1e1-3e53-4c17-b645-9040dc8387d2" />

nslookup resolution

<img width="137" height="77" alt="Screenshot 2026-11-14 000522" src="https://github.com/user-attachments/assets/7151ded0-d17f-42cd-adcb-a9098a659c5f" />

curl HTTP headers

<img width="635" height="123" alt="Screenshot 2026-11-14 001147" src="https://github.com/user-attachments/assets/71db9be9-e2c4-4837-b7ba-11e760fa9d0b" />

wafw00f detection

<img width="332" height="170" alt="Screenshot 2026-11-14 001511" src="https://github.com/user-attachments/assets/7104005e-03ef-4160-9ca8-b8c9bac03498" />

dnsrecon enumeration

<img width="467" height="285" alt="Screenshot 2026-11-14 001934" src="https://github.com/user-attachments/assets/e22776dc-9033-4ca9-b7fb-a4831e6dfa3b" />

Zenmap scan results

<img width="446" height="229" alt="Screenshot 2026-11-30 045741" src="https://github.com/user-attachments/assets/f111e026-87ea-45f3-b159-cb78447a9fef" />

-End-


👤 Author

Patrick Isong

Cybersecurity Professional

LinkedIn: www.linkedin.com/in/patrick-isong-12645b426
