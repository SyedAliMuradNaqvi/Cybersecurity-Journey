# 🌐 Network Engineering Track

Tracks hands-on labs and topology files completed at Corvit Systems.

---

## 🛠️ Core Routing & Infrastructure Fundamentals

*   [Lab 01: Configuring Static Routing with Two Routers](./01-static-routing-2r/)
    *   **Description:** Manual path configuration across distinct subnets using FastEthernet connections. Fully verified using CMD diagnostics.
    *   **Included Assets:** Cisco `.pkz` file, network topology screenshot, and full CLI configuration documentation.

*   [Lab 02: Configuring a Cisco Router as a DHCP Server](./02-router-dhcp-server/)
    *   **Description:** Configuring a router to dynamically distribute IP parameters to local subnet hosts via a network switch for infrastructure resilience. Fully verified via CMD client pings.
    *   **Included Assets:** Cisco `.pkz` archive and operational markdown configurations.

*   [Lab 03: Centralized WLAN Architecture via Cisco 2504 WLC](./03-wlc-wireless-lan/)
    *   **Description:** Enterprise wireless access layer deployment utilizing a Cisco 2504 WLC and a Lightweight Access Point (LAP). Centralized administration configured via a Management PC Web GUI, implementing secure WPA2-PSK encryption, and leveraging a centralized router gateway for dynamic DHCP host addressing.
    *   **Included Assets:** Cisco `.pkz` archive and centralized controller deployment markdown configurations.

*   [Lab 04: Advanced Static Routing with Three Routers](./04-static-routing-3r/)
    *   **Description:** Engineering a multi-hop transit network topology leveraging three interconnected routers and multiple LAN segments. Path navigation across hidden subnet spaces was completely established utilizing manually injected static routing sequences.
    *   **Included Assets:** Cisco `.pkz` archive and multi-hop configuration markup documents.

*   [Lab 05: Dynamic Routing Configuration using RIP](./05-rip-routing-3r/)
    *   **Description:** Implementing a dynamic routing architecture across a three-router backbone. Manual routes are completely removed and replaced with the Routing Information Protocol (RIP), enabling autonomous network discovery and automatic path updates across all LAN environments.
    *   **Included Assets:** Cisco `.pkz` file, network topology screenshot, and full RIP CLI configuration markup documentation.

*   [Lab 06: Single-Area OSPF Dynamic Routing Configuration](./06-ospf-routing-3r/)
    *   **Description:** Setting up an enterprise-grade dynamic routing environment across three routers using Open Shortest Path First (OSPF) Process ID 1 within Area 1. Fully verified via neighbor status checks and multi-hop ICMP diagnostics.
    *   **Included Assets:** Cisco `.pkz` archive, network topology screenshot, and full operational CLI configuration logs.

*   [Lab 07: Multi-Area OSPF Dynamic Routing Configuration](./07-multi-area-ospf-3r/)
    *   **Description:** Implementing an advanced dynamic hierarchical routing architecture using Multi-Area OSPF Process ID 1. Isolated localized subnets into distinct backbone (Area 0) and non-backbone (Area 1 and Area 2) areas, fully verified via Area Border Router (ABR) validation and dynamic path tracking.
    *   **Included Assets:** Cisco `.pkz` archive, network topology screenshot, and full multi-area CLI configuration documentation.

*   [Lab 08: OSPF DR/BDR Election and Priority Tuning](./08-ospf-dr-bdr-election/)
    *   **Description:** Testing protocol behaviors over a multi-access PT-Switch broadcast fabric. Manipulated OSPF Designated Router (DR) and Backup Designated Router (BDR) election paths by adjusting interface priorities and performing real-time process clears.
    *   **Included Assets:** Cisco `.pkz` file, sequential topology screenshots, and manual tuning CLI configuration markdown logs.

---

## 🛡️ Network Layer Firewalls & Perimeter Security

*   [Lab 09: Hardening Infrastructure via Standard and Extended Access Control Lists (ACLs)](./09-standard-extended-acls/)
    *   **Description:** Implementing granular security filters over a local switch infrastructure. Deployed standard ACL policies to block targeted host ICMP traffic and deployed extended port-based ACL rules utilizing Port 23 parameters to mitigate unauthorized administrative sessions.
    *   **Included Assets:** Cisco `.pkz` file, contextual step-by-step screenshots, and complete port-filtering CLI logs.

*   [Lab 10: Deploying Edge Perimeter Protection via Static, Dynamic, and PAT Address Translation](./10-static-dynamic-nat-pat/)
    *   **Description:** Architecting external identity masking perimeters on an edge gateway router. Deployed static one-to-one mapping allocations, dynamic pool matching matrices, and port address overload filters to secure internal subnets from public mapping collection.
    *   **Included Assets:** Cisco `.pkz` file, chronological architecture screenshots, and complete translation rule CLI logs.

*   [Lab 11: Gateway Redundancy and High-Availability Hardening via Hot Standby Router Protocol (HSRP)](./11-hsrp-gateway-redundancy/)
    *   **Description:** Securing edge gateway parameters against single-point-of-failure vulnerabilities. Configured a high-availability active/standby router cluster sharing a unified virtual IP mapping perimeter, assigned custom bridge weights to force traffic paths, and deployed preemptive recovery controls to automate failover convergence across OSPF Area 1 environments.
    *   **Included Assets:** Cisco `.pkz` cluster topology backup, physical interface blackout failover screenshots, and active standby role verification logs.

---

## 🔌 Layer-2 Switching Security & Loop Optimization

*   [Lab 12: Layer-2 Broadcast Isolation via VLAN Segmentation and PortFast Optimization](./12-vlan-segmentation-portfast/)
    *   **Description:** Provisioning logical security boundaries over a multilayer switch infrastructure. Structured discrete VLAN environments to prevent horizontal broadcast propagation and injected STP PortFast commands to enforce instantaneous link convergence on endpoint ports.
    *   **Included Assets:** Cisco `.pkz` file, sequential forwarding screenshots, and VLAN assignment CLI markup configurations.

*   [Lab 13: Inter-VLAN Routing and Layer-3 Access Hardening via Multilayer Switch Virtual Interfaces (SVIs)](./13-inter-vlan-routing-3560/)
    *   **Description:** Orchestrating dynamic inter-zone communication vectors using a 3560 Multilayer Switch core. Initialized isolated SVI gateways for segmented HR, ADMIN, and GUEST subnets, deployed edge PortFast fast-start link mappings, and engaged layer-3 routing maps to achieve secure intra-switch data conveyance.
    *   **Included Assets:** Cisco `.pkz` archive, localized segment breakdown screenshot, and advanced inter-vlan hardware configuration logs.

*   [Lab 14: Configuring IEEE 802.1Q VLAN Trunking Protocols Between Multilayer Switches](./14-vlan-trunking-3560/)
    *   **Description:** Engineering a core backbone interconnection fabric between two 3560 switches. Implemented explicit manual dot1q encapsulation rules and forced administrative trunking modes to multiplex multi-VLAN broadcast domains across a unified data pathway.
    *   **Included Assets:** Cisco `.pkz` archive, backbone link connectivity screenshot, and explicit trunk verification diagnostics.

*   [Lab 15: Layer-2 Access Port Hardening via MAC Address Binding and Flood Mitigation (Port Security)](./15-port-security-hardening/)
    *   **Description:** Hardening access interfaces against layer-2 hardware profile attacks. Formulated explicit Port Security parameters on a 3560 switch (SW1) following a global interface purge strategy. Applied manual static MAC address white-listing, forced access port parameters, rapid edge port convergence optimization (PortFast), and strict maximum host caps. Validated real-time err-disable port lockouts during cross-port testing and implemented administrative shutdown/no-shutdown recovery sequences.
    *   **Included Assets:** Cisco `.pkz` save file, accurate topology routing mapping screenshot, and full interface isolation CLI logs.

*   [Lab 16: Layer-2 Loop Mitigation, Rapid STP (RSTP) Convergence, and Spanning Tree Path Engineering](./16-rapid-stp-priority-tuning/)
    *   **Description:** Hardening redundant network topologies against Layer-2 loop degradation. Upgraded the spanning-tree engine to IEEE 802.1w Rapid-PVST parameters to enforce sub-second fail-over convergence and injected manual bridge priorities, port priorities, and interface costs to execute deterministic path selection.
    *   **Included Assets:** Cisco `.pkz` loop simulation archive, parallel trunk link status screenshots, and complete RSTP role mapping CLI logs.

*   [Lab 17: Centralized VLAN Orchestration and Infrastructure Hardening via VLAN Trunking Protocol (VTP)](./17-vtp-domain-hardening/)
    *   **Description:** Securing dynamic database automation protocols across a multi-switch backbone environment. Established explicit domain MD5 authentication parameters and systematically evaluated Server, Client role constraints, and Transparent isolation states to protect database revisions from external disruption.
    *   **Included Assets:** Cisco `.pkz` configuration package, localized database verification maps, and complete VTP diagnostic state logs.

*   [Lab 18: High-Availability Link Aggregation and Interface Bundling via EtherChannel](./18-etherchannel-link-aggregation/)
    *   **Description:** Engineering logical high-bandwidth trunk pathways using Cisco EtherChannel technologies. Configured dynamic link aggregation across redundant physical ports using Link Aggregation Control Protocol (LACP), established path load-balancing parameters, and analyzed loop-free logical bundle behaviors in a multi-switch distribution fabric.
    *   **Included Assets:** Cisco `.pkz` channel-group simulation file, dynamic trunk aggregation verification screenshots, and operational etherchannel summary CLI logs.

---

## 🌐 Next-Generation Routing Architecture

*   [Lab 19: Multi-Hop Transit Infrastructure and Network Navigation via IPv6 Static Routing](./19-ipv6-static-routing-multi-hop/)
    *   **Description:** Migrating infrastructure architecture to next-generation addressing principles. Activated global IPv6 unicast routing engines across three interconnected routers, manually engineered static route profiles to span intermediate transit boundaries, and verified end-to-end multi-hop data forwarding via cross-network ICMPv6 diagnostics.
    *   **Included Assets:** Cisco `.pkz` dynamic simulation file, verified multi-subnet ICMPv6 completion screenshots, and advanced next-hop routing lookups.

---

## 🇨🇳 Huawei Enterprise Networking (eNSP)

*   [Lab 20: Cross-Vendor Command Translation and Infrastructure Navigation via Huawei VRP](./20-huawei-vrp-routing-fundamentals/)
    *   **Description:** Adapting infrastructure engineering methodologies to the Huawei Versatile Routing Platform (VRP) environment within the eNSP simulation ecosystem. Initialized system-view controls, managed platform privilege levels, mapped interface IP parameters, and documented cross-vendor command matrices to establish baseline management compatibility.
    *   **Included Assets:** Huawei eNSP `.topo` network emulation layout file, operational topology screenshots, and verified `display` routing matrix diagnostic outputs.
      
---

## 🛡️ Administrative Plane Hardening & Access Control

*   [Lab 21: Infrastructure Access Control Hardening via Local Privilege Tiers, Customized RBAC, and Line Authentication Mappings](./21-privilege-levels-rbac-hardening/)
    *   **Description:** Enforcing the cryptographic Principle of Least Privilege over device management planes. Provisioned distinct localized user database profiles, isolated administrative access bounds across explicit custom privilege tiers, and restricted operational command sets per user profile to protect the core infrastructure control planes from unauthorized configuration actions.
    *   **Included Assets:** Cisco IOS `.pkz` secure access archive, privilege tier verification diagrams, and local AAA line authentication logs.

---

## 🏆 Practical Engineering Assessments & Milestones

*   [Test Lab 01: CCNA Mid-Term Comprehensive Practical Skills Examination](./Test-lab-01/)
    *   **Description:** A rigorous, independent capstone evaluation reviewing and consolidating all technical network competencies from Labs 01 to 10, 12 to 15. Integrated enterprise wireless topologies (WLC/LAP), a multi-hop OSPF link-state routing backbone, dynamic NAT/PAT perimeter obfuscation, HSRP high-availability gateways, Router-on-a-Stick subinterface grouping matrices, and access layer switch port-security/PortFast hardening on a singular converged deployment.
    *   **Included Assets:** Cisco `.pkz` configuration archive, multi-hop topology mapping diagram, and full end-to-end interface lookup validation counters.
