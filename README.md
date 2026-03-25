# Enterprise Network Security Lab  
OPNsense | Active Directory | Segmentation | Firewall Enforcement

---

## Overview

This project simulates a segmented enterprise network environment with a focus on network security, traffic control, and identity integration.

The objective is not only to configure infrastructure, but to demonstrate a clear understanding of how network traffic flows, how it is controlled, and how security is enforced and validated in a realistic environment.

The lab reflects a practical, production-like setup where security is built into the architecture rather than added as an afterthought.

---

## Objectives

The project aims to demonstrate the ability to:

- Design a segmented network with clearly defined trust boundaries  
- Implement centralized identity using Active Directory  
- Configure DNS and DHCP according to enterprise practices  
- Control and restrict traffic using firewall rules  
- Securely expose services through a dedicated DMZ  
- Apply endpoint hardening using Group Policy  
- Detect and observe network activity using IDS/IPS  
- Validate security controls through structured testing  
- Document decisions, trade-offs, and results in a clear and reproducible way  

---

## Architecture Overview
```text
            
            Internet
                |
        [OPNsense Firewall]
                |


    |      |     |    |     |
Clients Servers DMZ Guest (Mgmt)
```

---

## Network Design

| Zone     | Subnet              | Purpose |
|----------|--------------------|--------|
| Servers  | 192.168.1.0/24     | Domain Controllers and core services |
| Clients  | 192.168.10.0/24    | User endpoints |
| DMZ      | 192.168.20.0/24    | Public-facing services |
| Guest    | 192.168.50.0/24    | Untrusted network |

---

## Design Principles

The environment is built around the following principles:

- Segmentation  
  Networks are separated based on trust level to reduce attack surface and prevent lateral movement.

- Default Deny  
  All traffic is blocked unless explicitly allowed.

- Least Privilege  
  Only required communication between systems is permitted.

- Centralized Control  
  All routing and traffic enforcement is handled by the firewall.

- Separation of Concerns  
  The firewall handles traffic control, while Active Directory provides identity, DNS, and DHCP.

---

## Infrastructure Components

### Firewall

OPNsense is used as the central routing and security control point.

Responsibilities:

- Inter-network routing  
- Firewall rule enforcement  
- NAT and internet access  
- Traffic visibility  

---

### Active Directory

Domain: `lab.local`

| Server | IP | Role |
|--------|----|-----|
| DC1 | 192.168.1.10 | AD DS, DNS, DHCP |
| DC2 | 192.168.1.11 | AD DS, DNS |

Responsibilities:

- Authentication and authorization  
- DNS resolution  
- Centralized DHCP  

---

### Clients

- Domain-joined Windows client  
- Receives IP configuration via DHCP  
- Uses Domain Controllers for DNS  

---

### DMZ

- Linux server placed in isolated network  
- Hosts a web service (Nginx)  
- Exposed externally via port forwarding  

Security model:

- Internet → DMZ: allowed (HTTP/HTTPS only)  
- DMZ → Internal: blocked  

---

### Guest Network

- Represents an untrusted network  
- Internet access allowed  
- No access to internal systems  

---

## Core Implementation

### Networking

- Segmented networks implemented using separate subnets  
- Routing centralized through the firewall  
- No implicit trust between zones  

---

### DHCP and DNS

- DHCP hosted on Domain Controller  
- DHCP relay configured on firewall  
- DNS fully integrated with Active Directory  

Key rule:

All domain-joined systems use Domain Controllers for DNS.

---

### Firewall Enforcement

- Default deny policy on all interfaces  
- Explicit allow rules for required services only  

Examples:

- Clients → Domain Controllers (DNS, Kerberos, LDAP, SMB)  
- Guest → Internal networks: blocked  
- DMZ → Internal networks: blocked  
- Internet → DMZ: limited to HTTP/HTTPS  

---

### Active Directory Hardening

Group Policy is used to enforce security controls:

- Password and account lockout policies  
- SMBv1 disabled  
- NTLM restricted  
- Windows Firewall enabled  
- Microsoft Defender configured  
- Audit logging enabled  

---

### IDS / IPS

Suricata is used for network-based detection.

- Deployed at the network edge  
- Monitors traffic for suspicious activity  
- Generates alerts for analysis  

---

## Validation Strategy

The environment is validated through structured testing to confirm both functionality and security enforcement.

Examples:

- DHCP assignment from Domain Controller  
- Successful domain join  
- DNS resolution through Active Directory  
- Internet access via firewall  
- Blocked access from Guest to internal networks  
- Enforcement of firewall rules  
- IDS alert generation  

Each validation includes expected behavior and supporting evidence such as logs or screenshots.

---

## Documentation

Detailed implementation and analysis are documented in the `/docs` directory.

Each section follows a consistent structure:

- Purpose  
- Implementation  
- Design considerations  
- Validation  

---

## Design Decisions

Key design decisions are documented throughout the project, including:

- Use of centralized firewall for routing and control  
- Segmentation strategy and trust boundaries  
- Placement of public services in a DMZ  
- Use of Active Directory for DNS and DHCP  
- Trade-offs between usability and security  

---

## Key Takeaways

This project demonstrates:

- Understanding of network segmentation and traffic flow  
- Ability to design and enforce firewall policies  
- Integration of identity with network infrastructure  
- Practical application of security principles  
- Ability to validate and prove security controls  
- Clear and structured technical documentation  

---

## Disclaimer

This project is intended for educational and portfolio purposes only.  
All activities are performed in a controlled lab environment.