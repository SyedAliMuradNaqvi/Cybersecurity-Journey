# 📝 Lab 15: Access Layer Port Security and Static MAC Address Binding Configuration

![Port Security Default Operational Topology](./topology.png)

### 🎯 Objective
To engineer physical access layer restrictions using Cisco IOS **Port Security** parameters on a multilayer switch fabric (`SW1`). This configuration implements an initial complete interface shutdown strategy to establish an intentional baseline security state. Following initialization, explicit access port modes are enforced, endpoint device convergence is accelerated via Spanning Tree Protocol (STP) **PortFast**, a secure static MAC address binding constraint rule is hardcoded on an active interface with a strict device threshold ceiling of **one (1)**, and an immediate **shutdown** violation protocol is configured to neutralize rogue device attachments. The lab demonstrates real-time violation enforcement and the precise administrative recovery process (`shutdown` / `no shutdown`) required to restore service after an interface is forced into an error-disabled state.

### 🌐 Network Topology & Addressing Schematic
The layout connects two endpoint devices directly to a Cisco 3560 Multilayer Switch (`SW1`) across a unified Class A broadcast segment.

*   **Switch Access Node:** `SW1`
*   **Secure Subnet Space:** `1.0.0.0/8` (Subnet Mask: `255.0.0.0`)
    *   **Laptop-PT IP:** `1.1.1.1` (MAC Address: `00D0.D324.E479` | Connected via Interface `FastEthernet0/1`)
    *   **PC-PT IP:** `1.1.1.2` (MAC Address: `0060.2FB8.E038` | Connected via Interface `FastEthernet0/2`)

---

### 🚀 Key CLI Configurations

#### 1. Device Hostname Setup & Global Port Hardening Initialization
To clear volatile port states and prevent unauthorized access during setup, all switch ports across FastEthernet and GigabitEthernet boundaries were explicitly shut down. The switch hostname was configured as `SW1`.

```text
Router> enable
Router# configure terminal
Router(config)# hostname SW1

! Purging Active Link States across All FastEthernet and GigabitEthernet Ports
SW1(config)# interface range FastEthernet0/1 - 24
SW1(config-if-range)# shutdown
SW1(config-if-range)# exit

SW1(config)# interface range GigabitEthernet0/1 - 2
SW1(config-if-range)# shutdown
SW1(config-if-range)# exit
```

#### 2. Baseline Access Port Enforcement & PortFast Optimization
The active client-facing interfaces are explicitly transitioned into non-negotiating access mode and optimized with Spanning Tree PortFast commands to bypass traditional listening/learning delays, enabling immediate forwarding states upon connection.

```text
! Hardening Port Operations & Accelerating Link Transitions
SW1(config)# interface FastEthernet0/1
SW1(config-if)# switchport mode access
SW1(config-if)# spanning-tree portfast
SW1(config-if)# exit

SW1(config)# interface FastEthernet0/2
SW1(config-if)# switchport mode access
SW1(config-if)# spanning-tree portfast
SW1(config-if)# exit
```

#### 3. Access Layer Port Security Enrollment
Interface `FastEthernet0/1` is reinforced with Port Security parameters. The maximum allowed MAC limit is capped at 1, the shutdown violation rule is engaged, and the target hardware profile is statically bound to white-list only the authorized laptop before bringing the ports online.

```text
! Injecting Security Constraints on the Primary Secure Interface
SW1(config)# interface FastEthernet0/1
SW1(config-if)# switchport port-security
SW1(config-if)# switchport port-security maximum 1
SW1(config-if)# switchport port-security violation shutdown

! Manually Injecting the Static White-listed Laptop MAC Address Asset Profile
SW1(config-if)# switchport port-security mac-address 00D0.D324.E479
SW1(config-if)# no shutdown
SW1(config-if)# exit

! Bringing the Secondary Operational Interface Online
SW1(config)# interface FastEthernet0/2
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1# write
```

![Port Security Security-Violation Lockdown State](./topology2.png)

#### 4. Interface Violation Recovery & Cache Clear Procedures
When an unauthorized device triggers a violation, the port automatically locks down and remains down even if the authorized device is reconnected. To clear the violation cache, flush the error-disabled state, and bring the link back online, a manual cycle sequence must be initiated:

```text
! Administrative Port Cycling to Reset Error-Disabled State
SW1(config)# interface FastEthernet0/1
SW1(config-if)# shutdown
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1# write
```

---

### 🔍 Verification & Diagnostics

#### 1. Security Operability & Constraint Auditing
The operational state, violation trackers, and interface parameters can be audited using the operational diagnostic command:
```text
SW1# show port-security interface FastEthernet0/1
```

The hardware state tracking matrix validates successful execution:
*   **Port Security State:** Active in an operational status of **`Enabled`**.
*   **Port Status:** Normal secure state of **`Secure-up`** under compliant traffic loads.
*   **Violation Protocol Mode:** Set definitively to **`Shutdown`**, confirming that any address mismatch will trigger an internal hardware lock (`Err-Disabled`) state.
*   **Maximum MAC Addresses:** Enforced securely at a ceiling count of **`1`**.
*   **STP Edge State:** PortFast verified operational, allowing instantaneous state restoration during physical link testing.

#### 2. Physical Disconnection & Real-Time Violation Testing
The security matrix was rigorously verified through sequential hardware adjustments:
*   **Authorized Disconnection:** The Laptop-PT link was physically disconnected from `Fa0/1`, taking the device offline cleanly without errors.
*   **Rogue Device Injection:** The PC-PT node with unauthorized MAC address `0060.2FB8.E038` was attached to the secure interface `Fa0/1` and attempted transmission. 
*   **IOS Console Log Generation:** The switch instantly intercepted the frame header mismatch and logged an official protocol violation:
    ```text
    %PM-4-ERR_DISABLE: pport-security error detected on Fa0/1, putting Fa0/1 in err-disable state
    %LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/1, changed state to down
    %LINK-3-UPDOWN: Interface FastEthernet0/1, changed state to down
    ```
*   **Authorized Reconnection State:** The unauthorized PC was removed and the authorized Laptop-PT (`00D0.D324.E479`) was re-plugged into `Fa0/1`. The link status **remained strictly offline (red triangles visible on canvas)**. Running `show interfaces FastEthernet0/1 status` confirmed the port was administratively locked:
    ```text
    Port      Name               Status       Vlan       Duplex  Speed Type
    Fa0/1                        err-disabled 1            auto   auto 10/100BaseTX
    ```
    This completely proves that a security violation triggers an automatic dynamic hardware freeze that ignores legitimate physical reconnections until proper security response procedures are taken.
*   **Cache Clear & Recovery:** Executing the manual `shutdown` followed by `no shutdown` successfully cleared the error-disabled state machine, flushed the violation counters, and restored normal data-forwarding operations to the legitimate Laptop host.

#### 3. MAC Address Table Operational Audits
To inspect the Content Addressable Memory (CAM) table registers and verify that only the authorized hardware asset profile is being stored by the switch fabric, execute the address table audit:

```text
SW1# show mac-address-table
```

***
