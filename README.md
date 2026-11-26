# CCNA Project 2: Secure HQ and Branch Network

![Cisco IOS](https://img.shields.io/badge/Cisco-IOS-1BA0D7)
![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-8.2.2-orange)
![Routing](https://img.shields.io/badge/Routing-OSPF-green)
![Security](https://img.shields.io/badge/Security-Port%20Security%20%7C%20ACL%20%7C%20SSH-red)

A Cisco Packet Tracer network for **NovaTech** (`novatech.local`): a headquarters with three departments, a branch office over a serial WAN link, central network services and switch-level security.

![Network topology](images/topology.svg)

## At a Glance

| Routers | Switches | Servers | PCs | Cloud | Links |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 2 | 5 | 1 | 8 | 1 | 16 |

## Features

| Technology | Where | Purpose |
|---|---|---|
| VLANs and 802.1Q trunks | HQ switches | Separate IT, Sales and Finance |
| Router-on-a-stick | R-HQ | Inter-VLAN routing |
| OSPF (area 0) | R-HQ, R-Branch | Routing between HQ and branch |
| DHCP pools | R-HQ | Addresses for HQ and branch |
| DHCP relay (`ip helper-address`) | R-Branch | Forwards branch requests to HQ |
| Extended ACL 110 | R-HQ | Restrict Sales access to IT |
| NAT overload | R-HQ | Outside access ([needs fixes](docs/improvements.md)) |
| Port security, PortFast, BPDU guard | Access ports | Protect the edge |
| SSH with local login | Both routers | Encrypted remote management |
| DNS, web and FTP | Server0 | Central services |

## Addressing Plan

### Router interfaces

| Device | Interface | IP address | Mask | Connects to |
|---|---|---|---|---|
| R-HQ | Fa0/0.10 | 10.10.10.1 | /24 | VLAN 10 |
| R-HQ | Fa0/0.20 | 10.10.20.1 | /24 | VLAN 20 |
| R-HQ | Fa0/0.30 | 10.10.30.1 | /24 | VLAN 30 |
| R-HQ | Fa1/0 | 10.10.99.1 | /24 | Server0 |
| R-HQ | Se2/0 | 192.168.1.1 | /30 | R-Branch |
| R-HQ | Se3/0 | 203.0.113.1 | /24 | Cloud0 |
| R-HQ | Lo0 | 1.1.1.1 | /32 | Router ID |
| R-Branch | Fa0/0 | 172.16.1.1 | /24 | SW-BRANCH |
| R-Branch | Se2/0 | 192.168.1.2 | /30 | R-HQ |
| R-Branch | Lo0 | 2.2.2.2 | /32 | Router ID |

Server0 uses the static address **10.10.99.10/24**.

### VLANs and DHCP

| VLAN | Department | Network | Gateway | DHCP pool | Switch | PCs |
|:---:|---|---|---|---|---|---|
| 10 | IT | 10.10.10.0/24 | 10.10.10.1 | IT-POOL | SW-IT | PC4, PC5 |
| 20 | Sales | 10.10.20.0/24 | 10.10.20.1 | SALES-POOL | SW-SALES | PC0, PC1 |
| 30 | Finance | 10.10.30.0/24 | 10.10.30.1 | FIN-POOL | SW-FIN | PC2, PC3 |
| 1 | Branch | 172.16.1.0/24 | 172.16.1.1 | BRANCH-POOL | SW-BRANCH | PC6, PC7 |

Each pool excludes the first ten addresses (.1 to .10) and hands out DNS server 10.10.99.10.

## Switch Ports

| Switch | Access ports | Trunk ports (VLANs 10, 20, 30) |
|---|---|---|
| SW-CORE | none | Fa0/1, Fa1/1, Fa2/1, Fa3/1 |
| SW-IT | Fa1/1, Fa2/1 (VLAN 10) | Fa0/1 |
| SW-SALES | Fa1/1, Fa2/1 (VLAN 20) | Fa0/1 |
| SW-FIN | Fa1/1, Fa2/1 (VLAN 30) | Fa0/1 |
| SW-BRANCH | Fa1/1, Fa2/1 (VLAN 1) | none |

See the full [cabling table](docs/cabling.md).

## Key Configuration

### Router-on-a-stick and ACL (R-HQ)

```cisco
interface FastEthernet0/0.10
 encapsulation dot1Q 10
 ip address 10.10.10.1 255.255.255.0
!
interface FastEthernet0/0.20
 encapsulation dot1Q 20
 ip address 10.10.20.1 255.255.255.0
 ip access-group 110 in
!
interface FastEthernet0/0.30
 encapsulation dot1Q 30
 ip address 10.10.30.1 255.255.255.0
!
access-list 110 permit ip 10.10.10.0 0.0.0.255 10.10.20.0 0.0.0.255
access-list 110 deny ip 10.10.20.0 0.0.0.255 10.10.10.0 0.0.0.255
access-list 110 permit ip any any
```

### DHCP and relay

```cisco
! R-HQ
ip dhcp excluded-address 172.16.1.1 172.16.1.10
ip dhcp pool BRANCH-POOL
 network 172.16.1.0 255.255.255.0
 default-router 172.16.1.1
 dns-server 10.10.99.10

! R-Branch
interface FastEthernet0/0
 ip address 172.16.1.1 255.255.255.0
 ip helper-address 192.168.1.1
```

### Port security (access ports)

```cisco
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 spanning-tree portfast
 spanning-tree bpduguard enable
```

### SSH (both routers)

```cisco
ip domain-name novatech.local
line vty 0 4
 login local
 transport input ssh
```

Device configurations are in [`configs/`](configs/), with password strings removed.

## How to Run

1. Install **Cisco Packet Tracer 8.2.2** or newer.
2. Clone the repository:
   ```bash
   git clone https://github.com/mohamed-bensakar/CCNA-Project-02.git
   ```
3. Open `CCNA-Project-02.pkt` and wait for the links to come up.
4. On each PC, check that DHCP assigned an address (`ipconfig`).
5. Follow the [verification guide](docs/verification.md).

## Known Issues

The ACL also stops IT from reaching Sales, and outside access through NAT is incomplete. Causes and fixes are in [docs/improvements.md](docs/improvements.md).

## Repository Structure

```text
CCNA-Project-02/
├── README.md
├── CCNA-Project-02.pkt
├── configs/          # running-config of every router and switch
├── docs/
│   ├── cabling.md
│   ├── verification.md
│   └── improvements.md
└── images/
    └── topology.svg
```

## Author

**Mohamed Bensakar** · Networking | Linux | Cybersecurity
GitHub: [@mohamed-bensakar](https://github.com/mohamed-bensakar)
