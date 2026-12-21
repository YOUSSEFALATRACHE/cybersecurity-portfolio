# OPNsense Security Infrastructure

**Segmented network security and remote-access lab**  
**Role:** Student designer and administrator  
**Status:** Completed academic lab

## Overview and objectives

This lab applied network-security controls to a segmented environment with LAN, WAN, and DMZ zones. The objective was to control traffic between trust boundaries, provide secure remote access, and test intrusion-prevention behavior.

## Architecture

```mermaid
flowchart LR
    Internet[WAN / Internet] --> FW[OPNsense Firewall]
    Remote[Remote VPN Client] -->|OpenVPN tunnel| FW
    FW --> LAN[LAN Zone]
    FW --> DMZ[DMZ Zone]
    IDS[Suricata IDS/IPS] --- FW
    FW --> Logs[Firewall and IDS/IPS Events]
```

The diagram is intentionally high level. Public documentation does not expose lab addresses, credentials, rule exports, or private configuration.

## Main implemented features

- Separate LAN, WAN, and DMZ network segments
- Firewall policies controlling traffic between network zones
- Secure OpenVPN access for remote connectivity
- Suricata integration and intrusion-prevention behavior testing

## Technologies

- OPNsense
- Suricata
- OpenVPN
- TCP/IP, routing, NAT, and segmented network design

## Technical challenge and solution

**Challenge:** Services needed controlled connectivity across zones without treating every network as equally trusted.

**Solution:** The lab separated LAN and DMZ workloads behind OPNsense, applied inter-zone firewall policy, and used OpenVPN for authenticated remote access. Suricata was then exercised to verify that intrusion-prevention events could be observed in the protected path.

## Verified results

- Network segmentation and inter-zone firewall policy were configured in the lab.
- Secure OpenVPN connectivity and Suricata intrusion-prevention behavior were tested.
- No public throughput, attack-blocking count, or availability metric is claimed.

## Screenshot availability

No sanitized screenshot from the original lab was available for safe publication. The architecture diagram above documents the verified design without recreating unsupported evidence.

## Skills demonstrated

Network segmentation, firewall policy, routing and NAT, VPN configuration, IDS/IPS integration, security testing, and troubleshooting.

## Disclosure boundary

Configuration exports, credentials, keys, lab addresses, packet captures, and raw logs are not included in this repository.
