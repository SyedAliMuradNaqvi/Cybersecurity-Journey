# 🌐 Network Engineering Track

Tracks hands-on labs and topology files completed at Corvit Systems.

---

## 🛠️ Core Routing & Infrastructure Fundamentals

*   [Lab 01: Configuring Static Routing with Two Routers](./01-static-routing-2r/)
    *   **Description:** Configured static routes between two routers to connect separate subnets over FastEthernet links. Verified with CMD ping tests.
    *   **Included Assets:** Network topology screenshot and CLI configuration documentation.

*   [Lab 02: Configuring a Cisco Router as a DHCP Server](./02-router-dhcp-server/)
    *   **Description:** Configured a router as a DHCP server that assigns IP settings to hosts on a local subnet through a switch. Verified with CMD ping tests from the clients.
    *   **Included Assets:** Configuration documentation in markdown.

*   [Lab 03: Centralized WLAN with a Cisco 2504 WLC](./03-wlc-wireless-lan/)
    *   **Description:** Deployed a wireless network with a Cisco 2504 WLC and a lightweight access point (LAP). Configured the controller through its web GUI from a management PC, secured the WLAN with WPA2-PSK, and used a router as the DHCP gateway for wireless clients.
    *   **Included Assets:** WLC configuration documentation.

*   [Lab 04: Static Routing with Three Routers](./04-static-routing-3r/)
    *   **Description:** Built a multi-hop network with three routers and several LAN segments, using static routes to reach remote subnets.
    *   **Included Assets:** Multi-hop configuration documentation.

*   [Lab 05: Dynamic Routing Configuration using RIP](./05-rip-routing-3r/)
    *   **Description:** Replaced static routes with RIP on a three-router network, so the routers learn and update paths to all LANs automatically.
    *   **Included Assets:** Network topology screenshot and RIP configuration documentation.

*   [Lab 06: Single-Area OSPF Dynamic Routing Configuration](./06-ospf-routing-3r/)
    *   **Description:** Configured single-area OSPF (process ID 1, Area 1) across three routers. Verified with neighbor status checks and multi-hop ping tests.
    *   **Included Assets:** Network topology screenshot and CLI configuration logs.

*   [Lab 07: Multi-Area OSPF Dynamic Routing Configuration](./07-multi-area-ospf-3r/)
    *   **Description:** Configured multi-area OSPF (process ID 1) with Area 0 as the backbone and Areas 1 and 2 as non-backbone areas. Verified the Area Border Routers (ABRs) and traced paths between areas.
    *   **Included Assets:** Network topology screenshot and multi-area CLI configuration documentation.

*   [Lab 08: OSPF DR/BDR Election and Priority Tuning](./08-ospf-dr-bdr-election/)
    *   **Description:** Tested OSPF Designated Router (DR) and Backup Designated Router (BDR) election on a multi-access switched network by changing interface priorities and clearing the OSPF process.
    *   **Included Assets:** Sequential topology screenshots and CLI configuration logs.

---

## 🛡️ Network Layer Firewalls & Perimeter Security

*   [Lab 09: Standard and Extended Access Control Lists (ACLs)](./09-standard-extended-acls/)
    *   **Description:** Configured a standard ACL to block ICMP traffic from a specific host, and an extended ACL on port 23 to block unauthorized Telnet sessions.
    *   **Included Assets:** Step-by-step screenshots and ACL CLI logs.

*   [Lab 10: Static NAT, Dynamic NAT, and PAT](./10-static-dynamic-nat-pat/)
    *   **Description:** Configured static NAT, dynamic NAT with an address pool, and PAT (overload) on an edge router, so internal hosts reach outside networks through translated addresses.
    *   **Included Assets:** Step-by-step screenshots and NAT rule CLI logs.

*   [Lab 11: Gateway Redundancy with Hot Standby Router Protocol (HSRP)](./11-hsrp-gateway-redundancy/)
    *   **Description:** Configured HSRP with an active and a standby router sharing a virtual gateway IP address. Set priorities and preemption, and tested failover in an OSPF Area 1 network.
    *   **Included Assets:** Interface-down failover screenshots and HSRP role verification logs.

---

## 🔌 Layer-2 Switching Security & Loop Optimization

*   [Lab 12: VLAN Segmentation and PortFast](./12-vlan-segmentation-portfast/)
    *   **Description:** Created VLANs on a multilayer switch to separate broadcast domains, and enabled STP PortFast on endpoint ports for faster link start-up.
    *   **Included Assets:** Forwarding screenshots and VLAN assignment CLI configurations.

*   [Lab 13: Inter-VLAN Routing with Multilayer Switch SVIs](./13-inter-vlan-routing-3560/)
    *   **Description:** Configured inter-VLAN routing with switch virtual interfaces (SVIs) on a Cisco 3560 multilayer switch for the HR, ADMIN, and GUEST VLANs, with PortFast on edge ports.
    *   **Included Assets:** Segment screenshot and inter-VLAN CLI configuration logs.

*   [Lab 14: Configuring IEEE 802.1Q VLAN Trunking Between Multilayer Switches](./14-vlan-trunking-3560/)
    *   **Description:** Configured an IEEE 802.1Q trunk between two Cisco 3560 switches, using manual dot1q encapsulation and forced trunk mode to carry multiple VLANs over one link.
    *   **Included Assets:** Link connectivity screenshot and trunk verification output.

*   [Lab 15: Port Security: MAC Address Binding and Flood Mitigation](./15-port-security-hardening/)
    *   **Description:** Configured port security on a Cisco 3560 switch (SW1) with static MAC address entries, access mode, PortFast, and a maximum number of hosts per port. Tested violations that put a port into err-disabled state, then recovered it with shutdown and no shutdown. This reduces the risk of Layer-2 attacks such as MAC flooding.
    *   **Included Assets:** Topology screenshot and interface CLI logs.

*   [Lab 16: Rapid STP (RSTP) and Spanning Tree Path Control](./16-rapid-stp-priority-tuning/)
    *   **Description:** Upgraded spanning tree to Rapid-PVST (IEEE 802.1w) for faster failover, and set bridge priorities, port priorities, and interface costs to control which paths are used.
    *   **Included Assets:** Parallel trunk status screenshots and RSTP role CLI logs.

*   [Lab 17: VLAN Trunking Protocol (VTP) with Domain Authentication](./17-vtp-domain-hardening/)
    *   **Description:** Configured VTP with a domain password (MD5 authentication) and tested Server, Client, and Transparent modes to control how VLAN information is shared across switches.
    *   **Included Assets:** VLAN database verification screenshots and VTP status logs.

*   [Lab 18: Link Aggregation with EtherChannel (LACP)](./18-etherchannel-link-aggregation/)
    *   **Description:** Configured EtherChannel with LACP to bundle redundant physical ports into one logical link, set load-balancing parameters, and checked loop-free behavior across multiple switches.
    *   **Included Assets:** Aggregation verification screenshots and EtherChannel summary CLI logs.

---

## 🌐 Next-Generation Routing Architecture

*   [Lab 19: IPv6 Static Routing Across Multiple Hops](./19-ipv6-static-routing-multi-hop/)
    *   **Description:** Enabled IPv6 unicast routing on three routers and configured static IPv6 routes across intermediate hops. Verified end-to-end connectivity with ICMPv6 ping.
    *   **Included Assets:** ICMPv6 success screenshots and next-hop routing lookups.

---

## 🇨🇳 Huawei Enterprise Networking (eNSP)

*   [Lab 20: Huawei VRP Routing Fundamentals (Cisco-to-Huawei Commands)](./20-huawei-vrp-routing-fundamentals/)
    *   **Description:** Applied Cisco routing skills to the Huawei Versatile Routing Platform (VRP) in the eNSP simulator: used system-view, managed privilege levels, configured interface IP addresses, and documented the Cisco-to-Huawei command equivalents.
    *   **Included Assets:** Huawei eNSP `.topo` topology file, topology screenshots, and `display` command outputs.

---

## 🛡️ Administrative Plane Hardening & Access Control

*   [Lab 21: Privilege Levels, Custom RBAC, and Line Authentication](./21-privilege-levels-rbac-hardening/)
    *   **Description:** Applied the Principle of Least Privilege to device management access: created local user accounts, defined custom privilege levels, and limited the commands each user can run.
    *   **Included Assets:** Privilege level verification diagrams and local AAA line authentication logs.

---

## 🏆 Practical Engineering Assessments & Milestones

*   [Test Lab 01: CCNA Mid-Term Practical Exam](./Test-lab-01/)
    *   **Description:** A practical CCNA mid-term exam lab that combines skills from Labs 01 to 10 and 12 to 15 on one network: wireless (WLC/LAP), a multi-hop OSPF backbone, dynamic NAT/PAT, Router-on-a-Stick inter-VLAN routing, and access-layer port security with PortFast.
    *   **Included Assets:** Multi-hop topology diagram and end-to-end validation output.

---
