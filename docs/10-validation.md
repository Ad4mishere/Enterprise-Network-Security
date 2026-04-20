# 10 - Validation

## Purpose

The purpose of this phase is to validate that all implemented security controls are functioning as intended.

This includes verifying:

- Network segmentation  
- Firewall enforcement  
- Endpoint hardening  
- VPN access control  
- Intrusion detection  

Validation is performed through controlled testing and real system behavior.

---

## Network Segmentation

### Test

```bash
nmap 192.168.10.0/24 -Pn
```

### Result

- All scanned ports returned as **filtered**
- No direct communication between internal hosts

![Network Segmentation](../Images/nmap-user.png)

### Security Impact

- Clients cannot communicate directly with each other  
- Lateral movement is prevented  
- Network segmentation is enforced  

---

## Firewall Enforcement (Network + Host)

### Test

```powershell
Test-NetConnection 192.168.1.10 -Port 445
```

### Result

- Connectivity: reachable  
- Access: controlled  

![Firewall Connectivity](../Images/testnetconnection.png)

### Additional Test

```powershell
dir \\192.168.1.10\c$
```

### Result

- Access denied  

![SMB Access Denied](../Images/enter-dc-file-dir.png)

### Security Impact

- Network allows controlled communication  
- Endpoint policies enforce access restrictions  
- Unauthorized access is blocked  

---

## Group Policy Hardening

### Test

```powershell
gpresult /r /scope computer
```

### Result

- Security Hardening GPO applied  
- Audit GPO applied  
- Baseline policies applied  

![GPO Applied](../Images/applied-gpo.png)

### Event Logging Verification

Security logs verified via Event Viewer:

- Process creation events (Event ID 4688)  
- System audit events  

![Event Logging](../Images/eventviewer-validation.png)

### Security Impact

- Centralized policy enforcement confirmed  
- Endpoint security active  
- Full audit visibility  

---

## VPN Access Control

### Test – VPN Connection

```powershell
ipconfig
```

### Result

- VPN IP assigned: `10.10.10.2`

![VPN IP](../Images/vpn-ipconfig.png)

---

### Test – Internet Access via VPN

```powershell
Test-NetConnection google.com -Port 443
```

### Result

- Internet access successful  

![VPN Internet](../Images/testnetconnection-vpn.png)

---

### Test – Internal Access Restriction

```powershell
Test-NetConnection 192.168.10.201 -Port 445
```

### Result

- TcpTestSucceeded: False  

![VPN Blocked Internal](../Images/testnetconnection-vpn-fail.png)

---

### Security Impact

- VPN provides connectivity  
- Internal access is restricted  
- Endpoint firewall enforces least privilege  

VPN users are **not implicitly trusted**

---

## Intrusion Detection (IDS)

### Test

Traffic monitored using Suricata IDS.

### Result

Alerts generated:

- ET INFO Packed Executable Download  
- ET INFO PE EXE or DLL Windows File Download  
- Microsoft connectivity traffic  

![IDS Alerts](../Images/IDS-proof.png)

### Observation

- IDS detects allowed traffic  
- Blocked traffic is not analyzed  

### Security Impact

- Detection layer is active  
- Network visibility achieved  
- IDS complements firewall  

---

## Key Observation – Layered Security

A critical result of validation:

- Attacks are blocked at multiple layers  
- Firewall stops unauthorized traffic  
- Endpoint policies restrict access further  
- IDS provides visibility  

---

## Security Model

The environment enforces:

1. **Prevention** → Firewall & segmentation  
2. **Control** → GPO hardening  
3. **Detection** → IDS  

---

## Result

- Attack surface reduced  
- Unauthorized access prevented  
- Full visibility achieved  

---

## Summary

Validation confirms:

- Segmentation prevents lateral movement  
- Firewall enforces strict access rules  
- GPO secures endpoints  
- VPN provides controlled remote access  
- IDS provides detection and visibility  

---

## Final Outcome

The environment demonstrates a **layered security architecture** combining:

- Prevention  
- Control  
- Detection  

This reflects a realistic enterprise security design.