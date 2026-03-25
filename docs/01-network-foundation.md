# 01 - Network Foundation

---

## Purpose

The purpose of this phase is to establish a structured and segmented network foundation that enables controlled communication between systems.

This phase defines how networks are separated, how routing is performed, and how traffic flows between different trust zones.

A correct network foundation is critical, as all higher-level services such as identity, firewall enforcement, and security controls depend on it.

---

## Architecture Context

The network is built around a centralized firewall that connects multiple isolated networks.

Each network represents a separate security zone with a defined trust level.

All communication between these networks must pass through the firewall, ensuring visibility and control.

---

## Network Segmentation

The environment is divided into multiple subnets:

| Zone     | Subnet              | Purpose |
|----------|--------------------|--------|
| Servers  | 192.168.1.0/24     | Domain Controllers and core services |
| Clients  | 192.168.10.0/24    | User endpoints |
| DMZ      | 192.168.20.0/24    | Public-facing services |
| Guest    | 192.168.50.0/24    | Untrusted network |

Each network is isolated and mapped to a dedicated interface on the firewall.

---

## Implementation Overview

Separate virtual networks were created to simulate VLAN-based segmentation.

Each network is assigned to a dedicated interface on the firewall:

- WAN → Internet connectivity  
- Servers → 192.168.1.0/24  
- Clients → 192.168.10.0/24  
- DMZ → 192.168.20.0/24  
- Guest → 192.168.50.0/24  

The firewall acts as the default gateway for each subnet.

---

## Design Considerations

---

### Segmentation vs Flat Network

A flat network was intentionally avoided.

In a flat network:
- All systems share the same broadcast domain  
- No meaningful traffic control is possible  
- Lateral movement becomes trivial  

Segmentation introduces:
- Clear trust boundaries  
- Reduced attack surface  
- Controlled communication paths  

---

### Centralized Routing

All routing is performed by the firewall.

This provides:
- Full control over inter-network communication  
- Ability to enforce policies per interface  
- Visibility into traffic flows  

Alternative approaches, such as direct routing between systems, were not used due to lack of control and reduced security.

---

### Gateway Design

Each subnet uses the firewall interface as its default gateway:

| Network | Gateway |
|--------|--------|
| Servers | 192.168.1.1 |
| Clients | 192.168.10.1 |
| DMZ     | 192.168.20.1 |
| Guest   | 192.168.50.1 |

This ensures all traffic between networks is routed through the firewall.

---

### VMnet-Based Segmentation

Due to virtualization constraints, VLAN tagging is not used.

Instead:
- Separate virtual networks simulate VLANs  
- Each VMnet represents a security zone  

This approach preserves segmentation while remaining compatible with the lab environment.

---

## Traffic Flow Fundamentals

At this stage, routing is functional but not yet restricted.

The following traffic flows are possible:

- Clients ↔ Servers (via firewall)  
- Clients ↔ Internet  
- DMZ ↔ Internal networks  
- Guest ↔ Internal networks  

No security restrictions are enforced yet.

This is intentional and serves as a baseline before firewall policies are applied.

---

## Validation

The network foundation was validated through the following checks:

---

### Interface Verification

- Each firewall interface is assigned the correct subnet  
- Each network is reachable from the firewall  

---

### Connectivity Testing

- Systems within the same network can communicate  
- Systems can reach their default gateway  
- Inter-network routing is functional  

---

### Routing Verification

Traffic between networks successfully passes through the firewall, confirming correct routing configuration.

---

## Observations

At this stage:

- All networks are reachable  
- No restrictions exist between zones  
- The environment behaves as an unsegmented network logically, despite physical separation  

This highlights the importance of firewall enforcement, which will be implemented in the next phase.

---

## Transition to Firewall Enforcement

With the network foundation in place:

- All systems are connected  
- Routing is functional  
- Traffic flows are observable  

The next phase introduces firewall rules to enforce:

- Segmentation  
- Least privilege  
- Controlled communication between zones  

This will transform the environment from a connected network into a controlled and secured one.

---

## Summary

This phase establishes:

- Structured network segmentation  
- Centralized routing through the firewall  
- Defined trust zones  
- Functional connectivity across all networks  

The environment is now ready for security enforcement through firewall policies.