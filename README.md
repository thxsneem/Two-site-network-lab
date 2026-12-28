# Two-Site Company Network (Cisco Packet Tracer)

A simulated network connecting a head office and a branch, with VLAN segmentation, OSPF routing and basic security.

## Topology

![Topology](Screenshots/topology.png)

**Head office:** HQ router, Layer 3 switch, 2 access switches, server, 3 PCs
**Branch:** branch router, 1 switch, 2 PCs

## IP addressing

| Network | VLAN | Subnet | Gateway |
|---|---|---|---|
| HQ Staff | 10 | 192.168.10.0/24 | 192.168.10.1 |
| HQ Admin | 20 | 192.168.20.0/24 | 192.168.20.1 |
| HQ Guest | 30 | 192.168.30.0/24 | 192.168.30.1 |
| HQ Server | 40 | 192.168.40.0/24 | 192.168.40.1 |
| Branch Staff | 110 | 192.168.110.0/24 | 192.168.110.1 |
| Branch Admin | 120 | 192.168.120.0/24 | 192.168.120.1 |
| L3 switch to HQ router | - | 10.0.0.0/30 | - |
| HQ router to branch router | - | 10.0.0.4/30 | - |

Server address: 192.168.40.10 (static)

## What I configured

- VLANs and 802.1Q trunks
- Inter-VLAN routing: Layer 3 switch at head office, router-on-a-stick at the branch
- DHCP on the Layer 3 switch and branch router
- OSPF (single area) between both sites
- Extended ACL blocking the Guest VLAN from internal networks
- SSH version 2 on both routers and the Layer 3 switch, limited to the Admin subnets
- Local user accounts, console login and enable secret on routers and switches

## Test results

| Test | Expected | Screenshot |
|---|---|---|
| Ping between head office VLANs | Success | ![](Screenshots/intervlan.png) |
| Branch PC to HQ server | Success | ![](Screenshots/branch-ping.png) |
| OSPF neighbor and routes | FULL, routes marked O | ![](Screenshots/ospf.png) |
| Guest PC to HQ server | Blocked | ![](Screenshots/guest-acl.png) |
| SSH from Admin PC | Login prompt | ![](Screenshots/ssh-admin.png) |
| SSH from Staff PC | Refused | ![](Screenshots/ssh-staff.png) |

## Files

- `Two-Site Company Network.pkt`: the Packet Tracer file
- `Configuration/`: command logs for each device
- `Screenshots/`: topology and test results

## Lab access

Demo credentials for this simulation only.

- Username: `Admin`
- Password: `Admin@123`
- Enable secret: `lab@123`

## Possible improvements

- Management VLAN and SSH on the access switches
- Backup link with failover
- NAT and an internet connection
