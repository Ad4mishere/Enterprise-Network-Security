# 05 - Network Segmentation

---

## Purpose

The purpose of this phase is to enforce strict separation between network segments based on trust levels.

Segmentation ensures that systems are isolated from each other and that communication between networks is explicitly controlled through firewall policies.

This reduces the attack surface and limits the impact of a potential compromise.

---

## Segmentation Model

The environment is divided into multiple network zones, each representing a different trust level:

| Zone     | Subnet              | Trust Level | Description |
|----------|--------------------|------------|-------------|
| Servers  | 192.168.1.0/24     | High       | Domain Controllers and core services |
| Clients  | 192.168.10.0/24    | Medium     | Domain-joined user devices |
| DMZ      | 192.168.20.0/24    | Low        | Public-facing services |
| Guest    | 192.168.33.0/24    | Untrusted  | Isolated external devices |

Each zone is connected to a dedicated firewall interface, ensuring that all inter-network communication passes through the firewall.

---

## Design Principles

---

### Default Deny

All traffic between network segments is blocked by default.

Only explicitly defined traffic is permitted.

This ensures that no unintended communication is possible.

---

### Least Privilege

Systems are only allowed to communicate using the minimum required ports and protocols.

This reduces exposure and limits potential attack paths.

---

### Trust-Based Segmentation

Each network is treated according to its trust level:

- Servers are highly trusted  
- Clients are semi-trusted  
- DMZ is exposed and less trusted  
- Guest is fully untrusted  

---

## Segmentation Enforcement

Segmentation is enforced using firewall rules applied per interface.

Each interface defines what traffic is allowed to enter that network.

---

## Core Segmentation Policies

---

### Guest Network Isolation

The Guest network is treated as completely untrusted.

The following rules are enforced:

- Guest → Servers: Blocked  
- Guest → Clients: Blocked  
- Guest → DMZ: Blocked (unless explicitly required)  

Guest devices are only allowed to access the internet.

**Purpose:**

To prevent untrusted systems from interacting with internal infrastructure.

---

### Client to Server Communication

Clients require access to Domain Controllers for authentication and network services.

Allowed traffic includes:

- DNS (53)  
- Kerberos (88)  
- LDAP (389)  
- SMB (445)  

All other communication is blocked.

**Purpose:**

To ensure functionality while minimizing exposure.

---

### Server Protection

Servers are protected from unnecessary inbound connections.

Only required services are exposed to specific networks.

**Purpose:**

To protect critical infrastructure such as Domain Controllers.

---

### Inter-Client Restrictions (Optional)

Communication between client systems can be restricted to reduce lateral movement.

This is optional depending on use case.

---

## Implementation Notes

---

### Initial State

To simplify troubleshooting, all firewall rules were initially configured to allow unrestricted communication between networks.

This ensured that:

- DHCP was functioning  
- DNS resolution worked  
- Active Directory integration was successful  
- internet connectivity was stable  

---

### Transition to Segmentation

Once baseline functionality was confirmed, firewall rules were progressively restricted.

Segmentation was implemented by:

- blocking traffic between networks  
- allowing only required services  
- validating each rule change  

---

### Guest Network Implementation

A dedicated Guest network (192.168.33.0/24) was created and assigned to a separate firewall interface.

A Kali Linux system was deployed in this network to simulate an untrusted host.

DHCP and DNS for the Guest network are handled by the firewall, ensuring no dependency on internal services.

Firewall rules were applied to:

- block all access to internal networks  
- allow outbound internet access  

---

### Client Network Implementation

Clients are placed in a separate network (192.168.10.0/24) and rely on Domain Controllers for:

- authentication  
- DNS  
- DHCP  

Firewall rules were adjusted to allow only required traffic between Clients and Servers.

---

## Validation

Segmentation was validated using controlled testing from different network zones.

---

### Guest Network Testing

Testing was performed from the Guest network using a Kali Linux system.

The following behavior was observed:

- Scanning internal networks was blocked  
- Direct communication with Domain Controllers was blocked  
- Internet access was functional  

---

### Client Network Testing

Clients were able to:

- join the domain  
- authenticate against Domain Controllers  
- resolve DNS  

Unnecessary communication to other networks was restricted.

---

## Observations

- Segmentation significantly reduces lateral movement possibilities  
- Firewall rules must be carefully designed to avoid breaking functionality  
- Active Directory requires specific ports to function correctly  
- Testing from an untrusted network provides valuable validation  

---

## Summary

This phase establishes:

- clear trust boundaries between network segments  
- strict control over inter-network communication  
- enforcement of least privilege principles  

The network is now segmented and prepared for secure exposure of services in the DMZ.