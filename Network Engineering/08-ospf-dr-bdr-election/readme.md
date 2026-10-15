# 📝 Lab 08: OSPF DR/BDR Election and Priority Tuning

![Default OSPF Election Topology](./topology1.png)

### 🎯 Objective
To analyze, observe, and manipulate the Designated Router (DR) and Backup Designated Router (BDR) election mechanics within a multi-access OSPF broadcast network environment. This lab explores default OSPF behaviors over a generic Packet Tracer switch fabric and introduces path engineering via intentional interface priority configurations.

### 🌐 Network Topology & Addressing Schematic
The network layout connects four 2811 series routers to a centralized PT-Switch (`Switch0`), placing all participating node interfaces into a single shared multi-access broadcast network running OSPF Process 1 inside Area 1.

*   **Shared Broadcast Subnet:** `1.0.0.0/8` (Subnet Mask: `255.0.0.0`)
    *   **R1 IP:** `1.1.1.1`
    *   **R2 IP:** `1.1.1.2`
    *   **R3 IP:** `1.1.1.3`
    *   **R4 IP:** `1.1.1.4`

---

### 🚀 Key CLI Configurations

#### 1. Initial IP Allocation & Basic OSPF Configuration
Every router was initially provisioned with its respective IP address on the switch-facing interface, and OSPF Process 1 was activated globally across all nodes to broadcast the network segment.

*(Example configuration shown below for R1; repeated symmetrically across R2, R3, and R4 using their corresponding IP addresses)*
```text
Router> enable
Router# configure terminal
Router(config)# hostname R1

R1(config)# interface FastEthernet0/0
R1(config-if)# ip address 1.1.1.1 255.0.0.0
R1(config-if)# no shutdown
R1(config-if)# exit

R1(config)# router ospf 1
R1(config-router)# network 1.0.0.0 0.255.255.255 area 1
R1(config-router)# exit
R1# write
```

![Modified OSPF Election Topology](./topology2.png)

#### 2. Manual OSPF Priority Adjustments
To override the default election state, manual priority values were systematically injected on the switch-facing interfaces. R1 was assigned the highest preference, R2 secondary, while R3 and R4 were entirely excluded from the election pool by dropping their priority profiles to zero.

**On Router 1 (R1):**
```text
R1(config)# interface FastEthernet0/0
R1(config-if)# ip ospf priority 200
R1(config-if)# exit
```

**On Router 2 (R2):**
```text
R2(config)# interface FastEthernet0/0
R2(config-if)# ip ospf priority 100
R2(config-if)# exit
```

**On Router 3 (R3):**
```text
R3(config)# interface FastEthernet0/0
R3(config-if)# ip ospf priority 0
R3(config-if)# exit
```

**On Router 4 (R4):**
```text
R4(config)# interface FastEthernet0/0
R4(config-if)# ip ospf priority 0
R4(config-if)# exit
```

#### 3. Clearing the OSPF Process Execution
Because OSPF elections are non-preemptive, the active neighbor states had to be synchronized and refreshed across all platforms simultaneously to enforce the modified values.

```text
R1# clear ip ospf process
Reset ALL OSPF processes? [no]: yes
```
*(Executed concurrently across R1, R2, R3, and R4 to force immediate renegotiation)*

---

### 🔍 Verification & Diagnostics

#### 1. Stage 1: Default Election Analysis
Upon initial boot-up, verification was performed by running the `show ip ospf interface` command on each device. Due to identical default interface priorities (value of 1), the election was broken strictly via the highest numeric interface IP address:
*   **R4 (`1.1.1.4`):** Elected as **DR** (Highest IP)
*   **R3 (`1.1.1.3`):** Elected as **BDR** (Second Highest IP)
*   **R1 & R2:** Assigned as **DROTHER** nodes

#### 2. Stage 2: Priority-Tuned Election Validation
Following manual interface modification and clearing the active protocol processes, the topology states completely flipped to reflect the manual overrides:
*   **R1 (`1.1.1.1`):** Successfully assumed the **DR** state due to its supreme priority profile value of **200**.
*   **R2 (`1.1.1.2`):** Successfully assumed the **BDR** state due to its backup priority profile value of **100**.
*   **R3 & R4:** Successfully moved down to permanent **DROTHER** status, safely removed from election calculations due to their explicitly defined priority value of **0**.

#### 3. End-to-End Adjacency Logs
Neighborhood states and neighbor database changes were fully verified across all nodes using the operational diagnostic command `show ip ospf neighbor`. Full operational adjacency logs verified a **0% packet loss** convergence state across the entire shared collision environment.
