# 📝 Lab 14: Configuring IEEE 802.1Q VLAN Trunking Protocols Between Multilayer Switches

![VLAN Trunk Interconnect Topology](./topology.png)

### 🎯 Objective
To engineer a secure multi-VLAN backbone transit link between two Cisco 3560 Multilayer Switches (`SW1` and `SW2`) using **IEEE 802.1Q VLAN Trunking**. This laboratory demonstrates how to configure encapsulations, manually transition link boundaries into operational trunk mode, and optimize cross-switch multi-broadcast domain multiplexing while laying the groundwork for secure trunk link defenses.

### 🌐 Network Topology & Addressing Schematic
The implementation centers on a point-to-point switch core link running over a crossover connection mapping identical fast interfaces.

*   **Switch Core Nodes:**
    *   **Multilayer Switch 1 (`SW1`) Interconnect Port:** `FastEthernet0/1`
    *   **Multilayer Switch 2 (`SW2`) Interconnect Port:** `FastEthernet0/1`
*   **Encapsulation Standard:** IEEE 802.1Q

---

### 🚀 Key CLI Configurations

#### 1. SW1 Backbone Interconnect Configuration
On a multilayer switch core, the 802.1Q encapsulation protocol type must be manually defined before forcing the interface layer into a functional trunk mode state.

```text
Router> enable
Router# configure terminal
Router(config)# hostname SW1

! Configuring IEEE 802.1Q Encapsulation and Trunking Mode
SW1(config)# interface FastEthernet0/1
SW1(config-if)# switchport trunk encapsulation dot1q
SW1(config-if)# switchport mode trunk
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1# write
```

#### 2. SW2 Backbone Interconnect Configuration
The configuration steps are applied symmetrically onto the matching ingress interface link of the adjacent switch node.

```text
Router> enable
Router# configure terminal
Router(config)# hostname SW2

! Configuring IEEE 802.1Q Encapsulation and Trunking Mode
SW2(config)# interface FastEthernet0/1
SW2(config-if)# switchport trunk encapsulation dot1q
SW2(config-if)# switchport mode trunk
SW2(config-if)# no shutdown
SW2(config-if)# exit
SW2# write
```

---

### 🔍 Verification & Diagnostics

#### 1. Operational Trunk State Audits
The status and data link state variables of the interconnection links were analyzed using the operational diagnostic command `show interfaces trunk` on both devices. 

The resulting diagnostics confirmed successful execution:
*   **Port Link Mode:** Configured explicitly in an administrative state of **`on`**.
*   **Encapsulation Format:** Operating reliably under the **`802.1q`** tracking standard.
*   **Link Status:** Fully functional in a converged **`trunking`** status condition.
*   **Native VLAN Domain:** Resting on default native tracking identity **`1`**.
