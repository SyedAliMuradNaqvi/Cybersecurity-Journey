# 📝 Lab 07: Multi-Area OSPF Dynamic Routing Configuration

![Network Topology Diagram](./topology.png)

### 🎯 Objective
To implement an advanced dynamic hierarchical routing architecture across a three-router backbone using **Multi-Area Open Shortest Path First (OSPF)** protocol. By isolating the central local subnet into the backbone area (**Area 0**) and grouping the surrounding networks into distinct non-backbone areas (**Area 1** and **Area 2**), this configuration optimizes link-state database management, isolates routing updates, and establishes seamless inter-area communication across all structural domains.

### 🌐 Network Topology & Addressing Schematic
The network layout connects three 2811 series routers across point-to-point transit networks, with localized subnets partitioned into distinct hierarchical areas.

*   **OSPF Area 1 (Area 1):**
    *   **Network 1 (LAN 1):** `100.0.0.0` (Subnet Mask: `255.0.0.0`)
        *   **Laptop0 IP:** `100.1.1.2` | **R1 Gateway:** `100.1.1.1`
    *   **Network 2 (Transit WAN):** `1.0.0.0` (Subnet Mask: `255.0.0.0`)
        *   **R1 Interface:** `1.1.1.1` | **R2 Interface:** `1.1.1.2`
*   **OSPF Area 0 (Backbone Area):**
    *   **Network 3 (LAN 2):** `150.1.0.0` (Subnet Mask: `255.255.0.0`)
        *   **Laptop1 IP:** `150.1.1.2` | **R2 Gateway:** `150.1.1.1`
*   **OSPF Area 2 (Area 2):**
    *   **Network 4 (Transit WAN):** `2.0.0.0` (Subnet Mask: `255.0.0.0`)
        *   **R2 Interface:** `2.1.1.1` | **R3 Interface:** `2.1.1.2`
    *   **Network 5 (LAN 3):** `200.1.1.0` (Subnet Mask: `255.255.255.0`)
        *   **Laptop2 IP:** `200.1.1.2` | **R3 Gateway:** `200.1.1.1`

---

### 🚀 Key CLI Configurations (OSPF Process 1, Multi-Area)
Using the `router ospf 1` process, interfaces are assigned to their respective OSPF areas using wildcard masks. Router R2 acts as the central hub, defining the Area 0 backbone boundary.

#### 1. R1 Configurations (Pure Area 1 Internal Router)
```text
Router> enable
Router# configure terminal
Router(config)# hostname R1

! OSPF Multi-Area Configuration
R1(config)# router ospf 1
R1(config-router)# network 100.0.0.0 0.255.255.255 area 1
R1(config-router)# network 1.0.0.0 0.255.255.255 area 1
R1(config-router)# exit
R1# write
```

#### 2. R2 Configurations (Area Border Router - ABR)
```text
Router> enable
Router# configure terminal
Router(config)# hostname R2

! OSPF Multi-Area Configuration
R2(config)# router ospf 1
R2(config-router)# network 1.0.0.0 0.255.255.255 area 1
R2(config-router)# network 150.1.0.0 0.0.255.255 area 0
R2(config-router)# network 2.0.0.0 0.255.255.255 area 2
R2(config-router)# exit
R2# write
```

#### 3. R3 Configurations (Pure Area 2 Internal Router)
```text
Router> enable
Router# configure terminal
Router(config)# hostname R3

! OSPF Multi-Area Configuration
R3(config)# router ospf 1
R3(config-router)# network 2.0.0.0 0.255.255.255 area 2
R3(config-router)# network 200.1.1.0 0.0.0.255 area 2
R3(config-router)# exit
R3# write
```

---

### 🔍 Verification & Diagnostics

#### 1. OSPF Neighbor Validation
Adjacencies and operational states were verified by running the `show ip ospf neighbor` command across all routers. Neighbor status verification confirms that stable peer connections are completely formed over the transit connections.

#### 2. Area Border Router (ABR) Verification
The exact dynamic area hierarchy boundaries were verified using the `show ip ospf` operational command. Running this diagnostic command on **R2** explicitly proves its role as an Area Border Router (ABR) tying together the Area 0 backbone with non-backbone areas 1 and 2.

#### 3. Routing Table Analysis
The routing informational base was examined using the `show ip route` command. Remote routes learned from different OSPF areas are successfully injected into the infrastructure tables, designated explicitly by the Inter-Area **`O IA`** prefix code, while paths within the same area are shown with the standard **`O`** prefix.

#### 4. End-to-End Connectivity
Complete hierarchical reachability was confirmed by executing ICMP diagnostic tests across all operational boundaries:
*   Successful pings from **Laptop0 (Area 1)** to **Laptop1 (Area 0)** (`150.1.1.2`)
*   Successful pings from **Laptop0 (Area 1)** to **Laptop2 (Area 2)** (`200.1.1.2`)

All ICMP tracking verification sessions completed with **0% packet loss**, proving optimal structural convergence of the Multi-Area OSPF architecture.
