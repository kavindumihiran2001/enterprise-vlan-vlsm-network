# Network Testing Report

## Test Environment

- Cisco Packet Tracer
- Cisco 2911 Router
- Cisco 2960 Switch
- Six simulated client computers
- Three VLANs with VLSM subnets

## Connectivity Tests Before ACL

| Test | Expected | Reported Result |
|---|---|---|
| HR Gateway | Success | PASS |
| Finance Gateway | Success | PASS |
| IT Gateway | Success | PASS |
| Switch Management | Success | PASS |
| Intra-VLAN Communication | Success | PASS |
| Inter-VLAN Communication | Success | PASS |

## Security Tests After ACL

| Source | Destination | Expected | Reported Result |
|---|---|---|---|
| HR | HR | Allow | PASS |
| HR | Finance | Deny | PASS |
| HR | IT | Allow | PASS |
| Finance | Finance | Allow | PASS |
| Finance | HR | Deny | PASS |
| Finance | IT | Allow | PASS |
| IT | HR | Allow | PASS |
| IT | Finance | Allow | PASS |
| IT | Switch Management | Allow | PASS |

## DHCP Verification

Six automatic DHCP allocations were observed
after resolving the router subinterface issue.

DHCP functionality was reported successful
following ACL implementation.

## Evidence

- [Intra-VLAN Test](../screenshots/11-intra-vlan-test.png)
- [Inter-VLAN Test](../screenshots/12-inter-vlan-test.png)
- [HR ACL Test](../screenshots/14-hr-acl-test.png)
- [Finance ACL Test](../screenshots/15-finance-acl-test.png)
- [IT Access Test](../screenshots/16-it-access-test.png)
- [ACL Counters](../screenshots/17-acl-match-counters.png)
- [DHCP Retest](../screenshots/18-dhcp-retest.png)

## Conclusion

The simulated network was reported to meet
the departmental connectivity and access
control requirements.