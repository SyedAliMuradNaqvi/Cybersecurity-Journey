# 📝 Lab 21: Infrastructure Access Control Hardening via Local Privilege Tiers, Customized RBAC, and Line Authentication Mappings

![Device Management Plane Hardening Topology](./topology.png)

### 🎯 Objective
To enforce the Principle of Least Privilege and protect the infrastructure management plane by architecting customized Role-Based Access Control (RBAC) tiers on a Cisco IOS node. This laboratory demonstrates how to build a localized user account database with distinct privilege rankings, re-allocate sensitive operational and configuration commands to a restricted operator tier, establish structural access protection across all terminal connection profiles (Console, Aux, and VTY lines), and verify secure administrative isolation.

### 🌐 Network Topology & Addressing Schematic
The layout connects a standalone management workstation directly to the primary engineering interface of an edge router via a secure out-of-band data pathway.

*   **Management Plane Gateway Node:** 
    *   **Router Platform:** Cisco 2811 Integrated Services Router (`Router`)
    *   **LAN Ingress Interface (Fa0/0):** `1.1.1.1/24`
*   **Administrative Engineering Station:**
    *   **Workstation Node:** Management PC-PT (`PC-PT`)
    *   **Host IP Configuration Profile:** `1.1.1.2/24` (Subnet Gateway Target: `1.1.1.1`)

---

### 🚀 Key CLI Configuration Manifest

#### 1. Baseline Interface Provisioning and Local Database Hardening
To initialize the management matrix, the primary ingress port was addressed, and two distinct localized administrative user roles were instantiated with strict custom privilege rankings and credentials.

```text
Router> enable
Router# configure terminal
Router(config)# hostname Router

! Provisioning the Management Plane Interface
Router(config)# interface FastEthernet0/0
Router(config-if)# ip address 1.1.1.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit

! Creating the Localized Administrative Accounts
Router(config)# username USER privilege 5 password 123
Router(config)# username ADMIN privilege 15 password 123
```

#### 2. Role-Based Access Control (RBAC) & Custom Command Allocation
By default, Cisco IOS restricts standard operators to fundamental monitoring tasks. To empower the restricted `USER` account with specific operational capabilities while maintaining rigid administrative isolation, targeted exec and configuration commands were re-allocated explicitly to **Privilege Level 5**.

```text
! Re-allocating Explicit Operational EXEC Commands to Privilege Tier 5
Router(config)# privilege exec level 5 show running-config
Router(config)# privilege exec level 5 show startup-config
Router(config)# privilege exec level 5 show ip interface brief
Router(config)# privilege exec level 5 show ip route
Router(config)# privilege exec level 5 configure terminal

! Re-allocating Specific Global Configuration Scopes to Privilege Tier 5
Router(config)# privilege configure level 5 interface FastEthernet

! Re-allocating Specific Interface Configuration Tasks to Privilege Tier 5
Router(config)# privilege interface level 5 shutdown
```

#### 3. Enforcing Localized Authentication Mappings Across Device Management Lines
To guarantee that the newly engineered RBAC policies protect all possible entry points, traditional line password profiles were discarded. The local user database registry was bound symmetrically across the Console terminal, Auxiliary port, and Virtual Terminal lines.

```text
! Mapping Local Database Controls over Virtual Terminal Sessions (Telnet/SSH)
Router(config)# line vty 0 4
Router(config-line)# login local
Router(config-line)# password 123
Router(config-line)# exit

! Hardening the Local System Cryptographic Superuser Mode
Router(config)# enable password 123

! Mapping Local Database Controls over Physical Direct Access Mappings
Router(config)# line console 0
Router(config-line)# login local
Router(config-line)# exit

! Mapping Local Database Controls over Analog Remote Management Backdoors
Router(config)# line aux 0
Router(config-line)# login local
Router(config-line)# exit
Router# write
```

---

### 🔍 Verification & Diagnostics

#### 1. Verifying Administrative Line Protection Mappings
To ensure that entry boundaries require full identity tracking logs, connectivity sessions were emulated directly from the administrative workstation terminal:
*   **Console & VTY Login Verification:** Initiating an out-of-band management query or a Telnet connection from `PC-PT` successfully challenged the engineer with a dual-parameter prompt (`Username:` and `Password:`), confirming that anonymous access vectors have been systematically neutralized.

#### 2. Evaluating Privilege Tier 5 Operational Constraints (`USER`)
When logging onto the console using the restricted credentials (`USER / 123`), the underlying IOS command parsing engine was rigorously audited:
*   **Authorized Scope Verification:** The operator successfully executed `show run`, analyzed the routing layout using `show ip route`, entered global configuration mode, stepped down into interface context `Fa0/0`, and toggled the port state using the `shutdown` matrix. 
*   **Unauthorized Scope Isolation Check:** Attempts to modify dynamic routing properties (e.g., `router ospf 1`) or run unassigned core execution tasks were blocked by the operating system parser, returning an explicit `Invalid input` or `Command unauthorized` error message, validating successful access plane sandboxing.

#### 3. Verifying Privilege Tier 15 Superuser Capabilities (`ADMIN`)
Logging into the device terminal using the master security profile credentials (`ADMIN / 123`) instantly bypassed operational command constraints, placing the console session straight into full superuser mode (`Router#`), ensuring total unrestricted infrastructure orchestration authority.
