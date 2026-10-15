# 📝 Lab 12: Layer-2 Broadcast Isolation via VLAN Segmentation and PortFast Optimization

![Default VLAN 1 Communication Phase](./topology1.png)

### 🎯 Objective
To engineer logical network segmentation and optimize access layer port behavior using **Virtual Local Area Networks (VLANs)** and **Cisco Spanning Tree Protocol (STP) PortFast**. This laboratory demonstrates how isolating default broadcast domains restricts lateral communication vulnerabilities, while using PortFast to bypass traditional STP listening/learning states ensures immediate edge device initialization.

### 🌐 Network Topology & Addressing Schematic
The layout utilizes a Cisco 3560 Multilayer Switch (`SW1`) coordinating access links for two endpoint workstations over a shared Class A address space.

*   **Subnet Allocation Array:** `1.0.0.0/8` (Subnet Mask: `255.0.0.0`)
    *   **PC-PT (Left) IP:** `1.1.1.1`
    *   **PC-PT (Right) IP:** `1.1.1.2`
*   **Switch Fabric Interconnects (`SW1`):**
    *   **Interface FastEthernet0/1:** Bound to PC-PT (`1.1.1.1`)
    *   **Interface FastEthernet0/2:** Bound to PC-PT (`1.1.1.2`)

---

### 🚀 Key CLI Configurations

#### 1. Baseline Initialization & Access Port Enforcement
The switch hostname was defined as `SW1` and the active host interfaces were explicitly forced into access mode, locking down administrative parameters.

```text
Router> enable
Router# configure terminal
Router(config)# hostname SW1

! Hardening Interface Operational Modes
SW1(config)# interface FastEthernet0/1
SW1(config-if)# switchport mode access
SW1(config-if)# exit

SW1(config)# interface FastEthernet0/2
SW1(config-if)# switchport mode access
SW1(config-if)# exit
```
*(Note: At this phase, both endpoints naturally communicate over native **VLAN 1** as verified in the first tracking module).*

![VLAN Logical Isolation Phase](./topology2.png)

#### 2. Logical Network Segmentation (Isolating PC-PT 1.1.1.2 via VLAN 2)
To break the shared broadcast link and demonstrate layer-2 security boundaries, a custom broadcast domain (**VLAN 2**) was created. Interface `FastEthernet0/2` was then stripped from native assignment and bound explicitly to the new logical domain.

```text
! Instantiating Logical Broadcast Domain 2
SW1(config)# vlan 2
SW1(config-vlan)# name Security_Isolated
SW1(config-vlan)# exit

! Reassigning Interface Mapping Properties
SW1(config)# interface FastEthernet0/2
SW1(config-if)# switchport access vlan 2
SW1(config-if)# exit
```

![Unified VLAN 2 Domain Grouping Phase](./topology3.png)

#### 3. Restoring Secure Domain Communication & PortFast Deployment
To establish a secure, non-native broadcast grouping, the first PC-PT (`1.1.1.1`) was migrated into **VLAN 2**. Additionally, the STP **PortFast** feature was enabled on the access port to bypass the 30-second Spanning Tree delays, facilitating instantaneous convergence.

```text
! Migrating PC-PT (1.1.1.1) into VLAN 2 Grouping
SW1(config)# interface FastEthernet0/1
SW1(config-if)# switchport access vlan 2
SW1(config-if)# exit

! Optimizing Edge Forwarding States via PortFast Tuning
SW1(config)# interface FastEthernet0/2
SW1(config-if)# spanning-tree portfast
SW1(config-if)# exit
SW1# write
```

---

### 🔍 Verification & Diagnostics

#### 1. Phase 1: Native Verification (Topology 1 Result)
With both access interfaces resting inside default native OUI boundaries (`VLAN 1`), an ICMP lookup query launched from PC-PT (`1.1.1.1`) to PC-PT (`1.1.1.2`) generated a status of **Successful**.

#### 2. Phase 2: Inter-VLAN Isolation Verification (Topology 2 Result)
Once the second PC-PT (`1.1.1.2`) was isolated inside `VLAN 2`, layer-2 communication was severed. ICMP lookup attempts between `1.1.1.1` and `1.1.1.2` generated a status of **Failed**, verifying effective data link layer partitioning.

#### 3. Phase 3: Converged Domain & Topology Convergence Verification (Topology 3 Result)
*   **VLAN Alignment Ping:** Moving the first PC-PT (`1.1.1.1`) into `VLAN 2` aligned the broadcast domain, restoring ICMP lookups between endpoints with a status of **Successful**.
*   **PortFast Execution Test:** To test forwarding response times, the link cable for interface `Fa0/2` connected to the second PC-PT was disconnected and re-inserted. The port bypassed the amber listening/learning states, immediately turning green and achieving an instantaneous data-forwarding state.
