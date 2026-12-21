# Linux Network Security Homelab

## Overview
This project demonstrates the deployment of a small enterprise network inside a virtualized environment.

- The lab consists of 6 virtual machines:
1. **vSwitch** - OpenVSwitch
2. **Server 1** - Router, Firewall, DHCP and DNS
3. **Server 2** - NGINX Web Server
4. **Server 3** - RAID5 Storage and SMB File Server
5. **Client PC1** - VLAN 10
6. **Client PC2** - VLAN 20

## Network Architechture
| Network | Purpose |
|---------|---------|
| 192.168.1.0/24 | Default Network |
| 192.168.3.0/24 | VLAN 10 |
| 192.168.4.0/24 | VLAN 20 |

## Security Objectives
- Network segmentation using VLANs
- Controlled inter-network routing
- Network traffic filtering using a firewall
- Internal DNS resolution
- Dynamic IP allocation via DHCP
- SMB file sharing

---

## Server Configuration
![](screenshots/server1/Screenshot 2026-07-07 201202.png)

## Client Validation

## Skills Demonstrated
