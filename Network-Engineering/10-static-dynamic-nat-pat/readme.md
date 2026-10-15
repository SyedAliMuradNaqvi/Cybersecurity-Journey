# 📝 Lab 10: Deploying Edge Perimeter Protection via Static, Dynamic, and PAT Address Translation

![Static NAT Configuration Phase](./topology1.png)

### 🎯 Objective
To implement edge perimeter address obfuscation using Cisco IOS **Network Address Translation (NAT)** and **Port Address Translation (PAT)** mechanisms. This laboratory demonstrates defensive security alignment by masking local private address configurations behind an upstream public boundary, deploying static one-to-one mapping rules, dynamic pool allocations, and interface overload configurations on a unified boundary node.

### 🌐 Network Topology & Addressing Schematic
The layout splits into a secure internal private network segment running a Layer-2 generic switch (`Switch0`) and a public WAN segment connecting to an upstream Internet Service Provider router (`ISP`).

*   **Secure Private Subnet (Inside LAN):** `192.168.1.0/24` (Subnet Mask: `255.255.255.0`)
    *   **R1 LAN Gateway (Fa0/0):** `192.168.1.100`
    *   **PC0 IP:** `192.168.1.1`
    *   **PC1 IP:** `192.168.1.2`
*   **Public WAN Transit Subnet (Outside WAN):** `200.1.1.0/24` (Subnet Mask: `255.255.255.0`)
    *   **R1 Interface (Fa0/1):** `200.1.1.2`
    *   **ISP Interface (Fa0/0):** `200.1.1.1`
    *   **Allocated Corporate Public Address Asset:** `200.1.1.222`

---

### 🚀 Key CLI Configurations

#### 1. Device Hostname Setup & NAT Interface Domain Bindings
Before applying any traffic translation tables, interfaces must be mapped with directional NAT orientation tags to dictate internal ingress and external egress lookup boundaries.

```text
! Configuring Hostname Parameters on the Perimeter Gateway Node
Router> enable
Router# configure terminal
Router(config)# hostname R1

! Binding Internal and External NAT Interface Roles
R1(config)# interface FastEthernet0/0
R1(config-if)# ip address 192.168.1.100 255.255.255.0
R1(config-if)# ip nat inside
R1(config-if)# no shutdown
R1(config-if)# exit

R1(config)# interface FastEthernet0/1
R1(config-if)# ip address 200.1.1.2 255.255.255.0
R1(config-if)# ip nat outside
R1(config-if)# no shutdown
R1(config-if)# exit
```

#### 2. Situation 1: Static NAT Implementation (One-to-One Obfuscation)
To shield a dedicated asset from structural address harvesting, a hard-coded static one-to-one binding was applied to map host `192.168.1.1` to the allocated public address asset `200.1.1.222`.

```text
! Injecting Static One-to-One Local-to-Global Mapping Table Entry
R1(config)# ip nat inside source static 192.168.1.1 200.1.1.222
R1(config)# exit
R1# write
```

![Dynamic NAT Integration Phase](./topology2.png)

#### 3. Situation 2: Dynamic NAT with Overload Pooling (Many-to-Many Asset Shared Profile)
The static entry was removed to test dynamic pool controls. An IP allocation pool named `ccna` was created utilizing the allocated public space, and a traffic match filter was built using Access Control List 1 to translate the internal subnet dynamically using overload methods.

```text
! Deleting prior Static mappings to prepare dynamic execution boundaries
R1(config)# no ip nat inside source static 192.168.1.1 200.1.1.222

! Defining Access Filter and Dynamic Overload Allocation Profiles
R1(config)# access-list 1 permit 192.168.1.0 0.0.0.255
R1(config)# ip nat pool ccna 200.1.1.222 200.1.1.222 netmask 255.255.255.0
R1(config)# ip nat inside source list 1 pool ccna overload
R1(config)# exit
R1# write
```

![PAT Interface Overload Enforcement Phase](./topology3.png)

#### 4. Situation 3: Interface-Based PAT Configuration (Many-to-One NAT Overload)
To simulate constraint models where extra public assets are completely unavailable, the custom address pool was retired. Access Control List 11 was built to grab all inside host nodes and translate them directly behind the primary outside link address of interface `FastEthernet0/1` via port allocation tracking.

```text
! Retiring dynamic pools to initialize interface PAT configurations
R1(config)# no ip nat inside source list 1 pool ccna overload
R1(config)# no ip nat pool ccna

! Engineering Interface PAT using Access List 11 Bound to Egress Interface
R1(config)# access-list 11 permit 192.168.1.0 0.0.0.255
R1(config)# ip nat inside source list 11 interface FastEthernet0/1 overload
R1(config)# exit
R1# write
```

---

### 🔍 Verification & Diagnostics

#### 1. Inside-to-Outside Connectivity Mapping
Real-time simulation diagnostic logs validated path reachability under all three experimental setups:
*   **PC0 (`192.168.1.1`):** Maintained reachability to the external network space across all stages, returning a status of **Successful** on all ICMP transmissions targeting the `ISP` router node.
*   **PC1 (`192.168.1.2`):** Errant translations during the initial static phase failed until dynamic multi-host tables or PAT tracking profiles were fully engaged, achieving a verified final status of **Successful**.

#### 2. Protocol Translation Tables & Operational Audits
Enforcement tracking tables were validated using the operational diagnostic commands `show ip nat translations` and `show ip nat statistics` on the CLI interface of `R1`. The active translation matrices successfully cataloged mappings, proving edge identity protection is working across the architecture.
