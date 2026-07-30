# Linux Network Security Homelab

## Overview
This project demonstrates the development of a small enterprise network inside a virtualized environment.

The lab consists of 6 virtual machines:
- **vSwitch** - OpenVSwitch
- **Server 1** - Router, Firewall, DHCP and DNS
- **Server 2** - NGINX Web Server
- **Server 3** - RAID5 Storage and SMB File Server
- **Client PC1** - VLAN 10
- **Client PC2** - VLAN 20

## Network Architechture
| Network | Purpose |
|---------|---------|
| 192.168.1.0/24 | Default Network |
| 192.168.3.0/24 | VLAN 10 |
| 192.168.4.0/24 | VLAN 20 |

