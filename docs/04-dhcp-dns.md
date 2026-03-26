# 04 - DHCP and DNS

---

## Purpose

The purpose of this phase is to provide centralized network configuration and name resolution across all network segments.

DHCP is responsible for dynamic IP address assignment, while DNS enables systems to locate domain services and communicate reliably.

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

Centralized DHCP ensures consistency and reduces manual configuration errors.

---

## Role of DNS

DNS is critical for Active Directory functionality.

It is used to:

- Locate Domain Controllers  
- Resolve hostnames to IP addresses  
- Enable authentication services  

Active Directory is tightly dependent on DNS, making it a core component of the environment.

---

## Design Overview

DHCP and DNS are both centralized on the Domain Controller.

This aligns with standard enterprise design where:

- Identity and network services are integrated  
- DNS is AD-integrated  
- DHCP is centrally managed  

---

## DHCP Architecture

DHCP is hosted on:

- DC1 (primary DHCP server)

Clients reside in a separate network from the Domain Controller.

To support this, DHCP relay is used.

---

## DHCP Relay

Because clients and the DHCP server are located in different subnets, broadcast-based DHCP requests cannot reach the server directly.

To solve this:

- The firewall acts as a DHCP relay  
- DHCP requests are forwarded from the client network to the Domain Controller  

This allows centralized DHCP while maintaining network segmentation.

---

## DHCP Scope Design

A DHCP scope is defined for the client network:

- Network: 192.168.10.0/24  
- IP range: 192.168.10.100 – 192.168.10.200  

The following options are provided:

- Default gateway → firewall interface (192.168.10.1)  
- DNS servers → Domain Controllers (192.168.1.10, 192.168.1.11)  
- Domain name → lab.local  

---

## DNS Design

DNS is hosted on the Domain Controllers and integrated with Active Directory.

All domain-joined systems use the Domain Controllers as their DNS servers.

This ensures:

- Proper domain functionality  
- Ability to locate services  
- Consistent name resolution  

---

## Design Considerations

---

### Centralized DHCP vs Firewall DHCP

DHCP could be hosted on the firewall.

However, this approach was not chosen because:

- It lacks integration with Active Directory  
- It separates identity from network services  

By hosting DHCP on the Domain Controller:

- DNS integration is maintained  
- Management is centralized  
- The design aligns with enterprise practices  

---

### DNS Dependency in Active Directory

Active Directory relies heavily on DNS.

Incorrect DNS configuration results in:

- Domain join failures  
- Authentication issues  
- Service discovery problems  

This makes DNS one of the most critical components in the environment.

---

### DHCP Relay Dependency on Firewall

DHCP relay depends on correct firewall configuration.

If relay traffic is blocked:

- Clients will not receive IP addresses  
- Network connectivity will fail  

This highlights the dependency between DHCP and firewall policies.

---

## Traffic Flow Considerations

The DHCP process involves the following flow:

1. Client sends broadcast request  
2. Firewall receives request  
3. Firewall forwards request to DHCP server  
4. DHCP server responds  
5. Firewall relays response back to client  

This process ensures that DHCP works across segmented networks.

---

## Validation

The DHCP and DNS configuration will be validated by:

---

### DHCP Validation

- Clients receive IP addresses within the defined range  
- Correct gateway and DNS settings are assigned  

---

### DNS Validation

- Clients resolve domain names correctly  
- Domain Controllers can be located via DNS  

---

### Domain Integration

- Clients can join the domain  
- Authentication works as expected  

---

## Observations

DHCP and DNS introduce strong dependencies between:

- Clients  
- Domain Controllers  
- Firewall  

This reinforces the importance of correct configuration across all components.

---

## Transition to Segmentation Enforcement

With DHCP and DNS in place:

- Clients can communicate  
- Systems can locate services  

The next phase focuses on enforcing segmentation more strictly and refining communication between network zones.

---

## Summary

This phase establishes:

- Centralized IP address management  
- Reliable name resolution  
- Integration with Active Directory  
- Support for segmented network design  

DHCP and DNS now provide the foundation for communication within the environment.