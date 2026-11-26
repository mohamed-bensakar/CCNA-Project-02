# Known Issues and Planned Fixes

These changes are **not yet applied** to the `.pkt` file or to `configs/`.

## 1. ACL 110 blocks IT-to-Sales traffic

ACL 110 filters traffic arriving from Sales. When IT pings Sales, the reply comes from Sales toward IT and matches the `deny` line. The first `permit` line never matches on this interface.

To let IT reach Sales while Sales still cannot start connections to IT:

```cisco
no access-list 110
access-list 110 permit icmp 10.10.20.0 0.0.0.255 10.10.10.0 0.0.0.255 echo-reply
access-list 110 permit tcp 10.10.20.0 0.0.0.255 10.10.10.0 0.0.0.255 established
access-list 110 deny ip 10.10.20.0 0.0.0.255 10.10.10.0 0.0.0.255
access-list 110 permit ip any any
```

## 2. NAT does not cover the VLANs

`ip nat inside` is on the physical interface `Fa0/0`, but not on the subinterfaces that carry the IP addresses.

```cisco
interface FastEthernet0/0.10
 ip nat inside
interface FastEthernet0/0.20
 ip nat inside
interface FastEthernet0/0.30
 ip nat inside
```

## 3. No route to the outside

R-HQ has no default route, and nothing is connected behind Cloud0. Replace the cloud with an ISP router at 203.0.113.2, then on R-HQ:

```cisco
ip route 0.0.0.0 0.0.0.0 203.0.113.2
router ospf 1
 default-information originate
```

## 4. NTP and syslog are not used

Server0 offers both services, but the routers do not point to it.

```cisco
ntp server 10.10.99.10
logging 10.10.99.10
service timestamps log datetime msec
```

## 5. Further hardening

- Add `enable secret` and local login on all switches.
- Use different passwords for privileged mode and the admin user.
- Set `ip ssh version 2` on both routers.
- Shut down unused interfaces and use a dedicated management VLAN.
