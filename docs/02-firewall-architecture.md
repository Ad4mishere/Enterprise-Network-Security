# 02 - Firewall Architecture

---

## Purpose

The purpose of this phase is to implement strict traffic control between network segments using a centralized firewall.

This phase transforms the environment from a fully connected network into a controlled and restricted system where all communication is explicitly defined and enforced.

The firewall is used to define trust boundaries, enforce least privilege, and prevent unauthorized access between network zones.

---

## Firewall Role

The firewall acts as the central enforcement point for all network communication.

All traffic between networks must pass through the firewall, where it is evaluated against defined rules.

This enables:

- Full visibility of traffic flows  
- Centralized control of communication  
- Enforcement of security policies  
- Prevention of unauthorized lateral movement  

---

## Security Model

The firewall is configured using a **default deny** approach:

- All traffic is blocked by default  
- Only explicitly defined traffic is allowed  

This ensures that no unintended communication is possible between systems.

---

## Network Zones

Traffic control is based on the following zones:

- Clients – user devices with limited access  
- Servers – critical infrastructure (Domain Controllers)  
- DMZ – public-facing systems  
- Guest – untrusted network  

Each zone represents a different trust level and is treated accordingly.

---

## Policy Design Approach

Instead of allowing broad access, policies are designed based on required functionality.

Key principle:

> Only traffic that is necessary for system functionality is permitted.

All rules are created based on:

- Required services  
- Direction of communication  
- Trust level of source and destination  

---

## Core Firewall Rules

---

### Clients → Servers (Domain Controllers)

Clients require access to Domain Controllers for identity and network services.

Allowed traffic includes:

- DNS (53)  
- Kerberos (88)  
- LDAP (389)  
- SMB (445)  

No additional ports are allowed.

**Purpose:**

To enable authentication and domain functionality while minimizing exposure.

---

### Clients → Internet

Clients are allowed outbound internet access.

Traffic is routed through the firewall and subject to NAT.

---

### Guest → Internal Networks

All access from the Guest network to internal networks is blocked.

**Purpose:**

The Guest network is treated as untrusted and must not have access to internal systems.

---

### DMZ → Internal Networks

All traffic from the DMZ to internal networks is blocked.

**Purpose:**

To prevent a compromised public-facing system from accessing internal infrastructure.

---

### Internet → DMZ

Inbound traffic from the internet is restricted to:

- HTTP (80)  
- HTTPS (443)  

Traffic is forwarded to the DMZ server.

**Purpose:**

To allow public access to services while limiting exposure.

---

## Rule Structure

Firewall rules are applied per interface and evaluated in order.

Each interface defines what traffic is allowed to enter that network.

This ensures:

- Clear separation of policies  
- Predictable behavior  
- Fine-grained control over traffic  

---

## Design Considerations

---

### Default Deny vs Allow All

A permissive configuration was avoided.

Allowing all traffic would:

- Remove segmentation benefits  
- Increase attack surface  
- Enable unrestricted lateral movement  

Default deny ensures that:

- All traffic is intentional  
- All access is reviewed and controlled  

---

### Least Privilege Enforcement

Only required ports are allowed between systems.

This reduces:

- Exposure to unnecessary services  
- Risk of exploitation  
- Attack surface within the network  

---

### Zone-Based Thinking

Instead of thinking in individual hosts, the design focuses on zones.

This approach:

- Scales better  
- Simplifies policy management  
- Aligns with enterprise firewall practices  

---

## Traffic Flow Validation

Firewall rules were validated through controlled testing of allowed and blocked traffic.

---

### Allowed Traffic

- Client → Domain Controller (authentication and DNS)  
- Client → Internet  
- Internet → DMZ (web access)  

---

### Blocked Traffic

- Guest → Servers  
- Guest → Clients  
- DMZ → Internal networks  

---

## Observations

After applying firewall rules:

- Inter-network communication is restricted  
- Only required services are accessible  
- Unauthorized access attempts are blocked  
- Network behavior is predictable and controlled  

This demonstrates the effectiveness of the firewall as a security enforcement mechanism.

---

## Transition to Identity and Services

With firewall enforcement in place:

- Traffic flows are controlled  
- Trust boundaries are enforced  

The next phase focuses on integrating identity services (Active Directory), which depend on these controlled communication paths.

---

## Summary

This phase establishes:

- Centralized traffic control  
- Strict enforcement of communication rules  
- Segmentation between trust zones  
- Reduction of attack surface  

The environment has transitioned from a connected network into a controlled and security-focused system.