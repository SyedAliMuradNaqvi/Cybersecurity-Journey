# 🇨🇳 Lab 20: Cross-Vendor Command Translation and Infrastructure Navigation via Huawei VRP

## 📝 Lab Description
This laboratory exercise documents the deployment of enterprise routing infrastructures within the Huawei eNSP (Enterprise Network Simulation Platform) ecosystem. To establish cross-vendor network engineering fluency, a two-router topology was sequentially configured using three distinct routing methodologies: Manual Static Routing, RIP Dynamic Routing, and Single-Area OSPF link-state routing.

From a defensive infrastructure and security engineering perspective, mastering different vendor platforms prevents vendor lock-in and prepares security analysts to audit and secure heterogeneous network environments where Cisco IOS and Huawei VRP platforms coexist.

---

## 🏗️ Network Topology & Architecture Matrix

The infrastructure consists of two Huawei AR series routers (R1 and R2) bridging local endpoint segments over a point-to-point transit link:

| Device Name | Interface | IP Address / Subnet | Connected Zone Network Purpose |
| :--- | :--- | :--- | :--- |
| **R1** | Ethernet 0/0/0 | `150.1.1.1/16` | Local LAN Segment (PC1 Gateway) |
| | Ethernet 0/0/1 | `1.1.1.1/8` | Transit Network Link to R2 |
| **R2** | Ethernet 0/0/0 | `1.1.1.2/8` | Transit Network Link from R1 |
| | Ethernet 0/0/1 | `200.1.1.1/24` | Local LAN Segment (PC2 Gateway) |

---

## 💻 Configuration CLI Blueprint & Routing Cases

Unlike Cisco IOS, Huawei VRP uses unique terminal paradigms. Key translation mechanics utilized include entering configuration mode via `system-view` (instead of `configure terminal`) and initializing interface linkages using the explicit `ip address` command directly.

### Step 1: Interface IP Provisioning

#### 🔹 Router 1 (R1)
```huawei
<Huawei> system-view
[Huawei] sysname R1
[R1] interface Ethernet 0/0/0
[R1-Ethernet0/0/0] ip address 150.1.1.1 255.255.0.0
[R1-Ethernet0/0/0] quit
[R1] interface Ethernet 0/0/1
[R1-Ethernet0/0/1] ip address 1.1.1.1 255.0.0.0
[R1-Ethernet0/0/1] quit
```

#### 🔹 Router 2 (R2)
```huawei
<Huawei> system-view
[Huawei] sysname R2
[R2] interface Ethernet 0/0/0
[R2-Ethernet0/0/0] ip address 1.1.1.2 255.0.0.0
[R2-Ethernet0/0/0] quit
[R2] interface Ethernet 0/0/1
[R2-Ethernet0/0/1] ip address 200.1.1.1 255.255.255.0
[R2-Ethernet0/0/1] quit
```

---

### Step 2: Routing Protocol Engineering Implementations

The network path lookups were evaluated through three distinct routing methods to test cross-network data conveyance:

#### 🛣️ Case 01: Static Routing
Manual next-hop definitions injected directly into the routing engine to reach remote segments.

![Case 01 Topology: Static Routing](./topology1.png)

```huawei
# On R1: Map path to PC2 network via R2 interface
[R1] ip route-static 200.1.1.0 255.255.255.0 1.1.1.2

# On R2: Map path to PC1 network via R1 interface
[R2] ip route-static 150.1.0.0 255.255.0.0 1.1.1.1
```

#### 🔄 Case 02: RIP 1 Dynamic Routing
Autonomous network propagation configured via distance-vector interior gateway controls. Major classful networks (`1.0.0.0/8`, `150.1.0.0/16`, and `200.1.1.0/24`) were advertised to enable convergence lookup tables.

![Case 02 Topology: RIP 1 Routing](./topology2.png)

```huawei
# On R1: Initialize RIP process and advertise classful network scopes
[R1] rip 1
[R1-rip-1] network 150.1.0.0
[R1-rip-1] network 1.0.0.0

# On R2: Initialize RIP process and advertise classful network scopes
[R2] rip 1
[R2-rip-1] network 200.1.1.0
[R2-rip-1] network 1.0.0.0
```

#### ⚡ Case 03: OSPF 1 Area 1 Routing
Link-state protocol topology map generation engineered under strict hierarchical boundaries. Precise subnets were matched using wildcard masking variables to establish precise link associations.

![Case 03 Topology: OSPF 1 Area 1 Routing](./topology3.png)

```huawei
# On R1: Instantiate OSPF Process 1 under Area 1
[R1] ospf 1
[R1-ospf-1] area 1
[R1-ospf-1-area-0.0.0.1] network 150.1.0.0 0.0.255.255
[R1-ospf-1-area-0.0.0.1] network 1.0.0.0 0.255.255.255

# On R2: Instantiate OSPF Process 1 under Area 1
[R2] ospf 1
[R2-ospf-1] area 1
[R2-ospf-1-area-0.0.0.1] network 200.1.1.0 0.0.0.255
[R2-ospf-1-area-0.0.0.1] network 1.0.0.0 0.255.255.255
```

---

## 🛡️ Verification & Diagnostics Auditing

To validate protocol stability and confirm appropriate address mappings across the VRP framework, the following operational commands were executed:

*   `display ip routing-table` — Analyzes the active forwarding entries (Proto columns indicate `Static`, `RIP`, or `OSPF` based on the active test state).
*   `display ip interface brief` — Verifies physical state layers (`up/up`) and bound IP networks.

### 📈 Verified Success Metrics
End-to-end multi-subnet connectivity was comprehensively validated via terminal ping commands from PC1 (`150.1.1.2`) targeting PC2 (`200.1.1.2`), yielding **100% data transmission metrics** across all three deployment test matrices:
1.  **Static Routing Mode:** 5 packets transmitted, 5 packets received (0.00% packet loss).
2.  **RIP 1 Mode:** 5 packets transmitted, 5 packets received (0.00% packet loss).
3.  **OSPF 1 Area 1 Mode:** Initial packet drop due to target ARP entry resolution lookup; subsequent sequences achieved complete convergence tracking (20.00% initial drop transitioning to steady-state confirmation).
