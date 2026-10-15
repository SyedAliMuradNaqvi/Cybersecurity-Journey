# 📝 Lab 16: Layer-2 Loop Mitigation, Rapid STP (RSTP) Convergence, and Spanning Tree Path Engineering

![Default Spanning Tree Topology - SW1 Elected as Root Bridge](./topology1.png)

### 🎯 Objective
To eliminate layer-2 switching loops, accelerate topology convergence, and execute precise path engineering using **Rapid Spanning Tree Protocol (RSTP - IEEE 802.1w)**. This laboratory demonstrates how to configure parallel redundant trunk links between two Cisco 3560 Multilayer Switches (`SW1` and `SW2`), transition the environment from legacy STP to Rapid STP, observe default Spanning Tree behaviors, and systematically manipulate path selection by explicitly tuning **Bridge Priorities**, **Port Priorities**, and **Interface Path Costs**.

### 🌐 Network Topology & Addressing Schematic
The infrastructure establishes a redundant Layer-2 link fabric by connecting two parallel crossover cables between identical FastEthernet access ports on the switches.

*   **Switch 1 Hardware Profile (`SW1`):** Core Multilayer Switch 
*   **Switch 2 Hardware Profile (`SW2`):** Core Multilayer Switch
*   **Redundant Interconnect Link Fabric:**
    *   **Link Alpha:** Connected via interface `FastEthernet0/1` on both sides.
    *   **Link Beta:** Connected via interface `FastEthernet0/2` on both sides.

---

### 🚀 Key CLI Configuration Manifest

#### 1. Baseline Interface Hardening, Trunk Configuration, and Rapid-STP Activation
To establish a secure and predictable Layer-2 topology, all switch ports on both devices were initially shut down to clear volatile CAM/MAC table registers. Both parallel interfaces were then configured as explicit IEEE 802.1Q trunk links, and the Spanning Tree engine was modernized by migrating from traditional PVST to Rapid-PVST.

**On Switch 1 (`SW1`):**
```text
Router> enable
Router# configure terminal
Router(config)# hostname SW1

! Purging Active Link States and Initializing Interface States
SW1(config)# interface range FastEthernet0/1 - 24
SW1(config-if-range)# shutdown
SW1(config-if-range)# exit
SW1(config)# interface range GigabitEthernet0/1 - 2
SW1(config-if-range)# shutdown
SW1(config-if-range)# exit

! Configuring Core Trunk Links
SW1(config)# interface range FastEthernet0/1 - 2
SW1(config-if-range)# switchport trunk encapsulation dot1q
SW1(config-if-range)# switchport mode trunk
SW1(config-if-range)# no shutdown
SW1(config-if-range)# exit

! Upgrading Layer-2 Spanning Tree Mode to Rapid STP
SW1(config)# spanning-tree mode rapid-pvst
SW1(config)# exit
SW1# write
```

**On Switch 2 (`SW2`):**
```text
Router> enable
Router# configure terminal
Router(config)# hostname SW2

! Purging Active Link States and Initializing Interface States
SW2(config)# interface range FastEthernet0/1 - 24
SW2(config-if-range)# shutdown
SW2(config-if-range)# exit
SW2(config)# interface range GigabitEthernet0/1 - 2
SW2(config-if-range)# shutdown
SW2(config-if-range)# exit

! Configuring Core Trunk Links
SW2(config)# interface range FastEthernet0/1 - 2
SW2(config-if-range)# switchport trunk encapsulation dot1q
SW2(config-if-range)# switchport mode trunk
SW2(config-if-range)# no shutdown
SW2(config-if-range)# exit

! Upgrading Layer-2 Spanning Tree Mode to Rapid STP
SW2(config)# spanning-tree mode rapid-pvst
SW2(config)# exit
SW2# write
```

![Modified Spanning Tree Topology - Advanced Path Engineering Enforced](./topology2.png)

#### 2. Advanced Path Engineering & Root Tuning Sequence
To demonstrate deterministic path manipulation, the topology parameters were adjusted on both sides of the fabric. `SW2` was designated as the Root Bridge by setting its priority to **28672**. Next, its sender port priority on `Fa0/1` was dropped to **16** to dictate downstream tie-breaking, while `Fa0/2` remained at its default weight of **128**. Finally, on the non-root bridge (`SW1`), the interface cost of `Fa0/2` was dropped to **15** to manually force path convergence.

**On Switch 2 (`SW2` - Tuning Root and Sender Metrics):**
```text
! Hardcoding SW2 as the Primary Root Bridge
SW2(config)# spanning-tree vlan 1 priority 28672

! Engineering Sender Port Priority on Designated Port FastEthernet0/1
SW2(config)# interface FastEthernet0/1
SW2(config-if)# spanning-tree vlan 1 port-priority 16
SW2(config-if)# exit

! Note: FastEthernet0/2 remains at its default Port-Priority metric of 128
SW2# write
```

**On Switch 1 (`SW1` - Tuning Receiver Cost Metrics):**
```text
! Engineering Path Cost on FastEthernet0/2 to Manipulate Root Port Selection
SW1(config)# interface FastEthernet0/2
SW1(config-if)# spanning-tree vlan 1 cost 15
SW1(config-if)# exit
SW1# write
```

---

### 🔍 Verification & Diagnostics

#### 1. Stage 1: Default Spanning Tree Analysis (Topology 1 Result)
Before applying manual priority modifications, both switches utilized identical default bridge priorities (`32768`). The loop-prevention election results were broken strictly by the lowest system hardware MAC address:
*   **`SW1` (Elected Root Bridge):** Both ports (`Fa0/1` and `Fa0/2`) transitioned into a green forwarding state as **Designated Ports (DP)**.
*   **`SW2` (Non-Root Bridge):** Interface `Fa0/1` was elected as the primary **Root Port (RP)** in a green forwarding state. To prevent a catastrophic switching loop, interface `Fa0/2` was automatically blocked and placed into an orange **Altn/Blk (Alternate Blocking)** state.

#### 2. Stage 2: Priority & Cost-Tuned Spanning Tree Analysis (Topology 2 Result)
Following manual path engineering and the execution of Rapid STP convergence algorithms, the network loop architecture inverted to mirror the specific security and path constraints:
*   **`SW2` (Newly Elected Root Bridge):** Successfully assumed the Root Bridge role due to its custom bridge priority profile of **28672**. Both of its trunk ports (`Fa0/1` and `Fa0/2`) converted into green forwarding **Designated Ports (DP)**, with `Fa0/1` running an engineered sender port priority of **16**.
*   **`SW1` (Non-Root Bridge Port Roles):** Because the interface cost of `Fa0/2` on `SW1` was manually driven down to **15** (which is lower than the default FastEthernet cost of 19), it became the lowest-cost path to the Root Bridge. Consequently, interface **`Fa0/2` was successfully elected as the Root Port (RP)** and turned green. Interface **`Fa0/1` was forced into an Altn/Blk (Alternate Blocking) state**, turning orange and blocking the loop.

#### 3. Rapid STP Protocol and Role Audits
The active protocol convergence engine was audited using `show spanning-tree vlan 1` on both platforms. The console outputs successfully confirmed that the Spanning Tree flavor was operating under **RSTP** metrics instead of standard Spanning Tree, while explicitly validating the customized cost (15) and port priority (16) states.
