# Design-and-Simulation-of-an-Enterprise-Banking-Network-System

## Project Overview & Rationale
This project demonstrates the design and implementation of a 4-floor enterprise banking network architecture using Cisco Packet Tracer. 

The infrastructure connects 12 distinct departmental zones across four floors using a full **OSPF Area 0 dynamic routing core**, **Layer 3 Switch Virtual Interfaces (SVIs)**, **Centralized DHCP Relay Services**, **Serial WAN Links**, **Port-Security Enforcement**, **Wireless Access Points**, and a dedicated **Server Room Infrastructure**.

-------------------------+
                      |   CENTRAL SERVER ROOM   |
                      |  DHCP | DNS | HTTP | Mail|
                      +------------+------------+
                                   |
                                   | VLAN 120
+-------------------+                  v                  +-------------------+
|  FIRST FLOOR L3   |<=>[ ]<=>|  THIRD FLOOR L3   |
|   VLANs 10 - 60   |   OSPF Core      |   OSPF Core      |  VLANs 70 - 120   |
+-------------------+   (Area 0)       |   (Area 0)       +-------------------+
||                            |                            ||
|| Access / Trunk             |                            || Access / Trunk
v                             v                            v
+-------------------+                                     +-------------------+
|  SECOND FLOOR L3  |<===================================>|  FOURTH FLOOR L3   |
|   VLANs 10 - 60   |              WAN Links              |  VLANs 70 - 120   |
+-------------------+                                     +-------------------+


### Technical Highlights:
* **Multi-Floor VLAN Segmentation:** 12 dedicated VLANs mapped across 12 Layer 2 access switches (3 departmental switches per floor).
* **Layer 3 Switching & SVIs:** Inter-VLAN routing powered directly by Layer 3 core distribution switches using SVIs (`interface Vlan`).
* **Centralized DHCP Relay:** Distributed `ip helper-address` directives on all client SVIs forwarding requests to a dedicated DHCP Server (`192.168.12.196`).
* **OSPF Area 0 Routing Core:** Complete mesh network utilizing point-to-point `/30` links between all Floor Core Routers and Layer 3 Switches.
* **Layer 2 Port Security:** Hardened end-user access ports configured with `switchport port-security`, `maximum 2`, and `mac-address sticky`.
* **Dedicated Server Infrastructure:** Static IP allocation for central services including DNS (`www.gtech.com` pointing to `192.168.12.196`), HTTP, and DHCP pools.
* **WLAN Access Points:** Access points integrated into each floor zone to support wireless host configurations.
* **Hardened Administrative Access:** SSH line transport (`transport input ssh`), Privilege Level 15 local user authentication, encrypted passwords, and warning banners.

---

## Network Architecture & Addressing Matrix

### Departmental Subnet & VLAN Mapping

| Floor | Department / Zone | VLAN ID | Subnet / CIDR | Default Gateway | DHCP Pool Name | DHCP Address Scope |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Floor 1** | Management | VLAN 10 | `192.168.10.0/26` | `192.168.10.1` | `MANAGEMENT-POOL` | `192.168.10.6` - `.62` |
| **Floor 1** | Research | VLAN 20 | `192.168.10.64/26` | `192.168.10.65` | `RESEARCH-POOL` | `192.168.10.70` - `.126` |
| **Floor 1** | HR | VLAN 30 | `192.168.10.128/26` | `192.168.10.129` | `HR-POOL` | `192.168.10.134` - `.190` |
| **Floor 2** | Marketing | VLAN 40 | `192.168.10.192/26` | `192.168.10.193` | `MARKETING-POOL` | `192.168.10.198` - `.254` |
| **Floor 2** | Accounting | VLAN 50 | `192.168.11.0/26` | `192.168.11.1` | `ACCOUNTING-POOL` | `192.168.11.6` - `.62` |
| **Floor 2** | Finance | VLAN 60 | `192.168.11.64/26` | `192.168.11.65` | `FINANCE-POOL` | `192.168.11.70` - `.126` |
| **Floor 3** | Logistics & Store | VLAN 70 | `192.168.11.128/26` | `192.168.11.129` | `LOGISTICS&STORE-POOL` | `192.168.11.134` - `.190` |
| **Floor 3** | Customer Care | VLAN 80 | `192.168.11.192/26` | `192.168.11.193` | `CUSTOMER_CARE-POOL` | `192.168.11.198` - `.254` |
| **Floor 3** | Guest Area | VLAN 90 | `192.168.12.0/26` | `192.168.12.1` | `GUESTAREA-POOL` | `192.168.12.6` - `.62` |
| **Floor 4** | Administration | VLAN 100 | `192.168.12.64/26` | `192.168.12.65` | `ADMINISTRATION-POOL` | `192.168.12.70` - `.126` |
| **Floor 4** | ICT | VLAN 110 | `192.168.12.128/26` | `192.168.12.129` | N/A | Static / Manual Allocation |
| **Floor 4** | Server Room | VLAN 120 | `192.168.12.192/26` | `192.168.12.193` | `serverPool` | Dedicated Server Subnet |

---

### Core Routed Infrastructure Subnets (/30 Links)

| Connection Link | Interface A | Interface B | Subnet / CIDR | Link Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Floor 1 L3SW ↔ Floor 1 Router** | L3-Switch (`Gi1/0/1`) | F1-Router (`Gi0/1`) | `10.10.10.0/30` | Distribution Core Routed Link |
| **Floor 1 L3SW ↔ Floor 2 Router** | L3-Switch (`Gi1/0/2`) | F2-Router (`Gi0/1`) | `10.10.10.4/30` | Distribution Core Routed Link |
| **Floor 2 L3SW ↔ Floor 2 Router** | L3-Switch (`Gi1/0/1`) | F2-Router (`Gi0/2`) | `10.10.10.12/30` | Distribution Core Routed Link |
| **Floor 2 L3SW ↔ Floor 1 Router** | L3-Switch (`Gi1/0/2`) | F1-Router (`Gi0/2`) | `10.10.10.8/30` | Distribution Core Routed Link |
| **Floor 3 L3SW ↔ Floor 3 Router** | L3-Switch (`Gi1/0/1`) | F3-Router (`Gi0/1`) | `10.10.10.40/30` | Distribution Core Routed Link |
| **Floor 3 L3SW ↔ Floor 4 Router** | L3-Switch (`Gi1/0/2`) | F4-Router (`Gi0/2`) | `10.10.10.52/30` | Distribution Core Routed Link |
| **Floor 4 L3SW ↔ Floor 4 Router** | L3-Switch (`Gi1/0/1`) | F4-Router (`Gi0/1`) | `10.10.10.44/30` | Distribution Core Routed Link |
| **Floor 4 L3SW ↔ Floor 3 Router** | L3-Switch (`Gi1/0/2`) | F3-Router (`Gi0/2`) | `10.10.10.48/30` | Distribution Core Routed Link |
| **Floor 1 Router ↔ Floor 2 Router** | F1-Router (`Se0/3/1`) | F2-Router (`Se0/3/0`) | `10.10.10.16/30` | Inter-Floor WAN Serial Link |
| **Floor 1 Router ↔ Floor 3 Router** | F1-Router (`Se0/3/0`) | F3-Router (`Se0/3/0`) | `10.10.10.20/30` | Inter-Floor WAN Serial Link |
| **Floor 2 Router ↔ Floor 4 Router** | F2-Router (`Se0/3/1`) | F4-Router (`Se0/3/0`) | `10.10.10.28/30` | Inter-Floor WAN Serial Link |
| **Floor 3 Router ↔ Floor 4 Router** | F3-Router (`Se0/3/1`) | F4-Router (`Se0/3/1`) | `10.10.10.24/30` | Inter-Floor WAN Serial Link |

---

## ⚙️ Core Configuration Extracts

### 1. Layer 3 Distribution Switch (SVIs, DHCP Relay, and Trunking)
```cisco
hostname Layer3-Switch

! Enable Hardware Inter-VLAN Routing
ip routing

! Interface Trunking to Layer 2 Access Switches
interface GigabitEthernet1/0/3
 switchport mode trunk
!
interface GigabitEthernet1/0/4
 switchport mode trunk

! SVI Gateways with Centralized DHCP Helper
interface Vlan10
 mac-address 0060.3ec1.0801
 ip address 192.168.10.1 255.255.255.192
 ip helper-address 192.168.12.196

interface Vlan20
 mac-address 0060.3ec1.0802
 ip address 192.168.10.65 255.255.255.192
 ip helper-address 192.168.12.196

! OSPF Area 0 Routing
router ospf 10
 log-adjacency-changes
 network 192.168.10.0 0.0.0.63 area 0
 network 192.168.10.64 0.0.0.63 area 0
 network 10.10.10.0 0.0.0.3 area 0
 network 10.10.10.4 0.0.0.3 area 0

### 2. Layer 2 Access Switch (Port Security & VLAN Assignment)

hostname Layer2-Switch

! Uplinks to Distribution Switch
interface FastEthernet0/1
 switchport mode trunk
interface FastEthernet0/2
 switchport mode trunk

! Hardened Edge Access Interfaces
interface FastEthernet0/3
 switchport access vlan 10
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky

### 3. Core Router OSPF & SSH Hardening

hostname Core-Layer-Router

! Domain & AAA Management
ip domain-name cisco.com
username cisco privilege 15 secret 5 $1$mERr$hx5rVt7rPNoS4wqbXKX7m0
enable secret 5 $1$mERr$hx5rVt7rPNoS4wqbXKX7m0

! WAN Interfaces
interface Serial0/3/0
 ip address 10.10.10.21 255.255.255.252
 clock rate 64000

! OSPF Area 0 Deployment
router ospf 10
 log-adjacency-changes
 network 10.10.10.0 0.0.0.3 area 0
 network 10.10.10.8 0.0.0.3 area 0
 network 10.10.10.16 0.0.0.3 area 0

! Encrypted Administration Access
line vty 0 15
 login local
 transport input ssh

### Verification & Testing Results
1. Automated Dynamic IP Assignment (DHCP)
End-user workstations obtain valid dynamic IPv4 parameters directly from the central DHCP server (192.168.12.196) across Layer 3 relay boundaries.

Interface: FastEthernet0
IP Configuration: Dynamic (DHCP)
IPv4 Address:     192.168.11.136
Subnet Mask:      255.255.255.192
Default Gateway:  192.168.11.129
DNS Server:       192.168.12.196

2. Full Mesh End-to-End ICMP Connectivity
End-to-end routing is verified from host workstations (PC0(6)) across multiple Layer 3 SVIs and serial WAN backbones

C:\> ping 192.168.12.7

Pinging 192.168.12.7 with 32 bytes of data:
Request timed out.
Reply from 192.168.12.7: bytes=32 time<1ms TTL=127
Reply from 192.168.12.7: bytes=32 time=1ms TTL=127
Reply from 192.168.12.7: bytes=32 time<1ms TTL=127

Ping statistics for 192.168.12.7:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 1ms, Average = 0ms

3. Enterprise DNS Name Resolution
DNS resolution maps web domain requests directly to internal application servers:

Domain Record: www.gtech.com
Target Host IP: 192.168.12.196 (Type A Record)

