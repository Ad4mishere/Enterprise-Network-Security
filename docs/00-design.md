# 00 - Design

---

## Objective

The objective of this project is to design and implement a segmented enterprise-style network environment with centralized identity, strict traffic control, and verifiable security enforcement.

The environment is built to reflect how real-world infrastructure is structured, where network design, identity, and security controls are tightly integrated and deliberately enforced.

---

## Scope

This project focuses on infrastructure and network-level security within a controlled lab environment.

The primary scope includes:

- Network segmentation and traffic control  
- Firewall-based enforcement of communication flows  
- Centralized identity using Active Directory  
- DNS and DHCP integration within the domain  
- Secure exposure of services through a DMZ  
- Endpoint hardening using Group Policy  
- Validation of security controls through testing and observation  

---

## Out of Scope

The following areas are intentionally not the primary focus:

- Application-layer vulnerability research  
- Exploit development  
- Deep offensive security or red team operations  
- Full-scale SIEM or enterprise logging platforms  

These areas may be explored in a limited capacity for validation purposes but are not core objectives of the project.

---

## Architecture Overview

The environment is built around a central firewall (OPNsense), which acts as the core routing and security enforcement point.

All network communication between systems passes through the firewall, ensuring visibility and control over traffic flows.

The network is divided into distinct zones based on trust level:

- Clients – user devices with controlled access  
- Servers – critical infrastructure (Domain Controllers)  
- DMZ – public-facing services  
- Guest – untrusted network  

---

## Network Design

| Zone     | Subnet              | Trust Level | Purpose |
|----------|--------------------|------------|--------|
| Servers  | 192.168.1.0/24     | High       | Identity and core services |
| Clients  | 192.168.10.0/24    | Medium     | User endpoints |
| DMZ      | 192.168.20.0/24    | Low        | Public-facing services |
| Guest    | 192.168.50.0/24    | Untrusted  | Isolated network |

---

## Design Principles

The design is based on established enterprise security principles:

### Segmentation

Each network is isolated to reduce attack surface and prevent lateral movement between systems.

---

### Default Deny

All traffic is blocked by default. Only explicitly defined communication is allowed.

---

### Least Privilege

Systems are only permitted to communicate over the minimum required ports and protocols.

---

### Centralized Control

All routing and traffic enforcement is handled by the firewall, providing a single control point for visibility and policy enforcement.

---

### Separation of Concerns

- Firewall → routing and security enforcement  
- Domain Controllers → identity, DNS, DHCP  

---

## Core Design Decisions

---

### Firewall as the Central Control Point

**Decision:**  
All traffic between networks is routed through the firewall.

**Reasoning:**  
Centralized routing provides full visibility and control over traffic flows and simplifies enforcement of security policies.

**Alternative:**  
Distributed routing between systems.

**Conclusion:**  
Centralized firewall-based routing provides stronger control and better alignment with enterprise security practices.

---

### Network Segmentation by Trust Level

**Decision:**  
Separate networks are used for Clients, Servers, DMZ, and Guest.

**Reasoning:**  
Segmentation reduces the risk of lateral movement and limits the impact of a compromised system.

**Risk if not implemented:**  
A single compromised host could access all systems in a flat network.

**Conclusion:**  
Segmentation is required for both security and clarity of network boundaries.

---

### Active Directory for Identity, DNS, and DHCP

**Decision:**  
Active Directory is used as the central identity system, including DNS and DHCP.

**Reasoning:**  
- Tight integration between identity and network services  
- Centralized management  
- Standard enterprise approach  

**Trade-off:**  
Dependency on Domain Controllers.

**Conclusion:**  
Accepted due to operational and security benefits.

---

### Use of DHCP Relay

**Decision:**  
DHCP is hosted on the Domain Controller and relayed via the firewall.

**Reasoning:**  
Clients and servers reside in different networks, requiring relay to centralize DHCP services.

**Conclusion:**  
Improves manageability and aligns with enterprise network design.

---

### DMZ for Public-Facing Services

**Decision:**  
Public services are placed in a dedicated DMZ network.

**Reasoning:**  
Isolates externally exposed systems from internal infrastructure.

**Risk if not implemented:**  
A compromised web server could lead directly to internal network access.

**Conclusion:**  
DMZ is required to safely expose services.

---

### Simulation of VLANs Using Virtual Networks

**Constraint:**  
VMware Workstation does not support VLAN tagging.

**Decision:**  
Separate virtual networks (VMnet) are used to simulate VLAN segmentation.

**Conclusion:**  
Provides equivalent segmentation within lab constraints.

---

## Traffic Flow Philosophy

The design is based on explicitly defining required communication rather than allowing broad access.

Key principle:

> Only traffic that is required for functionality is permitted.

---

### Example Traffic Flows

Clients → Domain Controllers:

- DNS  
- Kerberos  
- LDAP  
- SMB  

Guest → Internal Networks:

- Blocked  

DMZ → Internal Networks:

- Blocked  

Internet → DMZ:

- Limited to HTTP/HTTPS  

---

## Security Model

The environment assumes that:

- The network is untrusted by default  
- Internal systems must not implicitly trust each other  
- Exposure must be controlled and minimized  
- Security must be enforced at multiple layers  

---

## Validation Strategy

Each component of the environment is validated through:

- Functional testing (does it work?)  
- Security testing (is it restricted correctly?)  
- Observation (logs, alerts, traffic behavior)  

Validation ensures that security controls are not only configured, but actually enforced.

---

## Expected Outcomes

The completed environment should:

- Enforce strict segmentation between networks  
- Provide controlled and minimal communication between systems  
- Support centralized identity and network services  
- Prevent unauthorized access between trust zones  
- Detect and log suspicious activity  
- Demonstrate verifiable security enforcement  

---

## Summary

This design reflects a simplified but realistic enterprise network where:

- Security is built into the architecture  
- Traffic is controlled and observable  
- Identity and networking are integrated  
- All decisions are intentional and justified  