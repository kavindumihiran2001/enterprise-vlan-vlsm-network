# Network Troubleshooting Report

## Incident INC-001

### Issue

DHCP address allocation failed in the Finance
and IT departments, while DHCP worked correctly
in the HR department.

### Symptoms

- HR DHCP pool: 2 leased addresses
- Finance DHCP pool: 0 leased addresses
- IT DHCP pool: 0 leased addresses
- Router subinterfaces for VLANs 20 and 30
  displayed unassigned IP addresses.

### Diagnostic Commands

- show ip interface brief
- show ip dhcp pool
- show running-config
- show interfaces trunk
- show vlan brief

### Root Cause

The Finance and IT router subinterfaces were
missing their IEEE 802.1Q encapsulation settings
and gateway IP addresses.

The switch VLAN assignments, trunk configuration,
and DHCP pool network settings were verified.

### Corrective Action

interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.10.65 255.255.255.224
 exit

interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.10.97 255.255.255.240
 exit

### Verification Results

| Metric | Before | After |
|---|---:|---:|
| HR DHCP leases | 2 | 2 |
| Finance DHCP leases | 0 | 2 |
| IT DHCP leases | 0 | 2 |
| Total DHCP leases | 2 | 6 |
| Configured VLAN gateway IPs | 1 | 3 |

### Final Status

RESOLVED

All three router subinterfaces became operational
with their correct gateway IP addresses.

Six automatic DHCP bindings were verified.

### Evidence

![Before Troubleshooting](../screenshots/19-troubleshooting-before.png)

![After Troubleshooting](../screenshots/20-troubleshooting-after.png)

![DHCP Bindings](../screenshots/07-dhcp-bindings.png)

## Lessons Learned

- An operational interface does not necessarily
  indicate a complete Layer 3 configuration.
- Verify VLAN encapsulation and gateway addressing.
- Check DHCP pools before modifying them.
- Use diagnostic evidence to identify the root cause.
- Retest services after applying corrective changes.