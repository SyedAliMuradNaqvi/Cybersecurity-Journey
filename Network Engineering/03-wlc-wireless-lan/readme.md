# 📍 Lab 03: Centralized WLAN Architecture via Cisco 2504 WLC

![Network Topology Diagram](./topology.png)

### 🎯 Objective
To architect, deploy, and secure a centralized Enterprise Wireless Local Area Network (WLAN) using a Cisco 2504 Wireless LAN Controller (WLC) and a Lightweight Access Point (LAP). This configuration demonstrates centralized management, dynamic endpoint scaling, and secure WPA2-PSK encryption.

### 📐 Network Topology & Addressing
The network splits control infrastructure (static mapping) from end-user wireless client pools (dynamic mapping via router DHCP).

*   **Central Infrastructure:**
    *   **Core Router Gateway (DHCP Server):** `200.1.1.254 /24` (Pool Name: `CCNA`)
    *   **Cisco 2504 WLC:** `200.1.1.250` (Static Management IP)
    *   **Management PC:** `200.1.1.251` (Static Configuration Endpoint)
    *   **Lightweight AP (LAP):** Connected via PT-Switch, dynamically pulling control parameters from the WLC.
*   **Wireless Clients Subnet:**
    *   **Endpoints:** 3 Laptops and 1 Desktop PC.
    *   **Interface Expansion:** Physical LAN modules discarded and upgraded with **WMP300N Wireless Cards**.
    *   **IP Allocation:** Managed dynamically via Router DHCP refreshing.

---

### 💻 Key Administrative & Security Configuration

#### 1. Router DHCP Server Core
```text
Router(config)# interface FastEthernet0/0
Router(config-if)# ip address 200.1.1.254 255.255.255.0
Router(config-if)# no shutdown
Router(config)# ip dhcp pool CCNA
Router(dhcp-config)# network 200.1.1.0 255.255.255.0
Router(dhcp-config)# default-router 200.1.1.254
```

#### 2. WLC Controller Setup via Management Web GUI
*   **Access Protocol:** Initialized web browser path from Management PC to secure controller interface (`https://200.1.1.250`).
*   **Admin Credentials:** Created administrative account securely tailored for backend controller tasks.
    *   *Username:* `admin`
    *   *Password:* `Ali123`
*   **WLAN Configuration Profile:** 
    *   *Wireless Network Profile Name / SSID:* `Ali123`
    *   *Layer 2 Security Standards:** Enabled **WPA2 Policy** with **Pre-Shared Key (PSK)** authentication.
    *   *Passphrase:* `Allah123`

---

### 🔬 Verification & Troubleshooting Insights

*   **Infrastructure Connectivity Baseline:** Initial ICMP Pings sent from the Management PC to the WLC and Router returned an explicit single-packet drop. This is identified as expected network behavior caused by **ARP (Address Resolution Protocol) learning delays** over a cold topology link. Subsequent pings completed with a **0% packet loss** verification status.
*   **Lightweight AP Synchronization:** Attached physical power adapters to the LAP. The unit successfully associated with the 2504 WLC controller, discovered the active wireless profiling policies, and began broadcasting the configured SSID automatically.
*   **Host Transformation & Association:** Hardware interfaces on the 3 Laptops and the Desktop PC were shut down, hot-swapped with high-gain wireless network modules, and powered back up. Devices were manually matched to the security profile credentials (`SSID: Ali123` / `WPA2-PSK: Allah123`).
*   **DHCP Lease Refresh Verification:** Toggled network cards on the endpoints to `Static` mode and cleanly flipped them back to `DHCP` to clear state tables. Every wireless client successfully obtained an automatic, valid `200.1.1.x` address leased directly through the core router, completing end-to-end routing validation.
