# Network Security Policy

## Objective

Implement departmental access restrictions using
extended IPv4 Access Control Lists (ACLs).

## Access Policy

| Source | HR | Finance | IT |
|---|---|---|---|
| HR | Allow | Deny | Allow |
| Finance | Deny | Allow | Allow |
| IT | Allow | Allow | Allow |

## Wildcard Masks

| Department | Network | Wildcard Mask |
|---|---|---|
| HR | 192.168.10.0/26 | 0.0.0.63 |
| Finance | 192.168.10.64/27 | 0.0.0.31 |
| IT | 192.168.10.96/28 | 0.0.0.15 |

## HR ACL

ip access-list extended HR-ACL
 deny ip 192.168.10.0 0.0.0.63 192.168.10.64 0.0.0.31
 permit ip any any

## Finance ACL

ip access-list extended FINANCE-ACL
 deny ip 192.168.10.64 0.0.0.31 192.168.10.0 0.0.0.63
 permit ip any any

## Interface Assignment

- GigabitEthernet0/0.10: HR-ACL inbound
- GigabitEthernet0/0.20: FINANCE-ACL inbound

## Security Limitations

The configuration implements basic departmental
IP traffic filtering.

It does not provide stateful firewall inspection.
Traffic between IT and the other departments
is permitted in both directions.

## Verification

![ACL Configuration](../screenshots/13-acl-configuration.png)

![HR ACL Test](../screenshots/14-hr-acl-test.png)

![Finance ACL Test](../screenshots/15-finance-acl-test.png)

![IT Access Test](../screenshots/16-it-access-test.png)