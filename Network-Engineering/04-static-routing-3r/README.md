# 📍 Lab 04: Advanced Static Routing with Three Routers

![Network Topology Diagram](./topology.png)

### 🎯 Objective
To implement multi-hop IPv4 static routing across a complex backbone architecture consisting of three interconnected routers, establishing flawless end-to-end communication between three distinct local area networks (LANs).

### 📐 Network Topology & Addressing Schematic
The topology connects three 2811 series routers across point-to-point transit networks, with localized subnets distributed at each network node.

*   **Network 1 (LAN 1 - Class B):** `150.1.0.0` (Subnet Mask: `255.255.0.0`)
    *   **Laptop-1 IP:** `150.1.1.2`
    *   **R1 Gateway Interface:** `150.1.1.1`
*   **Network 2 (Transit WAN - Class A):** `1.0.0.0` (Subnet Mask: `255.0.0.0`)
    *   **R1 Interface:** `1.1.1.1`
    *   **R2 Interface:** `1.1.1.2`
*   **Network 3 (LAN 2 - Class A):** `100.0.0.0` (Subnet Mask: `255.0.0.0`)
    *   **PC-1 IP:** `100.1.1.2`
    *   **R2 Gateway Interface:** `100.1.1.1`
*   **Network 4 (Transit WAN - Class A):** `2.0.0.0` (Subnet Mask: `255.0.0.0`)
    *   **R2 Interface:** `2.1.1.1`
    *   **R3 Interface:** `2.1.1.2`
*   **Network 5 (LAN 3 - Class C):** `200.1.1.0` (Subnet Mask: `255.255.255.0`)
    *   **Laptop-2 IP:** `200.1.1.2`
    *   **R3 Gateway Interface:** `200.1.1.1`

---

### 💻 Key CLI Configurations

#### 1. R1 Configurations
```text
Router> enable
Router# configure terminal
Router(config)# hostname R1

! IP Address Allocations
R1(config)# interface FastEthernet0/0
R1(config-if)# ip address 150.1.1.1 255.255.0.0
R1(config-if)# no shutdown
R1(config-if)# exit

R1(config)# interface FastEthernet0/1
R1(config-if)# ip address 1.1.1.1 255.0.0.0
R1(config-if)# no shutdown
R1(config-if)# exit

! Static Route Mapping (Pointing to R2's entry interface)
R1(config)# ip route 100.0.0.0 255.0.0.0 1.1.1.2
R1(config)# ip route 2.0.0.0 255.0.0.0 1.1.1.2
R1(config)# ip route 200.1.1.0 255.255.255.0 1.1.1.2
R1(config)# exit
R1# write
```

#### 2. R2 Configurations
```text
Router> enable
Router# configure terminal
Router(config)# hostname R2

! IP Address Allocations
R2(config)# interface FastEthernet0/0
R2(config-if)# ip address 1.1.1.2 255.0.0.0
R2(config-if)# no shutdown
R2(config-if)# exit

R2(config)# interface FastEthernet0/1
R2(config-if)# ip address 100.1.1.1 255.0.0.0
R2(config-if)# no shutdown
R2(config-if)# exit

R2(config)# interface FastEthernet1/0
R2(config-if)# ip address 2.1.1.1 255.0.0.0
R2(config-if)# no shutdown
R2(config-if)# exit

! Static Route Mapping
R2(config)# ip route 150.1.0.0 255.255.0.0 1.1.1.1
R2(config)# ip route 200.1.1.0 255.255.255.0 2.1.1.2
R2(config)# exit
R2# write
```

#### 3. R3 Configurations
```text
Router> enable
Router# configure terminal
Router(config)# hostname R3

! IP Address Allocations
R3(config)# interface FastEthernet0/0
R3(config-if)# ip address 2.1.1.2 255.0.0.0
R3(config-if)# no shutdown
R3(config-if)# exit

R3(config)# interface FastEthernet0/1
R3(config-if)# ip address 200.1.1.1 255.255.255.0
R3(config-if)# no shutdown
R3(config-if)# exit

! Static Route Mapping (Pointing to R2's exit interface)
R3(config)# ip route 100.0.0.0 255.0.0.0 2.1.1.1
R3(config)# ip route 1.0.0.0 255.0.0.0 2.1.1.1
R3(config)# ip route 150.1.0.0 255.255.0.0 2.1.1.1
R3(config)# exit
R3# write
```

---

### 🔬 Verification & Diagnostics
*   **Routing Information Base (RIB):** Checked via `show ip route` across R1, R2, and R3 to guarantee static path tracking entries exist for all five logical network domains.
*   **Multi-Hop Ping Verification:** Executed ICMP pings from Laptop-1 (`150.1.1.2`) passing across multiple transit router interfaces over to PC-1 (`100.1.1.2`) and Laptop-2 (`200.1.1.2`), achieving a **0% packet loss** verification status.
