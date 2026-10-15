# 📝 Lab 18: High-Availability Link Aggregation, Bandwidth Bundling, and Comparative Study of Static, LACP, and PAgP EtherChannels

![Static EtherChannel Topology - Mode On Baseline](./topology1.png)

### 🎯 Objective
To engineer high-availability network trunk infrastructure, eliminate single-link bandwidth bottlenecks, and achieve real-time failover convergence using Cisco IOS **EtherChannel Link Aggregation (IEEE 802.3ad)**. This laboratory executes a complete multi-phase engineering study across two parallel **Cisco 3560 Multilayer Switches** (`SW1` and `SW2`), evaluating the configuration mechanics, operational states, and structural defensive resiliency differences between **Static unconditional port bundling (`mode on`)**, open-standard **LACP (IEEE 802.1w/802.3ad)**, and Cisco-proprietary **PAgP** frameworks while conducting hardware fault validation.

### 🌐 Network Topology & Addressing Schematic
The architecture provisions parallel, redundant physical crossover links between core switch matrices to establish a singular aggregated logical interface (`Port-channel 1`).

*   **Switch Core Hardware Fabrics:**
    *   **Switch 1 (`SW1`):** Core Multilayer Switch 3560-24PS (Root Bridge Priority: `28672`)
    *   **Switch 2 (`SW2`):** Core Multilayer Switch 3560-24PS (Non-Root Bridge Target Node)
*   **Physical Interconnect Interface Mappings:**
    *   **Static & PAgP Test Profiles (4-Link Canvas):** Bundled across physical ports `FastEthernet0/1`, `FastEthernet0/2`, `FastEthernet0/3`, and `FastEthernet0/4` on both devices.
    *   **LACP Test Profile (3-Link Canvas):** Bundled across physical ports `FastEthernet0/1`, `FastEthernet0/2`, and `FastEthernet0/3` on both devices.

---

### 🚀 Key CLI Configuration Manifest

#### 1. Baseline Global Hardening and Physical Link Cleaning
To ensure a completely deterministic state machine and avoid link-flap negotiation loops across un-aggregated links, all participating ports—including unused high-speed Gigabit uplink media—on both 3560 switches were dropped into a strict shutdown state.

```text
! Executed Symmetrically on SW1 and SW2
Router> enable
Router# configure terminal
Router(config)# hostname SW1   ! (or SW2 respectively)

! Purging and Isolating Access Interfaces
SW1(config)# interface range FastEthernet0/1 - 24
SW1(config-if-range)# shutdown
SW1(config-if-range)# exit

! Isolating and Disabling Unused Core Gigabit Ports
SW1(config)# interface range GigabitEthernet0/1 - 2
SW1(config-if-range)# shutdown
SW1(config-if-range)# exit
```

---

### 🛡️ Experimental Case Studies & Protocol Deployments

#### 🎯 Phase 1: Unconditional Static EtherChannel Configuration (`mode on`)
Static port aggregation forces link bundling unconditionally on both sides without running active negotiation protocol management frames. 

**On Switch 1 (`SW1`):**
```text
SW1(config)# interface range FastEthernet0/1 - 4
SW1(config-if-range)# switchport trunk encapsulation dot1q
SW1(config-if-range)# switchport mode trunk
SW1(config-if-range)# channel-group 1 mode on
SW1(config-if-range)# no shutdown
```

**On Switch 2 (`SW2`):**
```text
SW2(config)# interface range FastEthernet0/1 - 4
SW2(config-if-range)# switchport trunk encapsulation dot1q
SW2(config-if-range)# switchport mode trunk
SW2(config-if-range)# channel-group 1 mode on
SW2(config-if-range)# no shutdown
```

![PAgP EtherChannel Topology - Desirable to Auto Matrix](./topology2.png)

#### 🎯 Phase 2: Cisco Proprietary Port Aggregation Protocol (`PAgP`) Implementation
PAgP manages link bundling via Cisco automated control exchanges. The link architecture was tuned to an active negotiation profile by deploying `mode desirable` on the core master (`SW1`) and matching it with an expectant listener profile using `mode auto` on `SW2`.

**On Switch 1 (`SW1` - Master Negotiator):**
```text
SW1(config)# interface range FastEthernet0/1 - 4
SW1(config-if-range)# channel-group 1 mode desirable
SW1(config-if-range)# no shutdown
```

**On Switch 2 (`SW2` - Expectant Listener):**
```text
SW2(config)# interface range FastEthernet0/1 - 4
SW2(config-if-range)# channel-group 1 mode auto
SW2(config-if-range)# no shutdown
```

![LACP Open-Standard EtherChannel Topology - Active to Passive Matrix](./topology3.png)

#### 🎯 Phase 3: Industry Open-Standard Link Aggregation Control Protocol (`LACP`) Deployment
To simulate multi-vendor data center capability, the interfaces were re-engineered to operate using IEEE 802.3ad parameter specifications. `SW1` initiates active state checks using `mode active`, while `SW2` listens using `mode passive`.

**On Switch 1 (`SW1` - Active Initiator):**
```text
SW1(config)# interface range FastEthernet0/1 - 3
SW1(config-if-range)# channel-group 1 mode active
SW1(config-if-range)# no shutdown
```

**On Switch 2 (`SW2` - Passive Listener):**
```text
SW2(config)# interface range FastEthernet0/1 - 3
SW2(config-if-range)# channel-group 1 mode passive
SW2(config-if-range)# no shutdown
```

---

### 🔍 Operational Link-State Fault Testing (Turning On/Off Fa0/2)

To evaluate structural link failover capabilities and observe how Spanning Tree (RSTP) interacts with an aggregated bundle, a physical fault emulation experiment was executed by target tracking interface `FastEthernet0/2`.

#### 1. Simulating an Active Link Outage (Shutdown State)
While a continuous data stream or configuration sync state was operating across the virtual `Port-channel 1` boundary interface, port `Fa0/2` was administratively blacked out on `SW1`:
```text
SW1(config)# interface FastEthernet0/2
SW1(config-if)# shutdown
```
*   **Defensive Automation Result:** 
    *   **In LACP/PAgP Environments:** The active protocol engines immediately detected the missing heartbeats on `Fa0/2`. The switches cleanly pulled the failed slot out of the active logical bundle. The underlying Spanning Tree engine stayed completely un-triggered because `Port-channel 1` remained in an active forwarding state, instantly load-balancing traffic across the remaining active connections with **zero network interruption or packet drop**.
    *   **In Static (`mode on`) Environments:** Because static configurations lack control state checks, the switches could not track member path health. This created temporary black-holing risks where the sending switch blindly hurled frames down a dead interface slot until the physical line protocol counters cleared.

#### 2. Evaluating Path Recovery (No Shutdown State)
To test physical hardware reintegration capability, the link was restored to normal operations:
```text
SW1(config)# interface FastEthernet0/2
SW1(config-if)# no shutdown
```
*   **Reintegration Result:** 
    *   **In LACP/PAgP Environments:** The protocol state machines conducted a secure parameter handshake, validated matching trunk states, and seamlessly re-introduced `Fa0/2` back into active load-balancing rotations.
    *   **In Static Environments:** The interface was forced straight back into the bundle unconditionally, introducing temporary transition micro-loops if line timings between the parallel switch endpoints fluctuated out of sync.

---

### 🔍 Verification & Diagnostics

#### 1. Bundled Registry Summaries
The operational health, bundle membership profiles, active protocol indicators, and channel flag markers were thoroughly validated using the definitive verification lookup command on both environments:
```text
SW1# show etherchannel summary
```
The console output matrix confirmed successful integration:
*   **Port-Channel State Flag:** Successfully registered as **`SU`** (S - Layer-2 Switching, U - In Use Forwarding), verifying that Spanning Tree treated the parallel group as a single logical path.
*   **Protocol Columns:** Accurately displayed the target operating protocol metric (**`-`** for Static Mode On, **`PAgP`**, or **`LACP`**) matching each independent laboratory phase.
*   **Member Port Trackers:** All assigned interfaces cleanly registered a state flag marker of **`P`** (Bundled in Port-Channel), dropping down to a standalone status marker during the physical `Fa0/2` shutdown fault testing blocks.

#### 2. Interface Level Parameter Analysis
Detailed physical link-state attributes, channel groups, operational modes, and transmission metrics mapped to individual interfaces inside the logical bundle were validated using:
```text
SW1# show etherchannel interface
```
The registries logged correct dynamic internal attributes and confirmed the link protocols were executing symmetrical load-distribution hashes down to the physical wire level.

#### 3. Spanning-Tree (STP) Convergence Audits
The convergence behavior and port state topology mapping were cross-checked using:
```text
SW1# show spanning-tree
```
The diagnostic console outputs confirmed that Spanning Tree treated the group as a single logical connection (`Po1`) rather than individual interfaces. This verified that loop prevention mechanisms were fully satisfied, leaving the individual physical trunk ports running clean without any blockages or root-port conflicts.
