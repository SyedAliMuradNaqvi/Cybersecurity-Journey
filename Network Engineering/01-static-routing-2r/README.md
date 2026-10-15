## 📍 Lab 1: Configuring Static Routing with Two Routers

### 🎯 Objective
To establish complete end-to-end communication between two distinct Local Area Networks (LANs) separated by two Cisco routers using manually configured IPv4 static routes over FastEthernet connections.

### 📐 Network Topology & Addressing
![Network Topology Diagram](./Topology.png)
The network is built using two routers interconnected via their FastEthernet interfaces, with a dedicated host PC connected to each router's local subnet using the exact parameters below:

*   **PC-1 Subnet (LAN 1 - Class B):**
    *   **PC-1 IP Address:** `150.1.1.2`
    *   **Default Gateway (Router-1 Fa0/1):** `150.1.1.1`
    *   **Subnet Mask:** `255.255.0.0`
*   **Router-to-Router Link (WAN - Class A):**
    *   **Router-1 Interface (Fa0/0):** `1.1.1.1`
    *   **Router-2 Interface (Fa0/0):** `1.1.1.2`
    *   **Subnet Mask:** `255.0.0.0`
*   **LAPTOP-1 Subnet (LAN 2 - Class C):**
    *   **LAPTOP-1 IP Address:** `200.1.1.2`
    *   **Default Gateway (Router-2 Fa0/1):** `200.1.1.1`
    *   **Subnet Mask:** `255.255.255.0`

---

### 💻 Key CLI Configurations

#### Router-1 (Static Route to LAN 2)
```text
Router-1> enable
Router-1# configure terminal

! Interface facing PC-1
Router-1(config)# interface FastEthernet0/1
Router-1(config-if)# ip address 150.1.1.1 255.255.0.0
Router-1(config-if)# no shutdown
Router-1(config-if)# exit

! Interface linking Router-1 to Router-2
Router-1(config)# interface FastEthernet0/0
Router-1(config-if)# ip address 1.1.1.1 255.0.0.0
Router-1(config-if)# no shutdown
Router-1(config-if)# exit

! Static Route: Points to LAPTOP-1's Class C subnet (200.1.1.0) via Router-2's interface IP
Router-1(config)# ip route 200.1.1.0 255.255.255.0 1.1.1.2
Router-1(config)# exit
Router-1# copy running-config startup-config
```

#### Router-2 (Static Route to LAN 1)
```text
Router-2> enable
Router-2# configure terminal

! Interface linking Router-2 to Router-1
Router-2(config)# interface FastEthernet0/0
Router-2(config-if)# ip address 1.1.1.2 255.0.0.0
Router-2(config-if)# no shutdown
Router-2(config-if)# exit

! Interface facing LAPTOP-1
Router-2(config)# interface FastEthernet0/1
Router-2(config-if)# ip address 200.1.1.1 255.255.255.0
Router-2(config-if)# no shutdown
Router-2(config-if)# exit

! Static Route: Points to PC-1's Class B subnet (150.1.0.0) via Router-1's interface IP
Router-2(config)# ip route 150.1.0.0 255.255.0.0 1.1.1.1
Router-2(config)# exit
Router-2# copy running-config startup-config
```

---

### 🔬 Verification & Troubleshooting Insights
*   **Command Prompt Verification:** Successfully executed `ping 200.1.1.2` from PC-1's CMD and `ping 150.1.1.2` from LAPTOP-1's CMD with **0% packet loss**, confirming fully operational bidirectional connectivity.
*   **Routing Table Check:** Verified the active insertion of the static paths using the `show ip route` command on both devices.
*   **Simulation Mode Observation:** In Packet Tracer's simulation mode, initial duplicate frames or visual drops on Router-2 were observed. This was analyzed and identified as normal background layer-2 protocol activity (**ARP discovery lookups** mapping the target MAC addresses) before successfully routing the subsequent ICMP packets.
