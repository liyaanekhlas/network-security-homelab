# Linux Network Security Homelab

## Overview
This project demonstrates the deployment of a small enterprise network inside a virtualized environment.

The lab consists of 6 virtual machines:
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

## Network Topology
![](screenshots/topology.jpg)

## Security Objectives
- Network segmentation using VLANs
- Controlled inter-network routing
- Network traffic filtering using a firewall
- Internal DNS resolution
- Dynamic IP allocation via DHCP
- SMB file sharing

---

## Configuration and Validation
### 1. vSwitch
- Configured OpenVSwitch

![](screenshots/vSwitch/settings.png)
![](screenshots/vSwitch/settings2.png)
![](screenshots/vSwitch/settings3.png)
![](screenshots/vSwitch/settings4.png)
![](screenshots/vSwitch/config.png)

---

### 2. Server 1
- Routed Internet traffic
- Configured Network Address Translation (NAT)
- Hosted DHCP server
- Hosted DNS server
- Enforced firewall policies
- Blocked communication between VLAN 10 and VLAN 20

![](screenshots/server1/settings.png)
![](screenshots/server1/settings2.png)
![](screenshots/server1/ip.png)
![](screenshots/server1/iproute.png)
![](screenshots/server1/hosts.png)
![](screenshots/server1/firewall.png)

---

### 3. Server 2
- Hosted an internal website using NGINX
- Configured local domain resolution
- Accessible by both VLANs using DNS

![](screenshots/server2/settings.png)
![](screenshots/server2/site.png)
![](screenshots/server2/html.png)
![](screenshots/server2/nginx.png)
![](screenshots/server2/php.png)

---

### 4. Server 3
- Configured RAID 5 storage
- Hosted SMB network shares

![](screenshots/server3/settings.png)
![](screenshots/server3/mdadm.png)
![](screenshots/server3/mdstat.png)
![](screenshots/server3/smbd.png)

---

### 5. Client 1
![](screenshots/client1/settings.png)
![](screenshots/client1/ip.png)
![](screenshots/client1/interfaces.png)
![](screenshots/client1/ping.png)
![](screenshots/client1/block.png)
![](screenshots/client1/dns.png)

---

### 6. Client 2
![](screenshots/client2/settings.png)
![](screenshots/client2/ip.png)
![](screenshots/client2/interfaces.png)
![](screenshots/client2/ping.png)
![](screenshots/client2/block.png)
![](screenshots/client2/dns.png)

## Key Learning Outcomes
- Built a segmented enterprise-style network from scratch.
- Configured Linux as a router and firewall.
- Implemented VLAN-based network isolation.
- Deployed DNS and DHCP infrastructure.
- Hosted internal services using NGINX.
- Configured redundant RAID 5 storage.
- Implemented SMB file sharing.
- Validated connectivity, service availability, and firewall enforcement.
