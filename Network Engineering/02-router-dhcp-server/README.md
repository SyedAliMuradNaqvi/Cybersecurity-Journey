# 📍 Lab 02: Configuring a Cisco Router as a DHCP Server

### 🎯 Objective
To establish network resilience and high availability by configuring a Cisco Router to act as an automated DHCP server for local hosts (3 Laptops via a PT-Switch) in the event that a dedicated enterprise DHCP server fails.

![Network Topology Diagram](./topology.png)

### 📐 Network Topology & Addressing
The network architecture isolates a local subnet where the router interface serves as both the default gateway and the dynamic IP allocator.

*   **Local Infrastructure Switch:** Generic PT-Switch interconnecting all local endpoints.
*   **Default Gateway (Router Fa0/0):** `200.1.1.254 /24`
*   **Dynamic Client Pool:** 3 Laptops set to **DHCP** Mode.
*   **IP Allocation Range:** Dynamic IP assignment starting from the `200.1.1.0/24` pool.

---

### 💻 Key CLI Configurations

```text
Router> enable
Router# configure terminal

! 1. Configure the Router interface facing the Switch
Router(config)# interface FastEthernet0/0
Router(config-if)# ip address 200.1.1.254 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit

! 2. Create and configure the dynamic DHCP pool named CCNA
Router(config)# ip dhcp pool CCNA
Router(dhcp-config)# network 200.1.1.0 255.255.255.0
Router(dhcp-config)# default-router 200.1.1.254
Router(dhcp-config)# exit
Router# copy running-config startup-config
```

---

### 🔬 Verification & Operational Diagnostics
*   **Dynamic IP Allocation:** Navigated to `Desktop > IP Configuration` on all 3 Laptops and switched the setting from Static to **DHCP**. Verified that each laptop successfully received an IP address from the `200.1.1.x` pool automatically.
*   **Connectivity Verification via Ping:** Opened the Command Prompt (CMD) on the laptops and executed cross-network **pings** to verify full lease operational status. The tests returned successful replies with **0% packet loss**, confirming that the router is successfully acting as both the DHCP server and default gateway.
