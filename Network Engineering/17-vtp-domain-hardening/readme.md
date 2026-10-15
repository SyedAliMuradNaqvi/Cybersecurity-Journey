# 📝 Lab 17: Centralized VLAN Orchestration and Infrastructure Hardening via VLAN Trunking Protocol (VTP)

![VTP Case 1: Default Server-to-Server Propagation Mode](./topology1.png)

### 🎯 Objective
To engineer an automated layer-2 database replication infrastructure and enforce administrative operational boundaries using Cisco IOS **VLAN Trunking Protocol (VTP)**. This laboratory demonstrates how to streamline enterprise VLAN provisioning across multiple switch nodes while implementing critical security controls—such as explicit cryptographic VTP domains, MD5 digest password authentication, and Transparent mode boundaries—to protect the local switching fabric from rogue database synchronization and unauthorized deletion attacks.

### 🌐 Network Topology & Addressing Schematic
The layout implements a three-tier switch backbone connected sequentially via parallel crossover interconnect links.

*   **Switch Core Nodes:**
    *   **Switch 1 (`SW1`):** Core Multilayer Switch (Configured as Central SVI Master)
    *   **Switch 2 (`SW2`):** Distribution Multilayer Switch (Evaluated across Server, Client, and Transparent roles)
    *   **Switch 3 (`SW3`):** Access Layer Switch (Configured as End-Device Termination Node)
*   **Trunk Interconnect Fabric Mappings:**
    *   **Backbone Link Alpha:** Interfaces `FastEthernet0/1` tracking between `SW1` and `SW2`.
    *   **Backbone Link Beta:** Interfaces `FastEthernet0/2` tracking between `SW2` and `SW3`.

---

### 🚀 Key CLI Configuration Manifest

#### 1. Baseline Global Hardening, Trunk Provisioning, and VTP Domain Initialization
To prevent unsynchronized database propagation during initialization, all interfaces on all three switch fabrics were administratively shut down. Trunk links were then established, and uniform cryptographic VTP management boundaries were applied globally.

**On Switch 1 (`SW1`):**
```text
Router> enable
Router# configure terminal
Router(config)# hostname SW1

! Purging Active Link States to Reset Volatile CAM Memory Registers
SW1(config)# interface range FastEthernet0/1 - 24
SW1(config-if-range)# shutdown
SW1(config-if-range)# exit
SW1(config)# interface range GigabitEthernet0/1 - 2
SW1(config-if-range)# shutdown
SW1(config-if-range)# exit

! Enforcing Manual IEEE 802.1Q Trunk Link Boundaries
SW1(config)# interface FastEthernet0/1
SW1(config-if)# switchport trunk encapsulation dot1q
SW1(config-if)# switchport mode trunk
SW1(config-if)# no shutdown
SW1(config-if)# exit

! Injecting Cryptographic VTP Domain and Authentication Credentials
SW1(config)# vtp domain CCNA
SW1(config)# vtp password Cisco123
```

**On Switch 2 (`SW2`):**
```text
Router> enable
Router# configure terminal
Router(config)# hostname SW2

! Purging Active Link States
SW2(config)# interface range FastEthernet0/1 - 24
SW2(config-if-range)# shutdown
SW2(config-if-range)# exit
SW2(config)# interface range GigabitEthernet0/1 - 2
SW2(config-if-range)# shutdown
SW2(config-if-range)# exit

! Enforcing Trunk Interconnect Links Symmetrically
SW2(config)# interface range FastEthernet0/1 - 2
SW2(config-if-range)# switchport trunk encapsulation dot1q
SW2(config-if-range)# switchport mode trunk
SW2(config-if-range)# no shutdown
SW2(config-if-range)# exit

! Injecting VTP Security Baseline Parameters
SW2(config)# vtp domain CCNA
SW2(config)# vtp password Cisco123
```

**On Switch 3 (`SW3`):**
```text
Router> enable
Router# configure terminal
Router(config)# hostname SW3

! Purging Active Link States
SW3(config)# interface range FastEthernet0/1 - 24
SW3(config-if-range)# shutdown
SW3(config-if-range)# exit
SW3(config)# interface range GigabitEthernet0/1 - 2
SW3(config-if-range)# shutdown
SW3(config-if-range)# exit

! Enforcing Trunk Link to Upstream SW2 Distribution Interface
SW3(config)# interface FastEthernet0/2
SW3(config-if)# switchport trunk encapsulation dot1q
SW3(config-if)# switchport mode trunk
SW3(config-if)# no shutdown
SW3(config-if)# exit

! Injecting VTP Security Baseline Parameters
SW3(config)# vtp domain CCNA
SW3(config)# vtp password Cisco123
```

---

### 🛡️ Experimental Case Studies & Hardening Scenarios

#### 🎯 Case 1: Default VTP Server Replication Behavior
By default, all Cisco switches initialize in **VTP Server Mode**. To evaluate normal replication properties under authenticated constraints, an initial testing broadcast domain (**VLAN 10**) was instantiated on `SW1`.

```text
SW1(config)# vlan 10
SW1(config-vlan)# exit
```
*   **Result:** Due to matching domain credentials and MD5 verification states, `SW1` automatically bumped its Configuration Revision number. It sent out updates, and **VLAN 10 automatically replicated onto SW2 and SW3**.

![VTP Case 2: Enforcing Client Role Constraints on SW2](./topology2.png)

#### 🎯 Case 2: Enforcing Client Role Constraints (Hardening SW2)
To prove the structural defense layer that keeps engineers from accidentally modifying database files on downstream edge switches, `SW2` was explicitly stripped of its write access by transitioning it into **VTP Client Mode**.

```text
SW2(config)# vtp mode client
```
*   **Write-Access Test Block:** Attempts to provision a new broadcast domain directly on the client console (`SW2(config)# vlan 20`) were instantly blocked by the IOS operating system, returning the error message: `VTP VLAN configuration not allowed when device is in CLIENT mode.`
*   **Replication Sync Test:** When **VLAN 20** was subsequently created on the authorized database authority `SW1`, the revision sequence iterated, and **VLAN 20 successfully synced across the trunk links to both SW2 and SW3**.

```text
SW1(config)# vlan 20
SW1(config-vlan)# exit
```

![VTP Case 3: Enforcing Boundary Isolation via VTP Transparent Mode](./topology3.png)

#### 🎯 Case 3: Enforcing Boundary Isolation via VTP Transparent Mode
To isolate an intermediate node and prevent it from adopting global centralized updates, `SW2` was transitioned into **VTP Transparent Mode**.

```text
SW2(config)# vtp mode transparent
```
*   **Localized Database Autonomy Test:** **VLAN 30** was created locally on `SW2`. Because transparent nodes run an independent local database, the operation succeeded.

```text
SW2(config)# vlan 30
SW2(config-vlan)# exit
```
*   **Propagation Isolation Result:** Running `show vlan brief` across the backbone confirmed that **VLAN 30 remained strictly isolated to SW2**. It did not propagate upstream to `SW1` or downstream to `SW3`. However, `SW2` successfully acted as a neutral relay, passing other updates straight through its trunk links to keep `SW3` updated.

---

### 🔍 Verification & Diagnostics

#### 1. Tracking Database Statistics and Revision Controls
Database integrity counters and operational metrics were verified using the operational command on all nodes:
```text
SW1# show vtp status
```
The resulting diagnostic matrices confirmed successful security alignment:
*   **VTP Operating Mode:** Displayed accurate current roles (**`Server`**, **`Client`**, or **`Transparent`**) matching each testing phase.
*   **VTP Domain Name:** Confirmed locked to the authenticated string asset **`CCNA`**.
*   **Configuration Revision:** Verified that the revision counter increased sequentially by `1` every time an update was pushed from the central server node, while remaining securely locked to `0` on the transparent switch.
*   **MD5 Digest String:** Proved that all participating devices shared an identical hashed security profile fingerprint, confirming that database files cannot be corrupted by rogue switches lacking the `Cisco123` password key.

#### 2. Database Mapping Audits
Active broadcast assignments were verified across all switches using the operational command:
```text
SW1# show vlan brief
```
The database records perfectly confirmed that VLANs 10 and 20 successfully synced down the trunk lines, while VLAN 30 remained safely sandboxed within the transparent switch domain under default system names.
