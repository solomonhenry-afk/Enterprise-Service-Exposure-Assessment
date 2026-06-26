# Enterprise Service Exposure Assessment

## Overview

Enterprise environments continuously expose services that enable authentication, management, directory operations, and application delivery. Every exposed service expands the organization's attack surface and becomes a potential entry point for adversaries if not properly secured, monitored, and maintained.

This project focuses on identifying, validating, and documenting enterprise service exposure within an Active Directory environment. Rather than simply identifying open ports, the assessment evaluates how exposed services support business operations, how attackers leverage them during reconnaissance, and how defenders can validate, prioritize, and monitor these services using industry-standard security practices.

The objective was to simulate the workflow of a security consultant, vulnerability management analyst, and penetration tester by combining network reconnaissance, vulnerability validation, threat intelligence research, packet analysis, and SIEM visibility into a single assessment.

---

# Project Objectives

- Identify exposed enterprise services through active reconnaissance.
- Validate service availability across critical Windows infrastructure.
- Assess potential attack surface created by exposed management and authentication services.
- Perform web service validation using Nikto.
- Conduct CVE research and threat intelligence mapping.
- Review LDAP, Kerberos, SMB, DNS, and WinRM exposure.
- Validate network traffic using Wireshark.
- Confirm authentication and service visibility inside Splunk Enterprise.
- Document findings using an OSCP/CISSP-style reporting methodology.

---

# Enterprise Technologies Assessed

- Active Directory Domain Services
- DNS
- LDAP
- Kerberos
- SMB
- WinRM
- RPC
- Microsoft HTTPAPI
- Windows Server 2019

---

# Assessment Methodology

The assessment followed a structured enterprise security workflow:

### Phase 1 — Service Discovery

Nmap was used to identify exposed services, operating system information, service versions, and authentication infrastructure.

Validated services included:

- DNS (53)
- Kerberos (88)
- LDAP (389)
- SMB (445)
- RPC (135)
- WinRM (5985)
- Global Catalog LDAP (3268)

---

### Phase 2 — Service Exposure Validation

Each exposed service was analyzed to determine:

- Business purpose
- Security implications
- Authentication requirements
- Enterprise risk
- Potential attacker abuse

Special focus was placed on:

- Kerberos authentication
- LDAP directory access
- SMB administrative shares
- WinRM remote administration

---

### Phase 3 — Vulnerability Assessment

Nikto was used to validate exposed HTTP-based services and identify common web server misconfigurations.

The assessment confirmed service exposure while demonstrating how enterprise vulnerability validation complements traditional network reconnaissance.

---

### Phase 4 — Threat Intelligence Mapping

Public CVE intelligence was reviewed to understand historical vulnerabilities associated with exposed enterprise services.

The exercise emphasized risk assessment rather than vulnerability exploitation, allowing findings to be mapped to realistic enterprise attack scenarios.

---

### Phase 5 — Packet-Level Validation

Wireshark was used to capture and validate network traffic generated during the assessment.

Captured protocols included:

- DNS
- LDAP
- Kerberos
- SMB2
- ICMP
- WinRM
- DCERPC

Packet analysis confirmed that enterprise authentication and management services generated expected protocol exchanges.

---

### Phase 6 — SIEM Visibility Validation

Splunk Enterprise was used to confirm that authentication and service-related telemetry was successfully collected.

Validated authentication events included:

- Successful Logons
- Failed Logons
- Explicit Credential Usage
- Privileged Logons
- Kerberos Ticket Requests
- Kerberos Service Tickets
- NTLM Authentication

This phase demonstrated that enterprise monitoring controls generated sufficient telemetry for detection engineering and incident response.

---

# Key Findings

- Enterprise authentication services were correctly exposed.
- Active Directory infrastructure responded as expected.
- WinRM remote management was available for administrative operations.
- LDAP services supported enterprise directory functionality.
- SMB administrative shares were accessible to authorized administrators.
- Packet captures successfully validated authentication workflows.
- Splunk confirmed end-to-end visibility across authentication events.
- Threat intelligence research provided contextual risk analysis for exposed services.

---

# Business Impact

Modern organizations rely on exposed infrastructure services to support authentication, administration, policy distribution, and enterprise management.

Understanding service exposure enables security teams to:

- Reduce attack surface
- Prioritize vulnerability remediation
- Strengthen authentication controls
- Improve detection engineering
- Validate enterprise monitoring capabilities
- Support compliance and security governance

Rather than viewing open ports as vulnerabilities alone, this assessment demonstrates how defenders evaluate operational necessity, associated risks, and monitoring effectiveness to build resilient enterprise environments.

---

# Skills Demonstrated

- Enterprise Service Enumeration
- Vulnerability Assessment
- Network Reconnaissance
- CVE Research
- Threat Intelligence Mapping
- LDAP Security Review
- Kerberos Analysis
- SMB Assessment
- WinRM Exposure Analysis
- Packet Analysis
- SIEM Validation
- Security Documentation
- Enterprise Risk Assessment

---

# Tools Used

- Nmap
- Nikto
- Wireshark
- Splunk Enterprise
- PowerShell
- Windows Server 2019
- Active Directory
- MITRE ATT&CK Framework

---

# Key Outcomes

- Successfully identified enterprise service exposure.
- Validated Active Directory authentication infrastructure.
- Confirmed enterprise service visibility through Wireshark.
- Verified security telemetry within Splunk Enterprise.
- Conducted structured threat intelligence mapping.
- Produced enterprise-grade documentation aligned with OSCP and CISSP reporting methodologies.

---

# Conclusion

Enterprise security extends beyond identifying open ports. Effective defenders must understand why services exist, how attackers abuse them, what telemetry they generate, and how monitoring platforms transform technical evidence into actionable security intelligence.

This assessment demonstrates a practical approach to enterprise service exposure analysis by integrating reconnaissance, vulnerability validation, protocol analysis, threat intelligence, and SIEM visibility into a unified security workflow representative of modern vulnerability management and Purple Team operations.

---

# Tech Stack

<p align="left">

<img src="https://img.shields.io/badge/Linux-Kali-557C94?style=for-the-badge&logo=kalilinux&logoColor=white"/>

<img src="https://img.shields.io/badge/Nmap-Reconnaissance-214478?style=for-the-badge"/>

<img src="https://img.shields.io/badge/Nikto-Web%20Assessment-009639?style=for-the-badge"/>

<img src="https://img.shields.io/badge/Wireshark-Network%20Analysis-1679A7?style=for-the-badge&logo=wireshark&logoColor=white"/>

<img src="https://img.shields.io/badge/Splunk-Detection%20Engineering-000000?style=for-the-badge&logo=splunk&logoColor=65A637"/>

<img src="https://img.shields.io/badge/Active%20Directory-Windows%20Identity-0A66C2?style=for-the-badge"/>

<img src="https://img.shields.io/badge/Windows%20Server-2019-0078D6?style=for-the-badge&logo=windows&logoColor=white"/>

<img src="https://img.shields.io/badge/MITRE-ATT%26CK-red?style=for-the-badge"/>

</p>

---

# GitHub Analytics

<p align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=solomonhenry-afk&show_icons=true&theme=tokyonight"/>

<img height="170" src="https://github-readme-streak-stats.herokuapp.com/?user=solomonhenry-afk&theme=tokyonight"/>

</p>

<p align="center">

<img src="https://github-readme-activity-graph.vercel.app/graph?username=solomonhenry-afk&theme=tokyo-night"/>

</p>

---

# Author

## BASSEY SOLOMON HENRY

**Cybersecurity Engineer | SOC Analyst | Detection Engineer | Purple Team | Active Directory Security | Enterprise Defense**

Passionate about building enterprise-scale security laboratories that simulate real-world attack paths, detection engineering workflows, Purple Team operations, and enterprise security validation aligned with modern SOC practices.

---

## Connect With Me

💼 **LinkedIn**  
https://www.linkedin.com/in/bassey-solomon-henry/

🌐 **GitHub**  
https://github.com/solomonhenry-afk/Bassey-Solomon-Henry

📧 **Email**  
solomon_henry111@outlook.com

---

> **"Security is not measured by preventing every attack. It is measured by understanding systems deeply enough to detect, investigate, and continuously improve against evolving threats."**

— **Solomon Henry**
