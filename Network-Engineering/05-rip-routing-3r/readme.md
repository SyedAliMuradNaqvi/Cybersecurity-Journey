# 📝 Lab 05: Dynamic Routing Configuration using RIP

![Network Topology Diagram](./topology.png)

### 🎯 Objective
To implement dynamic routing across a three-router backbone architecture using the **Routing Information Protocol (RIP)**. This setup allows routers to automatically discover networks and establish seamless end-to-end communication between all local area networks (LANs).

### 🌐 Network Topology & Addressing Schematic
The network consists of three 2811 series routers connecting three distinct LAN subnets across point-to-point transit links.

*   **Network 1 (LAN 1):** `150.1.0.0` (Subnet Mask: `255.255.0.0`)
    *   **Laptop-1 IP:** `150.1.1.2` | **R1 Gateway:** `150.1.1.1`
*   **Network 2 (Transit WAN):** `1.0.0.0` (Subnet Mask: `255.0.0.0`)
    *   **R1 Interface:** `1.1.1.1` | **R2 Interface:** `1.1.1.2`
*   **Network 3 (LAN 2):** `100.0.0.0` (Subnet Mask: `255.0.0.0`)
    *   **PC-1 IP:** `100.1.1.2` | **R2 Gateway:** `100.1.1.1`
*   **Network 4 (Transit WAN):** `2.0.0.0` (Subnet Mask: `255.0.0.0`)
    *   **R2 Interface:** `2.1.1.1` | **R3 Interface:** `2.1.1.2`
*   **Network 5 (LAN 3):** `200.1.1.0` (Subnet Mask: `255.255.255.0`)
    *   **Laptop-2 IP:** `200.1.1.2` | **R3 Gateway:** `200.1.1.1`

---

### 🚀 Key CLI Configurations (RIP Protocol)
Using the basic `router rip` and `network` commands, each router is told to advertise only its **directly connected** network IDs.

#### 1. R1 Configurations
```text
Router> enable
Router# configure terminal
Router(config)# hostname R1

! RIP Dynamic Routing Configuration
R1(config)# router rip
R1(config-router)# network 150.1.0.0
R1(config-router)# network 1.0.0.0
R1(config-router)# exit
R1# write
```

#### 2. R2 Configurations
```text
Router> enable
Router# configure terminal
Router(config)# hostname R2

! RIP Dynamic Routing Configuration
R2(config)# router rip
R2(config-router)# network 1.0.0.0
R2(config-router)# network 100.0.0.0
R2(config-router)# network 2.0.0.0
R2(config-router)# exit
R2# write
```

#### 3. R3 Configurations
```text
Router> enable
Router# configure terminal
Router(config)# hostname R3

! RIP Dynamic Routing Configuration
R3(config)# router rip
R3(config-router)# network 2.0.0.0
R3(config-router)# network 200.1.1.0
R3(config-router)# exit
R3# write
```

---

### 🔍 Verification & Diagnostics

#### 1. Routing Table Analysis
The functionality of the configuration was validated by running the `show ip route` command on the routers. The tables successfully populated with remote routes dynamically discovered via RIP, denoted by the **`R`** prefix code in the routing informational base.

#### 2. End-to-End Connectivity
Full reachability was verified via ICMP testing:
*   Successful pings executed from **Laptop-1** to **PC-1** (`100.1.1.2`)
*   Successful pings executed from **Laptop-1** to **Laptop-2** (`200.1.1.2`)

All diagnostic tests confirmed **0% packet loss**, proving that dynamic multi-hop routing paths are operational across the architecture.
