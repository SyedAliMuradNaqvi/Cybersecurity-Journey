# 📝 Lab 06: Single-Area OSPF Dynamic Routing Configuration

![Network Topology Diagram](./topology.png)

### 🎯 Objective
To implement an enterprise-grade dynamic routing architecture across a three-router backbone using the **Open Shortest Path First (OSPF)** protocol. By configuring OSPF Process ID 1 within a single area (Area 1), the routers automatically establish neighborhood relationships, exchange link-state database mappings, and discover path choices to facilitate end-to-end communication across all interconnected networks.

### 🌐 Network Topology & Addressing Schematic
The network connects three 2811 series routers across point-to-point transit networks, with localized subnets distributed at each network node.

*   **Network 1 (LAN 1):** `100.0.0.0` (Subnet Mask: `255.0.0.0`)
    *   **Laptop0 IP:** `100.1.1.2` | **R1 Gateway:** `100.1.1.1`
*   **Network 2 (Transit WAN):** `1.0.0.0` (Subnet Mask: `255.0.0.0`)
    *   **R1 Interface:** `1.1.1.1` | **R2 Interface:** `1.1.1.2`
*   **Network 3 (LAN 2):** `150.1.0.0` (Subnet Mask: `255.255.0.0`)
    *   **Laptop1 IP:** `150.1.1.2` | **R2 Gateway:** `150.1.1.1`
*   **Network 4 (Transit WAN):** `2.0.0.0` (Subnet Mask: `255.0.0.0`)
    *   **R2 Interface:** `2.1.1.1` | **R3 Interface:** `2.1.1.2`
*   **Network 5 (LAN 3):** `200.1.1.0` (Subnet Mask: `255.255.255.0`)
    *   **Laptop2 IP:** `200.1.1.2` | **R3 Gateway:** `200.1.1.1`

---

### 🚀 Key CLI Configurations (OSPF Process 1, Area 1)
Using the basic `router ospf 1` and `network` statement structures matching standard classful subnet shapes, each router is configured to advertise its directly connected networks inside Area 1.

#### 1. R1 Configurations
```text
Router> enable
Router# configure terminal
Router(config)# hostname R1

! OSPF Dynamic Routing Configuration
R1(config)# router ospf 1
R1(config-router)# network 100.0.0.0 0.255.255.255 area 1
R1(config-router)# network 1.0.0.0 0.255.255.255 area 1
R1(config-router)# exit
R1# write
```

#### 2. R2 Configurations
```text
Router> enable
Router# configure terminal
Router(config)# hostname R2

! OSPF Dynamic Routing Configuration
R2(config)# router ospf 1
R2(config-router)# network 1.0.0.0 0.255.255.255 area 1
R2(config-router)# network 150.1.0.0 0.0.255.255 area 1
R2(config-router)# network 2.0.0.0 0.255.255.255 area 1
R2(config-router)# exit
R2# write
```

#### 3. R3 Configurations
```text
Router> enable
Router# configure terminal
Router(config)# hostname R3

! OSPF Dynamic Routing Configuration
R3(config)# router ospf 1
R3(config-router)# network 2.0.0.0 0.255.255.255 area 1
R3(config-router)# network 200.1.1.0 0.0.0.255 area 1
R3(config-router)# exit
R3# write
```

---

### 🔍 Verification & Diagnostics

#### 1. OSPF Neighbor Validation
Adjacencies and state tracking were verified by running the `show ip ospf neighbor` command on the routers. The output confirms that routers successfully discovered their adjacent peers over the point-to-point links and advanced to full neighbor status.

#### 2. Routing Table Analysis
The routing informational base was examined using the `show ip route` command. Remote paths learned dynamically via OSPF were successfully injected into the infrastructure tables, designated explicitly by the **`O`** prefix code.

#### 3. End-to-End Connectivity
Complete structural reachability was confirmed by executing ICMP diagnostic tests across the backbone:
*   Successful pings from **Laptop0** (`100.1.1.2`) to **Laptop1** (`150.1.1.2`)
*   Successful pings from **Laptop0** (`100.1.1.2`) to **Laptop2** (`200.1.1.2`)

All ICMP tracking verification sessions completed with **0% packet loss**, proving optimal convergence of the single-area OSPF domain.
