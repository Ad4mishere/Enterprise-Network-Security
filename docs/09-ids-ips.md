# 09 - Intrusion Detection (Suricata on OPNsense)

---

## Purpose

The purpose of this phase is to implement network-level detection capabilities within the environment.

While previous phases focused on prevention (firewall, segmentation, hardening), this phase introduces:

- Traffic visibility  
- Threat detection  
- Alert generation  

This completes the security model by adding a **detection layer** on top of existing controls.

---

## Design Overview

Suricata was deployed on the OPNsense firewall using the built-in Intrusion Detection system.

The IDS operates in **detection mode**, meaning:

- Traffic is analyzed  
- Alerts are generated  
- No automatic blocking is performed  

This allows safe validation without impacting network functionality.

---

## Deployment Architecture

Suricata was enabled on the following interfaces:

### WAN Interface

- Monitors inbound internet traffic  
- Detects external threats such as:
  - port scanning  
  - unsolicited connections  
  - exploit attempts  

---

### DMZ Interface

- Monitors traffic targeting exposed services  
- Provides inspection of traffic that passes firewall rules  

---

## Design Rationale

This placement ensures:

- **Broad visibility** of external traffic (WAN)  
- **Deep inspection** of exposed services (DMZ)  

Internal networks (Clients) are already heavily restricted and generate minimal observable traffic.

---

## Configuration

### IDS Activation

Configured via:


Services → Intrusion Detection → Administration


Settings applied:

- Intrusion Detection: Enabled  
- Promiscuous Mode: Enabled  
- Interfaces: WAN, DMZ  

---

### Rule Set

Rules were installed from:

- Emerging Threats Open (ET Open)

Configuration:

- All categories enabled  
- Rules updated and applied  

---

### Detection Coverage

The ET Open ruleset provides detection for:

- Port scanning  
- Malware-related traffic  
- Suspicious HTTP activity  
- Exploit attempts  
- Protocol anomalies  

---

## Alert Monitoring

Alerts were monitored via:


Services → Intrusion Detection → Alerts


Each alert provides:

- Timestamp  
- Source and destination IP  
- Ports  
- Rule ID (SID)  
- Description  

---

## Validation

Detection capability was validated through real network traffic.

---

### Observed Alerts

Examples of generated alerts:

- ET INFO Packed Executable Download  
- ET INFO PE EXE or DLL Windows File Download  
- ET INFO Microsoft Connection Test  

---

### Interpretation

The alerts were primarily informational, which is expected in a controlled lab.

They confirm that:

- Traffic is being inspected  
- Rules are functioning  
- Detection engine is operational  

---

## Key Observation - Prevention vs Detection

A critical observation during testing:

- Strict firewall rules prevent most unauthorized traffic from reaching internal systems  
- As a result, some attack simulations (e.g. nmap scans) do not generate IDS alerts  

---

### Explanation

IDS can only analyze traffic that:

- Reaches the monitored interface  
- Is not already blocked by firewall rules  

---

### Result

- Scanning attempts from untrusted networks are blocked before reaching targets  
- Lateral movement is prevented at both network and host levels  

---

## Security Insight

This demonstrates a layered approach:

1. Firewall blocks unauthorized traffic  
2. IDS analyzes allowed traffic  

---

### Outcome

- Prevention reduces exposure  
- Detection provides visibility where traffic is permitted  

---

## Limitations

- IDS visibility is dependent on allowed traffic paths  
- Fully blocked traffic does not generate alerts  
- Internal traffic between restricted hosts is minimal  

---

## Security Model Integration

This phase completes the security architecture:

| Layer        | Function            |
|-------------|-------------------|
| Firewall     | Prevention        |
| GPO Hardening| Endpoint security |
| VPN          | Controlled access |
| IDS          | Detection         |

---

## Summary

The IDS implementation provides:

- Visibility into network traffic  
- Detection of suspicious behavior  
- Validation of layered security design  

The environment now combines:

- Strong prevention controls  
- Controlled access paths  
- Network-level detection  

This reflects a realistic enterprise approach where detection complements prevention rather 