# Cisco Packet Tracer Enterprise Networking Labs

Hands-on enterprise network design, switching, routing, VLAN segmentation, and network service simulation labs completed through the **Cisco Networking Academy** (`Exploring Networking with Cisco Packet Tracer`, `Getting Started with Cisco Packet Tracer`, and `Exploring IoT`).

## Lab Architecture & Topologies

```text
  [ Branch / User LANs ] ---> [ Access/Trunk Switches (VLANs) ] ---> [ Enterprise Routers ] ---> [ Core Servers / WAN ]
```

### 1. Enterprise Switching & VLAN Segmentation
- Configured multi-switch topologies using access and trunk links (`802.1Q`) to separate departmental traffic (`VLAN 10`, `VLAN 20`, `Management`), reducing broadcast domains and isolating sensitive network segments.
- Verified interface states, MAC address tables, and end-to-end reachability using Cisco IOS CLI diagnostics (`show vlan brief`, `show ip interface brief`, `ping`, `traceroute`).

### 2. IPv4/IPv6 Subnetting & Inter-VLAN Routing
- Designed structured IP addressing and subnetting schemes across multi-router topologies.
- Configured Router-on-a-Stick (inter-VLAN routing), static routes, and default gateways to enable controlled communication across subnets.

### 3. Core Network Services (DHCP, DNS & Web Servers)
- Deployed and tested centralized **DHCP** address pools, **DNS** name resolution, and internal HTTP servers within simulated corporate networks to validate client-server workflows.

### 4. Connected Edge & IoT Fundamentals
- Simulated edge sensors, wireless controllers, and home/branch gateways in Packet Tracer to analyze device onboarding and the importance of isolating edge endpoints from core corporate LANs.


## Lab Completion Previews 

### 1. Cisco IOS Switch CLI Configuration & Verification (`Office-SW2`)
![Cisco Switch CLI](cisco-switch-cli-config.png)

### 2. Cisco Network Controller & Physical Rack Deployment
![Cisco Network Controller](cisco-network-controller.png)

### 3. Simulation Mode Packet & OSI Layer 3 Header Inspection
![PDU OSI Analysis](packet-tracer-pdu-osi-analysis.png)

### 4. Multi-Site ISP & Branch Cluster Topology
![Multi-Site ISP Topology](multi-site-isp-topology.png)
