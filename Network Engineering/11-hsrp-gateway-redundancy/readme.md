# 📝 Lab 11: Gateway Redundancy and High-Availability Hardening via Hot Standby Router Protocol (HSRP)

![HSRP Active Operational Phase - Baseline Forwarding Path](./topology1.png)

### 🎯 Objective
To eliminate layer-3 default gateway single-point-of-failure vulnerabilities and engineer automated infrastructure failover networks using Cisco IOS **Hot Standby Router Protocol (HSRP - IEEE RFC 2281)**. This laboratory demonstrates how to configure a redundant multi-homed gateway topology using two parallel routers acting as a single virtual gateway authority, manipulate active forwarding elections using priority weights, and enforce state preemptive controls to guarantee deterministic traffic restoration following a physical interface recovery.

### 🌐 Network Topology & Addressing Schematic
The layout splits into a resilient local user segment behind an access layer switch fabric, an intermediate gateway array running parallel paths, and an external transit target.

#### 1. Secure Local Private Network Segment (Inside LAN)
*   **LAN Subnet Configuration Space:** `200.1.1.0/24`
*   **Virtual Gateway IP Configuration Profile:**
    *   **Shared Virtual IP (VIP) Target Asset:** `200.1.1.254` (Configured as Default Gateway on user endpoints)
*   **Local User Workstations:**
    *   **Laptop-PT (Top):** `200.1.1.1`
    *   **Laptop-PT (Bottom):** `200.1.1.2`

#### 2. Redundant Gateway Infrastructure Array
*   **Border Router 1 (`BR1` - Top Gateway Node):**
    *   **Inside LAN Interface (Fa0/1):** `200.1.1.250`
    *   **Outside WAN Interface (Fa0/0):** `1.1.1.2`
*   **Border Router 2 (`BR2` - Bottom Gateway Node):**
    *   **Inside LAN Interface (Fa0/1):** `200.1.1.251`
    *   **Outside WAN Interface (Fa0/0):** `2.1.1.2`

#### 3. Simulated Core Service Provider Environment (Outside WAN)
*   **Internet Service Provider Node (`ISP`):**
    *   **WAN Ingress Interface 1 (Fa0/1):** `1.1.1.1`
    *   **WAN Ingress Interface 2 (Fa1/0):** `2.1.1.1`
    *   **External Service Segment Interface (Fa0/0):** `100.1.1.1`
*   **Remote Target Asset (PC-PT):** `100.1.1.2`

---

### 🚀 Key CLI Configuration Manifest

#### 1. Core Dynamic Backbone Routing Initialization (ISP, BR1, and BR2)
Before layering high-availability gateway boundaries, uniform dynamic path visibility must be established across the multi-homed backbone using Open Shortest Path First (OSPF) Process ID 1 within Area 1.

**On the Internet Service Provider Switch (`ISP`):**
```text
Router> enable
Router# configure terminal
Router(config)# hostname ISP

! Provisioning Physical Transit Links
ISP(config)# interface FastEthernet0/1
ISP(config-if)# ip address 1.1.1.1 255.0.0.0
ISP(config-if)# no shutdown
ISP(config-if)# exit

ISP(config)# interface FastEthernet1/0
ISP(config-if)# ip address 2.1.1.1 255.0.0.0
ISP(config-if)# no shutdown
ISP(config-if)# exit

ISP(config)# interface FastEthernet0/0
ISP(config-if)# ip address 100.1.1.1 255.255.255.0
ISP(config-if)# no shutdown
ISP(config-if)# exit

! Injecting Backbone OSPF Core Networks into Area 1
ISP(config)# router ospf 1
ISP(config-router)# network 1.0.0.0 0.255.255.255 area 1
ISP(config-router)# network 2.0.0.0 0.255.255.255 area 1
ISP(config-router)# network 100.1.1.0 0.0.0.255 area 1
ISP(config-router)# exit
```

**On Border Router 1 (`BR1`):**
```text
Router> enable
Router# configure terminal
Router(config)# hostname BR1

BR1(config)# interface FastEthernet0/0
BR1(config-if)# ip address 1.1.1.2 255.0.0.0
BR1(config-if)# no shutdown
BR1(config-if)# exit

BR1(config)# interface FastEthernet0/1
BR1(config-if)# ip address 200.1.1.250 255.255.255.0
BR1(config-if)# no shutdown
BR1(config-if)# exit

! Injecting Local Core Mappings Into OSPF Area 1
BR1(config)# router ospf 1
BR1(config-router)# network 1.0.0.0 0.255.255.255 area 1
BR1(config-router)# network 200.1.1.0 0.0.0.255 area 1
BR1(config-router)# exit
```

**On Border Router 2 (`BR2`):**
```text
Router> enable
Router# configure terminal
Router(config)# hostname BR2

BR2(config)# interface FastEthernet0/0
BR2(config-if)# ip address 2.1.1.2 255.0.0.0
BR2(config-if)# no shutdown
BR2(config-if)# exit

BR2(config)# interface FastEthernet0/1
BR2(config-if)# ip address 200.1.1.251 255.255.255.0
BR2(config-if)# no shutdown
BR2(config-if)# exit

! Injecting Local Core Mappings Into OSPF Area 1
BR2(config)# router ospf 1
BR2(config-router)# network 2.0.0.0 0.255.255.255 area 1
BR2(config-router)# network 200.1.1.0 0.0.0.255 area 1
BR2(config-router)# exit
```

#### 2. High-Availability HSRP Core Layer Provisioning
HSRP Standby Group 1 parameters are applied to the local-facing interfaces to establish the cluster matrix. `BR1` is manually hardcoded with a higher priority value of **200** to seize active authority, while `BR2` remains at a priority baseline weight of **100**. Preemption is explicitly engaged on both nodes to allow portfolio path recovery controls.

**On Border Router 1 (`BR1` - Enforcing Active Forwarding Path):**
```text
BR1(config)# interface FastEthernet0/1
BR1(config-if)# standby 1 ip 200.1.1.254
BR1(config-if)# standby 1 priority 200
BR1(config-if)# standby 1 preempt
BR1(config-if)# exit
BR1# write
```

**On Border Router 2 (`BR2` - Enforcing Standby Redundancy Path):**
```text
BR2(config)# interface FastEthernet0/1
BR2(config-if)# standby 1 ip 200.1.1.254
BR2(config-if)# standby 1 priority 100
BR2(config-if)# standby 1 preempt
BR2(config-if)# exit
BR2# write
```

---

### 🛡️ Experimental Failover Case Studies

![HSRP Standby Failover Phase - Automated Link Migration Enforced](./topology2.png)

#### 🎯 Case 1: Active Gateway Isolation Fault Emulation
To simulate a critical gateway interface failure, the primary internal tracking link on `BR1` was administratively shut down. This forces the system state machine to instantly transition the node out of active status into an initialization state.

```text
BR1(config)# interface FastEthernet0/1
BR1(config-if)# shutdown
BR1(config-if)# exit
```
*   **Failover Execution Result:** As shown in the canvas trace topology above, the instant `BR1` dropped offline, the hello timers elapsed. `BR2` intercepted the loss of the active heartbeat and immediately promoted its internal state machine from **`Standby`** to **`Active`**. Traffic routing from the local user laptops to the outside target PC (`100.1.1.2`) continued to converge seamlessly with a verified status counter of **Successful** across the backup gateway path.

#### 🎯 Case 2: Preemptive Gateway Path Recovery
To test infrastructure recovery controls, the primary interface on `BR1` was restored to an active state.

```text
BR1(config)# interface FastEthernet0/1
BR1(config-if)# no shutdown
BR1(config-if)# exit
```
*   **Preemption Execution Result:** Because the `standby 1 preempt` argument token was explicitly configured, `BR1` checked the active link status, evaluated its superior priority score of **200** against `BR2`'s weight of **100**, and immediately reclaimed the primary traffic forwarding role. `BR2` cleanly stepped down and safely demoted back into a hot **`Standby`** state.

---

### 🔍 Verification & Diagnostics

#### 1. Cluster State and Operational Mode Auditing
The structural HSRP state machine matrices, timer parameters, and active priority evaluations were thoroughly checked using the operational diagnostic command on both devices:
```text
BR1# show standby
```

The console diagnostic logs successfully confirmed complete fault tolerance:
*   **State Machine Trackers:** Displayed accurate dynamic roles (**`Active`**, **`Standby`**, or **`Init`**) matching each phase of the physical failover tests.
*   **Virtual IP Token:** Confirmed locked to the shared virtual gateway interface asset **`200.1.1.254`**.
*   **Preemption Flag:** Logged as **`Enabled`**, proving the recovery machine functions reliably.

#### 2. End-to-End High-Availability Data Flow Checks
Transactional network paths were audited via ICMP ping queries launched directly from user laptops targeting the external target host:
*   **Baseline Path Connectivity Check:** ICMP transmissions from Laptop-PT (`200.1.1.1`) to remote destination PC-PT (`100.1.1.2`) passed through the top router gateway, returning a status of **Successful**.
*   **Failover Recovery Path Check:** During the simulated primary port blackout state, identical ICMP queries targeting PC-PT (`100.1.1.2`) successfully re-routed through the secondary lower gateway array, returning a final status validation profile of **Successful**.
