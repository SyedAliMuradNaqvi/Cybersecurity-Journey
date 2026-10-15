# 🌐 Lab 19: Multi-Hop Transit Infrastructure and Network Navigation via IPv6 Static Routing

![IPv6 Multi-Hop Static Routing Topology](./topology.png)

## 📝 Lab Description
This laboratory exercise documents the implementation of a next-generation IPv6 routing fabric across a multi-hop enterprise transit infrastructure. Moving beyond directly connected boundaries, this lab focuses on initializing global unicast addressing schemes, configuring manual static route paths to resolve non-contiguous network visibility gaps, and executing end-to-end ICMPv6 diagnostics across three distinct routing nodes.

From a defensive and infrastructure alignment perspective, engineering clean IPv6 static paths mitigates the dynamic protocol manipulation vulnerabilities (such as rogue route injection or routing table poisoning) commonly seen in automated distance-vector or link-state discovery methods.

---

## 🏗️ Network Topology & Architecture Matrix

The infrastructure consists of three Cisco 2811 routers (Router 1, Router 2, Router 3) bridging local networks and specialized transit networks:

| Device Name | Interface | IPv6 Address / Subnet | Connected Zone Network Purpose |
| :--- | :--- | :--- | :--- |
| **Router 1** | FastEthernet 0/1 | `2001::1/64` | Local LAN Segment (Hosts) |
| | FastEthernet 0/0 | `3001::1/64` | Transit Network Link to Router 2 |
| **Router 2** | FastEthernet 0/0 | `3001::2/64` | Transit Network Link from Router 1 |
| | FastEthernet 1/0 | `4001::1/64` | Local LAN Segment (Laptop) |
| | FastEthernet 0/1 | `5001::1/64` | Transit Network Link to Router 3 |
| **Router 3** | FastEthernet 0/0 | `5001::2/64` | Transit Network Link from Router 2 |
| | FastEthernet 0/1 | `6001::1/64` | Local LAN Segment (Hosts) |

---

## 💻 Configuration CLI Blueprint

### Step 1: Global Activation & Interface Provisioning
Before IPv6 packet forwarding can occur, the IPv6 unicast routing engine must be manually initialized across all nodes. Interfaces are explicitly activated for IPv6 processing prior to binding global configurations:

#### 🔹 Router 1
```cisconet
Router(config)# hostname Router 1
R1(config)# ipv6 unicast-routing
R1(config)# interface FastEthernet 0/0
R1(config-if)# ipv6 enable
R1(config-if)# ipv6 address 3001::1/64
R1(config-if)# no shutdown
R1(config-if)# interface FastEthernet 0/1
R1(config-if)# ipv6 enable
R1(config-if)# ipv6 address 2001::1/64
R1(config-if)# no shutdown
```

#### 🔹 Router 2
```cisconet
Router(config)# hostname Router 2
R2(config)# ipv6 unicast-routing
R2(config)# interface FastEthernet 0/0
R2(config-if)# ipv6 enable
R2(config-if)# ipv6 address 3001::2/64
R2(config-if)# no shutdown
R2(config-if)# interface FastEthernet 1/0
R2(config-if)# ipv6 enable
R2(config-if)# ipv6 address 4001::1/64
R2(config-if)# no shutdown
R2(config-if)# interface FastEthernet 0/1
R2(config-if)# ipv6 enable
R2(config-if)# ipv6 address 5001::1/64
R2(config-if)# no shutdown
```

#### 🔹 Router 3
```cisconet
Router(config)# hostname Router 3
R3(config)# ipv6 unicast-routing
R3(config)# interface FastEthernet 0/0
R3(config-if)# ipv6 enable
R3(config-if)# ipv6 address 5001::2/64
R3(config-if)# no shutdown
R3(config-if)# interface FastEthernet 0/1
R3(config-if)# ipv6 enable
R3(config-if)# ipv6 address 6001::1/64
R3(config-if)# no shutdown
```

---

### Step 2: IPv6 Static Route Mappings
To achieve reachability across remote zones, explicit multi-hop next-hop static mappings were injected into the respective routing tables:

#### 🔹 Router 1 (Injected Paths)
```cisconet
R1(config)# ipv6 route 4001::/64 3001::2
R1(config)# ipv6 route 5001::/64 3001::2
R1(config)# ipv6 route 6001::/64 3001::2
```

#### 🔹 Router 2 (Injected Paths)
```cisconet
R2(config)# ipv6 route 2001::/64 3001::1
R2(config)# ipv6 route 6001::/64 5001::2
```

#### 🔹 Router 3 (Injected Paths)
```cisconet
R3(config)# ipv6 route 2001::/64 5001::1
R3(config)# ipv6 route 3001::/64 5001::1
R3(config)# ipv6 route 4001::/64 5001::1
```

---

## 🛡️ Verification & Diagnostics Auditing

To validate compliance with baseline operational requirements, the following diagnostic lookups were executed:

*   `show ipv6 route static` — Validates that the manual routes are successfully populated within the routing table database.
*   `show ipv6 interface brief` — Confirms that all physical links are up/up and explicitly displaying their configured Global Unicast Addresses (GUA) alongside their auto-generated Link-Local (FE80::) addresses.

### 📈 Verified Success Metric
End-to-end data transmission was successfully proven by issuing an ICMPv6 echoing sequence from the leftmost terminal host (`2001::2/64`) across the multi-hop network fabric to the middle subnetwork host (`4001::2/64`) and the far-right segment endpoint (`6001::2/64`), showing **100% success metrics**.
