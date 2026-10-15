# 📝 Lab 13: Inter-VLAN Routing and Layer-3 Access Hardening via Multilayer Switch Virtual Interfaces (SVIs)

![Inter-VLAN Multi-Segment Configuration Topology](./topology.png)

### 🎯 Objective
To engineer a scalable hierarchical architecture using a Layer-3 Multilayer Switch (`SW1`) to orchestrate **Inter-VLAN Routing via Switch Virtual Interfaces (SVIs)**. This laboratory demonstrates defensive security alignment and zone segmentation by breaking a flat layer-2 infrastructure into isolated organizational departments (**VLAN 10: HR**, **VLAN 20: ADMIN**, and **VLAN 30: GUEST**). Virtual network routing vectors are then selectively engaged on the core backbone to facilitate secure, routed inter-zone traffic flow between HR and ADMIN while completely isolating the GUEST space by leaving it without a Layer-3 gateway termination point.

### 🌐 Network Topology & Addressing Schematic
The implementation centers on a Cisco 3560 Multilayer Switch (`SW1`) handling Layer-2 access segmentation and Layer-3 gateway boundaries. Host gateway mappings were assigned manually via the device configuration menus on each endpoint.

*   **VLAN 10: HR (Blue Zone Security Perimeter)**
    *   **Logical Network Space:** `100.1.1.0/24` (Subnet Mask: `255.255.255.0`)
    *   **SW1 SVI Gateway IP:** `100.1.1.100` (Assigned as Default Gateway on endpoints via Config Menu)
    *   **PC-PT (Left) IP:** `100.1.1.1`
    *   **PC-PT (Right) IP:** `100.1.1.2`
*   **VLAN 20: ADMIN (Teal Zone Security Perimeter)**
    *   **Logical Network Space:** `150.1.1.0/24` (Subnet Mask: `255.255.255.0`)
    *   **SW1 SVI Gateway IP:** `150.1.1.100` (Assigned as Default Gateway on endpoints via Config Menu)
    *   **Laptop-PT (Left) IP:** `150.1.1.1`
    *   **Laptop-PT (Right) IP:** `150.1.1.2`
*   **VLAN 30: GUEST (Yellow Zone Security Perimeter - Isolated Layer-2 Only)**
    *   **Logical Network Space:** `200.1.1.0/24` (Subnet Mask: `255.255.255.0`)
    *   **SW1 SVI Gateway IP:** *None Configured* (Explicitly left without an active Layer-3 SVI)
    *   **PC-PT (Isolated) IP:** `200.1.1.1`

---

### 🚀 Key CLI Configurations

#### 1. Port Hardening Initialization & Logical Domain Mapping
To maintain crisp configuration boundaries and enforce strict port-security baselines, all FastEthernet and GigabitEthernet switch ports were completely shut down to flush active table states. The custom departmental database boundaries were then instantiated on the core platform.

```text
Router> enable
Router# configure terminal
Router(config)# hostname SW1

! Purging Active Link States across All FastEthernet and GigabitEthernet Ports
SW1(config)# interface range FastEthernet0/1 - 24
SW1(config-if-range)# shutdown
SW1(config-if-range)# exit

SW1(config)# interface range GigabitEthernet0/1 - 2
SW1(config-if-range)# shutdown
SW1(config-if-range)# exit

! Building Fragmented Departmental Database Profiles
SW1(config)# vlan 10
SW1(config-vlan)# name HR
SW1(config-vlan)# vlan 20
SW1(config-vlan)# name ADMIN
SW1(config-vlan)# vlan 30
SW1(config-vlan)# name GUEST
SW1(config-vlan)# exit
```

#### 2. Access Layer Grouping & Spanning Tree Edge Port Optimization
Using interface range execution parameters, client links were systematically bound into their respective VLAN domains, forced into access operational mode, optimized via Spanning Tree PortFast commands, and brought online concurrently.

```text
! Mapping VLAN 10 (HR Segment) Profile Matrices
SW1(config)# interface range FastEthernet0/1 - 2
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
SW1(config-if-range)# spanning-tree portfast
SW1(config-if-range)# no shutdown
SW1(config-if-range)# exit

! Mapping VLAN 20 (ADMIN Segment) Profile Matrices
SW1(config)# interface range FastEthernet0/3 - 4
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 20
SW1(config-if-range)# spanning-tree portfast
SW1(config-if-range)# no shutdown
SW1(config-if-range)# exit

! Mapping VLAN 30 (GUEST Segment) Profile Matrices
SW1(config)# interface FastEthernet0/5
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 30
SW1(config-if)# spanning-tree portfast
SW1(config-if)# no shutdown
SW1(config-if)# exit
```

#### 3. Activating Multi-Zone Layer-3 Switch Virtual Interfaces (SVIs)
The engine was transitioned into a Layer-3 multi-zone gateway array by globally enabling the internal IP routing processor and defining the underlying SVI termination boundaries. Note that **VLAN 30 (GUEST)** is intentionally excluded from SVI generation to enforce absolute perimeter isolation.

```text
! Activating Global Layer-3 IPv4 Hardware Forwarding Engine
SW1(config)# ip routing

! Provisioning Virtual Network Interface Gateways for Routed Zones
SW1(config)# interface vlan 10
SW1(config-if)# ip address 100.1.1.100 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit

SW1(config)# interface vlan 20
SW1(config-if)# ip address 150.1.1.100 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit

! Note: Interface vlan 30 left unconfigured to deny dynamic inter-vlan routing entry
SW1# write
```

---

### 🔍 Verification & Diagnostics

#### 1. SVI Status and Hardware Interface Inspections
Hardware interface up-time and virtual mapping registers were analyzed using the operational commands `show ip interface brief` and `show vlan brief`. The outputs verified that VLAN 10 and VLAN 20 virtual interfaces were completely active and responding in an `up / up` status configuration, while VLAN 30 remained strictly a Layer-2 isolation domain. All unused interfaces, including GigabitEthernet ports, were successfully confirmed as administrative shutdown states.

#### 2. Cross-Zone Routed Inter-VLAN Verification
Cross-subnet transactional lookups were successfully audited via ICMP ping executions, confirming functional routing tables on the core switch platform:
*   **Intra-VLAN Execution Check:** Local transmission from HR Node `100.1.1.1` to neighbor node `100.1.1.2` registered a status of **Successful**.
*   **Inter-VLAN Execution Check (HR to ADMIN):** Cross-zone transmission routed through the switch core via SVI maps from HR Node `100.1.1.1` over to ADMIN Laptop Node `150.1.1.1` successfully converged, generating a status of **Successful**.
*   **Isolated Destination Drop Test (HR to GUEST):** Attempts to pass traffic across boundaries to the isolated GUEST workspace network destination (`200.1.1.1`) returned an absolute status validation tracker of **Failed**, verifying that traffic cannot be routed to or from an interface lacking a Layer-3 SVI gateway configuration.
