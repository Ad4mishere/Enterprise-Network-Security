# 06 - Group Policy Hardening

---

## Purpose

The purpose of this phase is to implement centralized security controls across the Active Directory environment using Group Policy.

This includes:

- Identity protection  
- Endpoint hardening  
- Host-based network control  
- Security logging and visibility  

The design follows:

- Least Privilege  
- Defense in Depth  
- Segmentation-aware security  

---

## Design Overview

Group Policy was used to enforce consistent security configurations across all domain-joined systems.

The implementation separates policies based on system roles to avoid conflicts and ensure stability.

---

## GPO Architecture

The environment uses a structured GPO design:

### 1. Default Domain Policy

**Scope:** Domain Root  

Used exclusively for identity-related controls:

- Password Policy  
- Account Lockout Policy  

---

### 2. Security Hardening – Clients

**Scope:** Clients OU  

Responsible for endpoint protection and system hardening:

- Windows Firewall  
- SMB, NTLM, and LDAP hardening  
- LSASS protection  
- UAC enforcement  
- RDP security  

---

### 3. Audit Policy – Clients

**Scope:** Clients OU  

Responsible for centralized logging:

- Advanced Audit Policy Configuration  
- Command-line logging  
- Security event visibility  

---

### 4. Windows Defender – Clients

**Scope:** Clients OU  

Responsible for endpoint security:

- Malware protection  
- Attack surface reduction  
- Cloud-based detection  

---

## GPO Linking & Scope

The following GPOs were linked based on system role:

- Default Domain Policy → Domain Root  
- Security Hardening – Clients → Clients OU  
- Audit Policy – Clients → Clients OU  
- Windows Defender – Clients → Clients OU  

This ensures policies are applied only to intended systems and prevents configuration conflicts.

---

## GPO Processing Model

Group Policy processing follows the LSDOU model:

Local → Site → Domain → OU  

Client-specific hardening policies are applied at the OU level to override default configurations where required.

---

## Role Separation

Domain Controllers are isolated from client hardening policies.

Separate baseline configurations are applied to Domain Controllers to ensure stability and prevent disruption of critical services such as authentication and directory services.

---

## Identity Hardening

### Password Policy

Configured in Default Domain Policy:

- Minimum password length: 12  
- Password complexity: Enabled  
- Maximum password age: 60 days  

---

### Account Lockout Policy

- Threshold: 5 failed attempts  
- Lockout duration: 15 minutes  
- Reset counter: 15 minutes  

---

### Security Impact

- Mitigates brute force attacks  
- Reduces credential stuffing risk  
- Enforces stronger authentication standards  

---

## Protocol & Credential Hardening

### NTLM Restrictions

- NTLM usage restricted  

Mitigates:

- Pass-the-Hash attacks  
- NTLM relay attacks  

---

### LDAP Hardening

- LDAP signing required  

Mitigates:

- Man-in-the-middle attacks  

---

### LSASS Protection

- LSASS configured as a protected process  

Mitigates:

- Credential dumping  
- Memory extraction attacks  

---

## Windows Firewall Hardening

### Configuration

Applied via GPO:

- Firewall enabled (Domain & Public profiles)  
- Default inbound: Block  
- Default outbound: Allow  
- Local firewall rules: Disabled  
- Logging enabled  

---

### Inbound Traffic Restriction

Default rules were modified to enforce least privilege access.

The following services were restricted:

| Service   | Port        |
|----------|------------|
| Kerberos | 88         |
| LDAP     | 389        |
| LDAPS    | 636        |
| SMB      | 445        |
| RPC      | 135 + dynamic |
| DNS      | 53         |

---

### Scope Limitation

All rules were restricted from:

ANY  

to:

Domain Controllers (192.168.1.10–11)

---

### Result

- Clients only accept inbound communication from Domain Controllers  
- Peer-to-peer communication between clients is blocked  
- Lateral movement is significantly reduced  

---

### Profile Restriction

All AD-related rules apply only to:

- Domain Profile  

---

### Security Impact

- Prevents AD exposure on public networks  
- Protects roaming devices  

---

### Local Rule Enforcement

- Local firewall rules disabled  

Prevents:

- Unauthorized rule creation  
- Policy bypass by local administrators  

---

### Firewall Logging

- Dropped packets: Enabled  
- Successful connections: Enabled  

---

### Outcome

- Increased visibility  
- Improved incident response capability  

---

## SMB Hardening

- SMB signing required  
- Guest access disabled  

---

### Security Impact

- Prevents relay attacks  
- Protects against MITM  

---

## User Account Control (UAC)

- Admin Approval Mode enabled  

---

### Security Impact

- Prevents silent privilege escalation  
- Enforces user interaction for elevation  

---

## Remote Desktop Hardening

- Network Level Authentication (NLA) enabled  

---

### Security Impact

- Requires authentication before session creation  
- Reduces exposure to brute force attacks  

---

## Windows Defender Hardening

Configured via dedicated GPO:

- Real-time protection enabled  
- Cloud-delivered protection enabled  
- Potentially Unwanted Applications (PUA) blocked  
- Network protection enabled  

---

### Security Impact

- Prevents malware execution  
- Detects suspicious behavior  
- Reduces attack surface  

---

## Advanced Audit Policy

Advanced audit logging was configured:

### Key Logging Categories

- Logon / Logoff  
- Credential validation  
- Account management  
- Privilege use  
- Policy changes  
- System events  

---

### Process Monitoring

- Process creation logging enabled  
- Command-line arguments included  

(Event ID 4688)

---

### Event Log Configuration

- Security log size: 512MB+  
- Retention: Overwrite as needed  

---

### Security Impact

- Full visibility into system activity  
- Supports detection and forensic analysis  

---

## Defense in Depth

Security is enforced at multiple layers:

### Network Layer (OPNsense)

- VLAN segmentation  
- Firewall policies  

---

### Host Layer (GPO)

- Windows Firewall  
- Endpoint restrictions  

---

### Combined Effect

Attackers must bypass:

1. Network firewall  
2. Host-based firewall  
3. Endpoint protections  

---

## Validation

The configuration was validated through practical testing:

- Failed login attempts triggered account lockout  
- Unauthorized SMB access was denied  
- Defender blocked simulated malware (EICAR)  
- Command-line execution was logged (Event ID 4688)  
- Security logs were generated and verified  

---

## Security Perspective

This implementation mitigates multiple attack vectors:

- Brute force → account lockout policies  
- Credential dumping → LSASS protection  
- NTLM relay → NTLM restrictions + SMB signing  
- Lateral movement → host-based firewall  
- Malware → Defender protection  
- Lack of visibility → audit logging  

---

## Summary

This phase establishes centralized endpoint and identity security across the environment.

The implementation demonstrates:

- Strong authentication controls  
- Hardened endpoints  
- Controlled network communication  
- Full logging and visibility  

The result is a secure, enterprise-aligned Active Directory environment with layered defenses.