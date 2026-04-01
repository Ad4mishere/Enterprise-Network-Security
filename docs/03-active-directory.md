# 03 - Active Directory

---

## Purpose

The purpose of this phase is to implement centralized identity and directory services within the network.

Active Directory serves as the core component for authentication, authorization, DNS resolution, and DHCP integration. It enables consistent identity management across systems and provides the foundation for secure communication within the environment.

---

## Role of Active Directory

Active Directory is responsible for:

- Authenticating users and systems  
- Authorizing access to resources  
- Providing DNS resolution for domain services  
- Supporting centralized management of systems  
- Integrating with network services such as DHCP  

It acts as the central identity authority within the network.

---

## Architecture Integration

Active Directory is deployed within the **Servers network (192.168.1.0/24)**, which represents the most trusted zone in the environment.

Two Domain Controllers are used:

| Server | IP | Role |
|--------|----|-----|
| DC1 | 192.168.1.10 | AD DS, DNS, DHCP |
| DC2 | 192.168.1.11 | AD DS, DNS |

---

## Design Considerations

---

### Centralized Identity

All domain-joined systems rely on Active Directory for authentication.

This ensures:

- Consistent identity management  
- Centralized control of access  
- Integration with security policies  

---

### DNS Dependency

Active Directory is tightly dependent on DNS.

All domain-joined systems must use Domain Controllers as their DNS servers.

Failure to do so results in:

- Authentication issues  
- Inability to locate domain services  
- Broken domain functionality  

---

### Redundancy

Two Domain Controllers are deployed to provide:

- High availability  
- Fault tolerance  
- Replication of directory data  

This ensures that identity services remain available even if one controller fails.

---

### Placement in Trusted Network

Domain Controllers are placed in the Servers network, which is considered highly trusted.

Access to this network is strictly controlled via firewall rules.

This reduces the risk of:

- Unauthorized access  
- Credential exposure  
- Compromise of identity infrastructure  

---

## Network Dependencies

Active Directory relies on specific network communication between clients and Domain Controllers.

Required services include:

- DNS (53)  
- Kerberos (88)  
- LDAP (389)  
- SMB (445)  

These dependencies directly influence firewall policy design.

---

## Domain Configuration

The domain is configured as:

- Domain name: `lab.local`  

This provides:

- Internal namespace for identity services  
- Centralized authentication domain  
- Integration point for clients and servers  

---

## Client Integration

Client systems are joined to the domain.

This enables:

- Centralized authentication  
- Application of Group Policy  
- Access to domain resources  

All clients:

- Use Domain Controllers as DNS  
- Authenticate against Active Directory  
- Receive policies from the domain  

---

## Security Considerations

---

### Protection of Domain Controllers

Domain Controllers represent the most critical assets in the environment.

If compromised, an attacker can gain:

- Full control of identity  
- Access to credentials  
- Control over domain systems  

Therefore:

- Access to Domain Controllers is restricted  
- Only required ports are allowed  
- No unnecessary exposure is permitted  

---

### Network Isolation

Domain Controllers are not directly exposed to:

- Guest network  
- DMZ  
- External networks  

This reduces attack surface and prevents direct access from untrusted zones.

---

### Dependency on Firewall Enforcement

Active Directory functionality depends on correct firewall configuration.

If required ports are blocked:

- Domain join fails  
- Authentication fails  
- DNS resolution fails  

This highlights the tight coupling between identity and network design.

---

## Validation

The Active Directory deployment was validated through:

---

### Domain Join

- Clients successfully joined the domain  
- Authentication against Domain Controllers was verified  

---

### DNS Resolution

- Domain records resolved correctly  
- Clients were able to locate Domain Controllers  

---

### Redundancy Verification

- Both Domain Controllers were reachable  
- Directory services were available across the environment  

---

## Observations

Active Directory introduces strong dependencies within the network.

- It requires reliable DNS  
- It depends on correct firewall rules  
- It is critical for authentication  

This reinforces the importance of proper network design and traffic control.

---

## Transition to DHCP and DNS Integration

With Active Directory in place:

- Identity services are operational  
- DNS is centralized  

The next phase focuses on integrating DHCP and ensuring proper IP assignment across segmented networks.

---

## Implementation Notes

### Domain Controller Deployment

Two Domain Controllers were deployed to provide redundancy and improve availability of identity services.

The servers were configured with static IP addresses:

- DC1: 192.168.1.10  
- DC2: 192.168.1.11  

Both Domain Controllers are located in the Servers network (192.168.1.0/24), which is connected to the firewall interface (192.168.1.1).

This ensures that all identity-related traffic remains within a controlled and trusted network segment.

---

### Forest and Domain Configuration

Active Directory was initially deployed on DC1, where a new forest and domain were created:

- Domain name: lab.local  

DC2 was then joined to the domain and promoted to a Domain Controller.

This process ensures:

- replication of directory data  
- redundancy of authentication services  
- improved resilience in case of failure  

---

### Domain Controller Integration

Before joining DC2 to the domain:

- a static IP address was configured  
- DNS was set to point to DC1  

DC2 was first joined to the domain as a member server, and then promoted to a Domain Controller.

This approach follows standard deployment practices for multi-DC environments.

---

### DNS Configuration

DNS was installed and configured on both Domain Controllers.

Each Domain Controller is configured to use:

- itself (loopback or local DNS)  
- the other Domain Controller as secondary DNS  

All domain-joined systems are configured to use Domain Controllers as their DNS servers.

This is critical for:

- domain discovery  
- authentication  
- service location  

---

### DHCP Role Placement

The Domain Controllers were also configured to host DHCP services.

This allows:

- centralized IP address management  
- integration between DHCP and DNS  
- alignment with enterprise design practices  

---

### Administrative Accounts

An additional administrative account was created alongside the default administrator account.

This follows best practices by:

- avoiding reliance on a single privileged account  
- enabling better account management and auditing  

---

### Client Integration

A Windows client was deployed in the Clients network (192.168.10.0/24).

The client was configured with:

- correct network settings  
- DNS pointing to the Domain Controller  

The system was then joined to the domain (lab.local).

---

### User and Computer Management

A user account was created in Active Directory Users and Computers.

This allows:

- centralized user management  
- application of Group Policies  
- controlled access to domain resources  

The client system successfully authenticated using domain credentials, confirming correct integration.

---

### Network Dependencies Observed

During implementation, several critical dependencies were identified:

- Domain join requires correct DNS configuration  
- Domain Controllers must be reachable from the client network  
- Firewall rules must allow required AD-related traffic  

Temporary permissive firewall rules were used during initial setup to simplify troubleshooting and confirm functionality.

---

## Key Observations

- Active Directory is highly dependent on DNS  
- Incorrect DNS configuration results in immediate failure of domain functionality  
- Redundancy through multiple Domain Controllers improves reliability  
- Firewall configuration directly impacts identity services  
- Proper network design is essential for stable AD operation  

---

## Summary

This phase establishes:

- Centralized identity management  
- DNS integration within the domain  
- Redundant Domain Controllers  
- Secure placement of critical infrastructure  

Active Directory now serves as the core of identity and network services within the environment.