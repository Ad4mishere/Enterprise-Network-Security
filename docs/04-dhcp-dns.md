# 04 - DHCP and DNS

---

## Purpose

The purpose of this phase is to provide centralized network configuration and reliable name resolution across all network segments.

DHCP is responsible for dynamic IP address assignment, while DNS enables systems to locate services and communicate consistently.

Together, these services form the foundation for network functionality and Active Directory integration.

---

## Role of DHCP

DHCP is used to automatically assign IP configuration to client systems.

This includes:

- IP address  
- Subnet mask  
- Default gateway  
- DNS servers  
- Domain name  

Centralized DHCP ensures consistency, scalability, and reduces manual configuration errors.

---

## Role of DNS

DNS is a critical dependency in Active Directory environments.

It is used to:

- Locate Domain Controllers  
- Resolve hostnames to IP addresses  
- Enable authentication and service discovery  

Active Directory relies heavily on DNS, making it one of the most important components in the environment.

---

## Design Overview

DHCP and DNS are centralized on the Domain Controller for domain-joined systems.

This aligns with common enterprise design where:

- Identity and network services are integrated  
- DNS is AD-integrated  
- DHCP is centrally managed  

The Guest network is intentionally excluded from this design and operates independently.

---

## DHCP Architecture

DHCP is hosted on:

- DC1 (primary DHCP server)

Clients reside in a separate subnet from the Domain Controllers.

To support centralized DHCP across segmented networks, DHCP relay is used.

---

## DHCP Relay

Because DHCP relies on broadcast traffic, requests cannot traverse network boundaries by default.

To solve this:

- The firewall acts as a DHCP relay  
- DHCP requests from the client network are forwarded to the Domain Controller  

This allows centralized DHCP management while maintaining segmentation.

---

## DHCP Scope Design

A DHCP scope was defined for the client network:

- Network: 192.168.10.0/24  
- Lease range: 192.168.10.100 - 192.168.10.200  

Configured options:

- Default gateway → 192.168.10.1 (firewall)  
- DNS servers → 192.168.1.10, 192.168.1.11 (Domain Controllers)  
- Domain name → lab.local  

---

## DNS Design

DNS is hosted on the Domain Controllers and integrated with Active Directory.

All domain-joined systems use the Domain Controllers as their DNS servers.

This ensures:

- Reliable domain functionality  
- Proper service discovery  
- Consistent internal name resolution  

---

## DNS Forwarding

To resolve external domains, DNS forwarders were configured on the Domain Controller.

Forwarders:

- 8.8.8.8  
- 1.1.1.1  

This enables the following flow:

Client → Domain Controller → External DNS

Without forwarders, external name resolution would fail despite correct internal DNS configuration.

---

## Guest DNS Design (Independent Resolution)

The Guest network uses a separate DNS model.

Instead of relying on Domain Controllers:

- DNS is handled by the firewall (Unbound)  
- Queries are forwarded to external DNS servers  

Flow:

Guest → Firewall → External DNS

This ensures that the Guest network remains fully independent from internal infrastructure.

---

## Design Considerations

---

### Centralized DHCP vs Firewall DHCP

DHCP could be hosted on the firewall.

This approach was not chosen for domain clients because:

- It lacks integration with Active Directory  
- It separates identity from network services  

By hosting DHCP on the Domain Controller:

- DNS integration is maintained  
- Management is centralized  
- The design aligns with enterprise practices  

---

### DNS Dependency in Active Directory

Incorrect DNS configuration can result in:

- Domain join failures  
- Authentication issues  
- Service discovery failures  

DNS must always point to Domain Controllers for domain-joined systems.

---

### DHCP Relay Dependency on Firewall

DHCP relay depends on correct firewall configuration.

If relay traffic is blocked:

- Clients will not receive IP addresses  
- Network connectivity will fail  

This highlights the dependency between DHCP and firewall policies.

---

## Traffic Flow Considerations

### DHCP Flow

1. Client sends broadcast request  
2. Firewall receives request  
3. Firewall forwards request to DHCP server  
4. DHCP server responds  
5. Firewall relays response back to client  

---

### DNS Flow (Domain Network)

Client → Domain Controller → External DNS

---

### DNS Flow (Guest Network)

Guest → Firewall → External DNS

---

## Validation

### DHCP Validation

- Clients receive IP addresses within the defined range  
- Correct gateway and DNS settings are assigned  

---

### DNS Validation

- Internal names resolve correctly  
- External domains resolve via forwarders  

---

### Domain Integration

- Clients successfully join the domain  
- Authentication and service discovery function correctly  

---

## Implementation Notes

### Client Network (Active Directory Integrated)

Initial connectivity was verified using static IP configuration to confirm that communication with the Domain Controller was functioning correctly.

To simplify troubleshooting, a temporary allow-all firewall rule was applied during early setup.

DHCP functionality was first validated using the firewall’s DHCP service to confirm:

- IP assignment  
- Routing  
- Basic connectivity  

After validation, DHCP was migrated to the Domain Controller.

A DHCP scope was configured:

- Network: 192.168.10.0/24  
- Lease range: 192.168.10.100 - 192.168.10.200  
- Gateway: 192.168.10.1  
- DNS: 192.168.1.10  

DHCP relay was configured on the firewall to forward requests to the Domain Controller.

---

### Guest Network (Isolated Network)

The Guest network was implemented as an isolated and untrusted segment.

Configuration:

- Subnet: 192.168.33.0/24  
- Gateway: 192.168.33.1  

DHCP is provided by the firewall:

- Lease range: 192.168.33.50 - 192.168.33.100  
- Gateway: 192.168.33.1  
- DNS: Firewall (Unbound)  

A Kali Linux system was deployed to simulate an untrusted host.

Initial testing was performed using permissive firewall rules to validate:

- DHCP functionality  
- Internet access  
- Routing  

This serves as a baseline before applying restrictive firewall policies.

---

## Key Observations

- DHCP relies on correct routing and relay configuration  
- DNS configuration directly impacts system behavior and stability  
- Centralized DHCP simplifies management but introduces dependency on relay  
- Guest networks must remain independent from internal infrastructure  

---

## Summary

This phase establishes:

- Centralized IP address management  
- Reliable name resolution  
- Integration with Active Directory  
- Support for segmented network design  

DHCP and DNS now provide the foundation for communication across the environment.