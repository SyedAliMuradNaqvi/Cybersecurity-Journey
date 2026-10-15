# 📝 Test Lab 01: CCNA Mid-Term Comprehensive Practical Skills Examination

![Comprehensive Network Engineering Infrastructure Examination](./topology.png)

### 🎯 Objective
To independently architect, configure, and secure a multi-zone corporate network infrastructure under strict testing constraints. This comprehensive practical skills exam validates the seamless integration of all core competencies mastered across Labs 01 to 14, blending automated multi-vendor wireless distribution, advanced dynamic multi-hop routing architectures, secure multi-zone subinterface routing boundaries, edge perimeter address obfuscation, and hardened layer-2 port-security policies on a unified topology.

### 🌐 Network Topology & Addressing Schematic
The enterprise design spans a secure private headquarters network, an intermediate transit provider environment, and a segmented corporate office.

#### 1. Core Wireless Headquarter Subnets (Private Network Zone)
*   **Management & Infrastructure Segment:** `192.168.1.0/24`
    *   **Router 1 Gateway (Fa0/1):** `192.168.1.254`
    *   **DHCP Server Host IP:** `192.168.1.250`
    *   **Cisco 2504 WLC Management IP:** `192.168.1.252`
    *   **Management PC IP:** `192.168.1.251`
*   **Wireless User DHCP Segment:** Managed autonomously via centralized WLC deployment parameters.
    *   **SSID Asset Name:** `TEST` | **Encryption Passphrase:** `Allah123`
    *   **Centralized Controller Credentials:** User: `admin` | Pass: `Allah123`
    *   **Enterprise Wireless Clients:** Laptop-PT DHCP Client 1, Client 2, and Client 3.

#### 2. Advanced Dynamic Multi-Hop Routing (OSPF 1, Area 1 Zone)
The backbone core forms an OSPF point-to-point network distributing path attributes across three routing nodes:
*   **Transit WAN 1 Link (Router 1 to Router 2):** Network `1.0.0.0/8`
    *   **Router 1 Interface (Fa0/0):** `1.1.1.2` (Designated Router - DR)
    *   **Router 2 Interface (Fa0/0):** `1.1.1.1` (Backup Designated Router - BDR)
*   **Transit WAN 2 Link (Router 2 to R3):** Network `2.0.0.0/8`
    *   **Router 2 Interface (Fa0/1):** `2.1.1.1`
    *   **R3 Interface (Fa0/0):** `2.1.1.2` (DR-OTHER)

#### 3. Segmented Office Subnets (Router-on-a-Stick Layer-3 Subinterface Zone)
The downstream site enforces structural department isolation by mapping explicit switch port bindings into target virtual zones on the switch core fabric (`SW1`), multiplexing traffic through an 802.1Q trunk connection back to explicit logical subinterface gateway terminations on **R3**.

*   **VLAN 10: ADMIN1 (Green Security Zone - Strict Port Binding Enforcement)**
    *   **Logical Subnet Space:** `200.1.1.0/24`
    *   **R3 Subinterface Gateway (Fa0/1.10):** `200.1.1.250`
    *   **PC 1 Host IP:** `200.1.1.1` (Bound to Switch Port `Fa0/2`)
    *   **Laptop 1 Host IP:** `200.1.1.2` (Bound to Switch Port `Fa0/3`)
*   **VLAN 20: ADMIN2 (Blue Security Zone - Strict Port Binding Enforcement)**
    *   **Logical Subnet Space:** `3.1.1.0/24`
    *   **R3 Subinterface Gateway (Fa0/1.20):** `3.1.1.100`
    *   **PC-PT Host IP:** `3.1.1.1` (Bound to Switch Port `Fa0/4`)

#### 4. Edge Protection Boundaries (Dynamic NAT Zone)
*   **Purchased Corporate Public IP Pool:** `1.1.1.100`
*   **Mechanism Engine:** Dynamic NAT with Overload (PAT) mapped on the external boundary interface of Router 1 to protect the inner private networks.

---

### 🚀 Key CLI Configuration Manifest

#### 1. Core Wireless Gateway and Dynamic Overload NAT (Router 1)
```text
Router> enable
Router# configure terminal
Router(config)# hostname Router1

! Hardening Private LAN Gateway Bound to Local Server Infrastructure
Router1(config)# interface FastEthernet0/1
Router1(config-if)# ip address 192.168.1.254 255.255.255.0
Router1(config-if)# ip nat inside
Router1(config-if)# no shutdown
Router1(config-if)# exit

! Provisioning the WAN Link to the Routing Core
Router1(config)# interface FastEthernet0/0
Router1(config-if)# ip address 1.1.1.2 255.0.0.0
Router1(config-if)# ip nat outside
Router1(config-if)# no shutdown
Router1(config-if)# exit

! Configuring Dynamic NAT with Overload (PAT) matching network 192.168.1.0 via ACL 1
Router1(config)# access-list 1 permit 192.168.1.0 0.0.0.255
Router1(config)# ip nat pool PURCHASED_IP 1.1.1.100 1.1.1.100 netmask 255.255.255.0
Router1(config)# ip nat inside source list 1 pool PURCHASED_IP overload

! Injecting OSPF Area 1 Routing Parameters
Router1(config)# router ospf 1
Router1(config-router)# network 1.0.0.0 0.255.255.255 area 1
Router1(config-router)# network 192.168.1.0 0.0.0.255 area 1
Router1(config-router)# exit
Router1# write
```

#### 2. Intermediate Backbone Routing Node (Router 2)
```text
Router> enable
Router# configure terminal
Router(config)# hostname Router2

Router2(config)# interface FastEthernet0/0
Router2(config-if)# ip address 1.1.1.1 255.0.0.0
Router2(config-if)# no shutdown
Router2(config-if)# exit

Router2(config)# interface FastEthernet0/1
Router2(config-if)# ip address 2.1.1.1 255.0.0.0
Router2(config-if)# no shutdown
Router2(config-if)# exit

! Activating Link-State OSPF Dynamic Routing Engine
Router2(config)# router ospf 1
Router2(config-router)# network 1.0.0.0 0.255.255.255 area 1
Router2(config-router)# network 2.0.0.0 0.255.255.255 area 1
Router2(config-router)# exit
Router2# write
```

#### 3. Router-on-a-Stick Layer-3 Subinterface Gateway Configuration (R3)
```text
Router> enable
Router# configure terminal
Router(config)# hostname R3

! WAN Facing Interface Configuration Connecting to Router 2
R3(config)# interface FastEthernet0/0
R3(config-if)# ip address 2.1.1.2 255.0.0.0
R3(config-if)# no shutdown
R3(config-if)# exit

! Engineering Router-on-a-Stick Subinterface Mappings for VLAN 10 (ADMIN1)
R3(config)# interface FastEthernet0/1.10
R3(config-subif)# encapsulation dot1Q 10
R3(config-subif)# ip address 200.1.1.250 255.255.255.0
R3(config-subif)# exit

! Engineering Router-on-a-Stick Subinterface Mappings for VLAN 20 (ADMIN2)
R3(config)# interface FastEthernet0/1.20
R3(config-subif)# encapsulation dot1Q 20
R3(config-subif)# ip address 3.1.1.100 255.255.255.0
R3(config-subif)# exit

! Activating Physical Link Trunk Carrier (Explicitly No IP Address Assigned)
R3(config)# interface FastEthernet0/1
R3(config-if)# no ip address
R3(config-if)# no shutdown
R3(config-if)# exit

! Injecting Dynamic Multi-Hop WAN Networks and Office Subnet Schemes into the OSPF Domain
R3(config)# router ospf 1
R3(config-router)# network 2.0.0.0 0.255.255.255 area 1
R3(config-router)# network 200.1.1.0 0.0.0.255 area 1
R3(config-router)# network 3.1.1.0 0.0.0.255 area 1
R3(config-router)# exit
R3# write
```

#### 4. Switching Access Layer Security Hardening & Trunk Enforcement (SW1)
```text
Router> enable
Router# configure terminal
Router(config)# hostname SW1

! Provisioning the Multi-Zone Departmental Database
SW1(config)# vlan 10
SW1(config-vlan)# name ADMIN1
SW1(config-vlan)# vlan 20
SW1(config-vlan)# name ADMIN2
SW1(config-vlan)# exit

! Enforcing IEEE 802.1Q Backbone Trunk Link to R3
SW1(config)# interface FastEthernet0/1
SW1(config-if)# switchport trunk encapsulation dot1q
SW1(config-if)# switchport mode trunk
SW1(config-if)# no shutdown
SW1(config-if)# exit

! Port Binding: Assigning, Optimizing, and Hardening Access Link for Blue Zone (VLAN 20)
SW1(config)# interface FastEthernet0/4
SW1(config-if)# description Link_to_ADMIN2_PC
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 20
SW1(config-if)# spanning-tree portfast
SW1(config-if)# exit

! Port Binding: Mapping, Securing, and Optimizing Green Zone Links (VLAN 10)
SW1(config)# interface range FastEthernet0/2 - 3
SW1(config-if-range)# description Links_to_ADMIN1_Hosts
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
SW1(config-if-range)# spanning-tree portfast
SW1(config-if-range)# switchport port-security
SW1(config-if-range)# switchport port-security maximum 1
SW1(config-if-range)# switchport port-security violation shutdown
SW1(config-if-range)# exit
SW1# write
```

---

### 🔍 Verification & Diagnostics

#### 1. Full End-to-End Enterprise Convergence Verification
Complete reachability across separate network boundaries and transit providers was successfully audited via execution tracking on wireless hosts:
*   **Wireless to Green Zone Inter-VLAN Transit:** ICMP diagnostic tests executed from **Laptop-PT DHCP Client 1** targeting ADMIN1 Host PC 1 (`200.1.1.1`) returned a status of **Successful**.
*   **Wireless to Blue Zone Inter-VLAN Transit:** ICMP diagnostic tests executed from **Laptop-PT DHCP Client 1** targeting ADMIN2 Host PC-PT (`3.1.1.1`) returned a status of **Successful**.

Both milestones verify complete network infrastructure convergence, functional routing paths, and successful translation across security borders.

#### 2. Dynamic NAT Profile Validation
Translation state behavior logs were verified on `Router1` using `show ip nat translations`. Local private addresses mapping outbound through the internal networks were successfully observed obfuscating behind the public `1.1.1.100` public address assets.

#### 3. R3 Interface Routing Subinterface Operational Check
Logical subinterface configurations mapping VLAN traffic back onto the router core were monitored using the operational command `show ip interface brief` on `R3`. The output registries successfully logged interfaces `FastEthernet0/1.10` and `FastEthernet0/1.20` running in an active `up / up` state status profile.

#### 4. OSPF Database and Adjacency Inspections
Neighborhood convergence states were verified using `show ip ospf neighbor` across the backbone:
