# 📝 Lab 09: Hardening Infrastructure via Standard and Extended Access Control Lists (ACLs)

![Standard ACL Verification - Blocking ICMP](./topology1.png)

### 🎯 Objective
To engineer traffic filtering controls using Cisco IOS **Standard and Extended Access Control Lists (ACLs)** over an interconnected local network infrastructure. This laboratory demonstrates defensive security alignment by deploying standard ACL restrictions to deny host-specific ICMP diagnostic traffic, while leveraging extended ACL profiles to selectively drop protocol-specific administrative sessions (Telnet) heading toward structural routing nodes.

### 🌐 Network Topology & Addressing Schematic
The deployment targets an edge infrastructure connecting local area network endpoint devices through a Layer-2 generic switch (`Switch0`) to an internal gateway router (`R1`), which transits over a point-to-point network subnet to an upstream corporate destination router (`R2`).

*   **Transit WAN Subnet:** `1.0.0.0/8` (Subnet Mask: `255.0.0.0`)
    *   **R1 Interface (Fa0/0):** `1.1.1.1`
    *   **R2 Interface (Fa0/0):** `1.1.1.2`
*   **Internal LAN Subnet:** `200.1.1.0/24` (Subnet Mask: `255.255.255.0`)
    *   **R1 LAN Gateway (Fa0/1):** `200.1.1.100`
    *   **PC-PT (PC):** `200.1.1.1`
    *   **Laptop-PT (Laptop):** `200.1.1.2`

---

### 🚀 Key CLI Configurations

#### 1. Baseline Management & Routing Configuration
Dynamic multi-hop communication across the network architecture was established using the Routing Information Protocol (RIP). Telnet server administration parameters were then enabled globally on `R2` to establish baseline management visibility.

```text
! Global Parameter Mapping on R2
Router> enable
Router# configure terminal
Router(config)# hostname R2

! Configuring Remote Telnet Access Lines
R2(config)# line vty 0 4
R2(config-line)# password 123
R2(config-line)# login
R2(config-line)# exit
R2(config)# enable password 456

! Dynamic RIP Configuration (Applied on R1 and R2 respectively)
R2(config)# router rip
R2(config-router)# network 1.0.0.0
R2(config-router)# exit
```

#### 2. Situation 1: Standard ACL Configuration (Blocking ICMP from 200.1.1.2)
To block the Laptop host (`200.1.1.2`) from executing ICMP ping sequences over to `R2`, a standard access list filtering profile was defined on `R2` and mapped closest to the destination traffic interface to preserve system resources.

```text
! Defining Standard Access Profile 11 on R2
R2(config)# access-list 11 deny host 200.1.1.2
R2(config)# access-list 11 permit any

! Mapping Filter Outbound onto the WAN Gateway Link
R2(config)# interface FastEthernet0/0
R2(config-if)# ip access-group 11 in
R2(config-if)# exit
R2# write
```

![Extended ACL Verification - Blocking Telnet Protocol](./topology2.png)

#### 3. Situation 2: Extended ACL Configuration (Blocking Telnet from 200.1.1.1)
An extended security filter was deployed to explicitly block the PC host (`200.1.1.1`) from establishing a Telnet session targeting `R2` on its explicit TCP port layer, while allowing all other diagnostic traffic from that host to pass through unimpeded.

```text
! Removing previous standard rules to initialize extended sequence testing
R2(config)# interface FastEthernet0/0
R2(config-if)# no ip access-group 11 in
R2(config-if)# exit
R2(config)# no access-list 11

! Defining Extended Access Profile 111 on R2 targeting TCP Port 23
R2(config)# access-list 111 deny tcp host 200.1.1.1 host 1.1.1.2 eq 23
R2(config)# access-list 111 permit ip any any

! Binding Extended Security Rules onto the Ingress WAN Interface
R2(config)# interface FastEthernet0/0
R2(config-if)# ip access-group 111 in
R2(config-if)# exit
R2# write
```

---

### 🔍 Verification & Diagnostics

#### 1. Standard ACL Validation (Situation 1 Result)
Real-time simulation tracking logs validated the standard filter enforcement across the local switch environment:
*   **PC (`200.1.1.1`):** Retained full capability to reach `R2`, completing ICMP diagnostic executions with a status of **Successful**.
*   **Laptop (`200.1.1.2`):** Errant packets traveling from the switch fabric were systematically intercepted and dropped by `R2` interface constraints, generating a status of **Failed** across all ping executions.

#### 2. Extended ACL Protocol Validation (Situation 2 Result)
Enforcement of the extended profile was fully verified via CMD execution panels on the endpoint hosts:
*   **PC (`200.1.1.1`) ICMP Check:** Successfully transmitted standard ping executions to `R2` to prove the rule selectively passes traffic outside the TCP Port 23 profile.
*   **PC (`200.1.1.1`) Telnet Session Check:** Attempts to connect to the terminal interface via `telnet 1.1.1.2` initially succeeded before configuration initialization, but returned a terminal error of **"Connection timed out; remote host not responding"** once the extended port profile filter was applied.

#### 3. Access-List Hit Counter Diagnostics
Structural enforcement tracking registers were verified using the operational command `show access-lists` on the CLI interface of `R2`. The resulting state registers confirmed non-zero match counts, proving active mitigation blocks are working correctly across the environment.
