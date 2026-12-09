# VLSM Addressing Plan

## Project Overview

The enterprise network uses Variable Length Subnet Masks
(VLSM) to efficiently allocate IPv4 addresses to three
departments from the 192.168.10.0/24 address block.

## Department Requirements

| Department | Required End Devices | VLAN |
|---|---:|---:|
| HR | 50 | 10 |
| Finance | 25 | 20 |
| IT | 10 | 30 |

## Subnet Allocation

| Department | Network | Subnet Mask | Usable Hosts |
|---|---|---|---:|
| HR | 192.168.10.0/26 | 255.255.255.192 | 62 |
| Finance | 192.168.10.64/27 | 255.255.255.224 | 30 |
| IT | 192.168.10.96/28 | 255.255.255.240 | 14 |

## Gateway and Broadcast Addresses

| VLAN | Gateway | Broadcast Address |
|---|---|---|
| 10 | 192.168.10.1 | 192.168.10.63 |
| 20 | 192.168.10.65 | 192.168.10.95 |
| 30 | 192.168.10.97 | 192.168.10.111 |

## DHCP Allocation

| Department | DHCP Range | Client Capacity |
|---|---|---:|
| HR | 192.168.10.2 - 192.168.10.62 | 61 |
| Finance | 192.168.10.66 - 192.168.10.94 | 29 |
| IT | 192.168.10.99 - 192.168.10.110 | 12 |

## Infrastructure Address

Switch Management IP: 192.168.10.98/28

## Observed DHCP Allocations

- HR: 192.168.10.2, 192.168.10.3
- Finance: 192.168.10.66, 192.168.10.67
- IT: 192.168.10.99, 192.168.10.100

## Address Utilization

- Total address block: 256 addresses
- Allocated subnet blocks: 112 addresses
- Unallocated addresses: 144
- Unallocated range: 192.168.10.112 - 192.168.10.255

## Evidence

![DHCP Bindings](../screenshots/07-dhcp-bindings.png)

![Routing Table](../screenshots/05-routing-table.png)