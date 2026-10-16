# &#x20;         HUAWEI ROUTER          vs          CISCO ROUTER



|system-view|enable and conf t mode|
|-|-|
|sysname R1|hostname R1|
|display ip interface brief|show ip interface brief|
|display ip routing-table|show ip route|
|interfaceethernet(no/no/no)|interface fastethernet (no/no)|
|ip address (address) (subnetmask or just /number)|ip address (address) (subnetmask)|
|undo shutdown|no shutdown|
|q|exit|
|ip route-static (missing network) (subnet mask) (gateway ip)|ip route (missing network) (subnet mask) (gateway ip)|
|undo|no|
|rip<br />network (ip)|router rip<br />network (ip)|
|display current-configuration|show running-configuration|
|display saved-configuration|show startup-configuration|
|go into see only mode<br />save|write|
|ospf 1 <br />area 1<br />network (ip) (wildcard mask)<br />display ip ospf peer|router ospf 1 <br />network (ip) (wildcard msk) area 1<br />show ip ospf neighbor|



