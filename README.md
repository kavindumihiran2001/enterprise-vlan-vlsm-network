# Enterprise Network Design with VLSM, VLAN & ACL

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-049FD9)
![VLSM](https://img.shields.io/badge/Subnetting-VLSM-blue)
![VLAN](https://img.shields.io/badge/Networking-VLAN-green)
![ACL](https://img.shields.io/badge/Security-Extended%20ACL-orange)

## Project Overview

This project demonstrates the design, implementation,
security configuration, and troubleshooting of a
simulated enterprise network using Cisco Packet Tracer.

The network is designed to accommodate 85 end devices
across HR, Finance, and IT departments. Six simulated
client computers are used to verify functionality.

## Network Topology

![Network Topology](./screenshots/01-network-topology.png)

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS
- VLSM Subnetting
- VLAN Segmentation
- IEEE 802.1Q Trunking
- Router-on-a-Stick
- DHCP
- Extended ACLs
- IPv4 Routing
- ICMP and ARP

## Network Infrastructure

| Device | Quantity |
|---|---:|
| Cisco 2911 Router | 1 |
| Cisco 2960 Switch | 1 |
| Simulated Client PCs | 6 |
| VLANs | 3 |
| DHCP Pools | 3 |

## IP Addressing Plan

| Department | VLAN | Network | Gateway |
|---|---:|---|---|
| HR | 10 | 192.168.10.0/26 | 192.168.10.1 |
| Finance | 20 | 192.168.10.64/27 | 192.168.10.65 |
| IT | 30 | 192.168.10.96/28 | 192.168.10.97 |

Switch Management IP: 192.168.10.98/28

## Network Segmentation

The network uses three VLANs to separate departmental
broadcast domains.

![VLAN Configuration](./screenshots/02-vlan-configuration.png)

## Trunk Configuration

IEEE 802.1Q trunking carries VLANs 10, 20, and 30
between the router and switch.

![Trunk Verification](./screenshots/03-trunk-verification.png)

## Inter-VLAN Routing

Router-on-a-Stick is implemented using three
router subinterfaces.

![Routing Table](./screenshots/05-routing-table.png)

## DHCP Configuration

Three DHCP pools provide automatic IPv4 addressing
for the departmental subnets.

![DHCP Bindings](./screenshots/07-dhcp-bindings.png)

## Network Security

Extended ACLs restrict communication between
HR and Finance while permitting communication
with the IT department.

![ACL Configuration](./screenshots/13-acl-configuration.png)

## Troubleshooting Case Study

A DHCP allocation failure affected the Finance
and IT departments.

The root cause was identified as missing VLAN
encapsulation and gateway IP addresses on
router subinterfaces.

After corrective configuration, all six
automatic DHCP bindings were verified.

See the troubleshooting report for details.

## Project Files

- [Packet Tracer Simulation](./packet-tracer/Enterprise-VLAN-VLSM-Network.pkt)
- [Router Configuration](./configurations/router-config.txt)
- [Switch Configuration](./configurations/switch-config.txt)
- [VLSM Addressing Plan](./documentation/vlsm-addressing.md)
- [Security Policy](./documentation/security-policy.md)
- [Testing Report](./documentation/testing-report.md)
- [Troubleshooting Report](./documentation/troubleshooting-report.md)
- [Screenshots](./screenshots)

## How to Run

1. Install Cisco Packet Tracer.
2. Download or clone this repository.
3. Open the Packet Tracer simulation file.
4. Inspect the router and switch configurations.
5. Verify DHCP address allocation.
6. Test VLAN connectivity and ACL restrictions.

## Skills Demonstrated

- Enterprise network planning
- Efficient IP address allocation using VLSM
- VLAN and trunk configuration
- Inter-VLAN routing
- DHCP administration
- Extended ACL implementation
- Network fault diagnosis
- Technical documentation

## Future Improvements

- Dedicated management VLAN
- SSH-based device administration
- Port security and DHCP snooping
- Redundant network infrastructure
- NAT and internet connectivity

## Author

**Kavindu Mihiran**

ICT Undergraduate
Uva Wellassa University of Sri Lanka

- [GitHub](https://github.com/kavindumihiran2001)
- [LinkedIn](https://www.linkedin.com/in/kavindu-mihiran-9589a2280)

December 2026