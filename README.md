# 🔀 Cisco Lab: RIP V2 ↔ OSPF Redistribution

> **Tools:** Cisco Packet Tracer · RIP V2 · OSPF Area 0 · Bidirectional Redistribution · ASBR · O E1 Routes · R Routes · SSH · Router-on-a-Stick · 8 VLANs · DHCP Server · HTTP Server · Port Security

---

## 📌 Project Overview

**Project** implements **bidirectional redistribution between RIP V2 and OSPF** on a single ASBR. The ISP router (Router6) runs both protocols simultaneously — redistributing OSPF routes into RIP (creating `R [120/5]`) and RIP routes into OSPF (creating `O E1 [110/84]`). Eight VLANs across two protocol domains achieve full cross-protocol connectivity.

---

## 🗺️ Network Topology

![Network topology](screenshots/topology.png)

```
RIP Domain:                          OSPF Domain (Area 0):
  BRANCH-A → VLAN 10, 20              BRANCH-C → VLAN 50, 60
  BRANCH-B → VLAN 30, 40              BRANCH-D → VLAN 70, 80
  Router5 (RIP Hub)                   SERVER-ROOM → DHCP + HTTP
       │                                    │
   100.1–2.1.0                         100.3–4.1.0
       │  1.1.1.0/24                 2.1.1.0/24  │
       └──────────┬──────────────────────────────┘
                  │
            ISP (Router6)
              *** ASBR ***
           RIP V2 + OSPF 1
           SSH: 1.1.1.1
```

### Router Role Table

| Router | Hostname | Protocol | Role |
|---|---|---|---|
| Router6 | ISP | **RIP V2 + OSPF 1** | **ASBR** |
| Router5 | RIP Hub | RIP V2 | Connects RIP branches to ISP |
| Router4 | BRANCH-A | RIP V2 | VLAN 10, 20 |
| Router0 | BRANCH-B | RIP V2 | VLAN 30, 40 |
| Router2 | BRANCH-C | OSPF Area 0 | VLAN 50, 60 |
| Router1 | BRANCH-D | OSPF Area 0 | VLAN 70, 80 |
| Router3 | SERVER-ROOM | OSPF Area 0 | DHCP + HTTP |

---

## 🔀 Redistribution Deep Dive

### What Changes at an ASBR

| | Without Redistribution | With Redistribution |
|---|---|---|
| RIP branch → OSPF branch | ❌ | ✅ via ASBR |
| Route in OSPF table | Not present | `O E1 [110/84]` |
| Route in RIP table | Not present | `R [120/5]` |
| AD for external OSPF | — | 110 |
| Who generates Type 5 LSA | — | **ASBR** |

### RIP Metric Seed

RIP uses hop count. When OSPF routes enter RIP they have no hop count — you provide it with `metric 5`. Every redistributed OSPF route appears in RIP tables as 5 hops from the ASBR.

### O E1 vs O E2

| | O E1 (metric-type 1) | O E2 (metric-type 2, default) |
|---|---|---|
| Cost | External + internal OSPF cost | External cost only (fixed) |
| Changes with hops | Yes — accumulates | No — stays fixed |
| This lab | **Yes — metric-type 1** | — |

---

## ⚙️ Full Configuration

### ISP (Router6) — ASBR

```cisco
! OSPF → RIP
ISP(config)#router rip
ISP(config-router)#version 2
ISP(config-router)#network 1.1.1.0
ISP(config-router)#redistribute ospf 1 metric 5

! RIP → OSPF
ISP(config)#router ospf 1
ISP(config-router)#network 1.1.1.0 0.0.0.255 area 0
ISP(config-router)#network 2.1.1.0 0.0.0.255 area 0
ISP(config-router)#network 10.1.1.0 0.0.0.255 area 0
ISP(config-router)#network 20.1.1.0 0.0.0.255 area 0
ISP(config-router)#redistribute rip metric 20 metric-type 1 subnets

! SSH
ISP(config)#ip domain-name khan.com
ISP(config)#crypto key generate rsa
ISP(config)#enable secret maaz
ISP(config)#username user1 privilege 15 secret user1
ISP(config)#line vty 0 1
ISP(config-line)#login local
ISP(config-line)#transport input ssh
```

### BRANCH-A (Router4) — RIP V2 + Router-on-a-Stick

```cisco
router rip
 version 2
 no auto-summary
 network 192.168.1.0
 network 192.168.2.0
 network 100.1.1.0

interface fastEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.1.1 255.255.255.0
 ip helper-address 10.1.1.2

interface fastEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.2.1 255.255.255.0
 ip helper-address 10.1.1.2
```

### BRANCH-C (Router2) — OSPF Area 0

```cisco
router ospf 1
 network 192.168.5.0 0.0.0.255 area 0
 network 192.168.6.0 0.0.0.255 area 0
 network 1.1.1.0 0.0.0.255 area 0
 network 2.1.1.0 0.0.0.255 area 0
```

### SW-2 — Port Security

```cisco
interface range fastEthernet 0/1-2
 switchport port-security
 switchport port-security mac-address sticky
 switchport port-security maximum 1
 switchport port-security violation shutdown
```

---

## 📊 Routing Table Analysis

### ISP `show ip route` — Both R and O

```
C    1.1.1.0  directly connected, Serial2/0
C    2.1.1.0  directly connected, Serial3/0
C    10.1.1.0 directly connected, FastEthernet0/0
C    20.1.1.0 directly connected, FastEthernet1/0

R    100.1.1.0  [120/1] via 1.1.1.1, Serial2/0
R    100.2.1.0  [120/1] via 1.1.1.1, Serial2/0
R    192.168.1.0/24 [120/2] via 1.1.1.1    ← BRANCH-A VLAN 10
R    192.168.2.0/24 [120/2] via 1.1.1.1    ← BRANCH-A VLAN 20
R    192.168.3.0/24 [120/2] via 1.1.1.1    ← BRANCH-B VLAN 30
R    192.168.4.0/24 [120/2] via 1.1.1.1    ← BRANCH-B VLAN 40

O    100.3.1.0  [110/65] via 2.1.1.1, Serial3/0
O    100.4.1.0  [110/65] via 2.1.1.1, Serial3/0
O    192.168.6.0/24 [110/66] via 2.1.1.1   ← BRANCH-C VLAN 60
O    192.168.7.0/24 [110/66] via 2.1.1.1   ← BRANCH-D VLAN 70
O    192.168.8.0/24 [110/66] via 2.1.1.1   ← BRANCH-D VLAN 80
```

### Router5 `show ip route` — R with seed metric

```
R    2.1.1.0   [120/5] via 1.1.1.2   ← OSPF WAN — metric = seed 5
R    10.1.1.0  [120/1] via 1.1.1.2   ← DHCP Server
R    20.1.1.0  [120/1] via 1.1.1.2   ← HTTP Server
R    100.3.1.0 [120/5] via 1.1.1.2   ← BRANCH-C link
R    192.168.6.0/24 [120/5] via 1.1.1.2  ← BRANCH-C VLAN 60
R    192.168.7.0/24 [120/5] via 1.1.1.2  ← BRANCH-D VLAN 70
```

`[120/5]` = AD 120 (RIP), metric 5 hops (seed). ✅

### BRANCH-D `show ip route` — O E1

```
O E1  1.1.1.0    [110/84] via 2.1.1.2   ← RIP WAN
O E1  10.1.1.0   [110/84] via 2.1.1.2   ← DHCP Server
O E1  20.1.1.0   [110/84] via 2.1.1.2   ← HTTP Server
O E1  192.168.1.0 [110/84] via 2.1.1.2  ← BRANCH-A VLAN 10
O E1  192.168.3.0 [110/84] via 2.1.1.2  ← BRANCH-B VLAN 30
O     192.168.6.0 [110/2]  native OSPF
O     192.168.7–8.0 [110/66] native OSPF
```

`[110/84]` = AD 110 (OSPF), cost 84 = 20 (seed) + 64 (serial hop — metric-type 1 accumulates). ✅

### ISP `show ip ospf neighbor`

```
Neighbor ID    Pri   State     Dead Time   Address    Interface
100.4.1.1       0    FULL/ -   00:00:36    2.1.1.1    Serial3/0
```

OSPF FULL state. ✅

### BRANCH-C `show ip ospf`

```
Routing Process "ospf 1" with ID 192.168.6.1
Number of external LSA 9.
Area BACKBONE(0):
  Number of interfaces in this area is 2
  SPF algorithm executed 10 times
  Number of LSA 6.
```

9 External LSAs = 9 Type 5 LSAs generated by ASBR for redistributed RIP prefixes. ✅

---

## 🌐 DHCP — 8 VLANs Across Both Domains

| Pool | Gateway | DNS | Domain |
|---|---|---|---|
| VLAN 10 | 192.168.1.1 | 8.8.8.8 | RIP |
| VLAN 20 | 192.168.2.1 | 8.8.8.8 | RIP |
| VLAN 30 | 192.168.3.1 | 8.8.8.8 | RIP |
| VLAN 40 | 192.168.4.1 | 8.8.8.8 | RIP |
| VLAN 50 | 192.168.5.1 | 8.8.8.8 | OSPF |
| VLAN 60 | 192.168.6.1 | 8.8.8.8 | OSPF |
| VLAN 70 | 192.168.7.1 | 8.8.8.8 | OSPF |
| VLAN 80 | 192.168.8.1 | 8.8.8.8 | OSPF |

---

## 🖥️ HTTP Server — "RIP AND OSPF"

```
PC6 (OSPF VLAN 70) → http://20.1.1.2 → "RIP AND OSPF" ✅
```

---

## 🔒 Port Security — SW-2

```
Fa0/1   1   1   1   Shutdown  ← secure-shutdown ⚠️
Fa0/2   1   1   1   Shutdown  ← secure-shutdown ⚠️
```

Both sticky MACs learned and locked. Violation count = 1 each. ✅

---

## ✅ Verification Commands

```cisco
show ip route                          ! R + O + O E1 + C
show ip route ospf                     ! OSPF routes including O E1
show ip route rip                      ! RIP routes including redistributed
show ip ospf neighbor                  ! FULL state confirmation
show ip ospf 1                         ! External LSA count — ASBR proof
show ip rip database                   ! RIP database with redistributed entries
show ssh                               ! SSH session verification
show port-security                     ! Violation status
show port-security interface fa0/1     ! Per-port sticky MAC detail
```

---

## 📁 Repository Structure

```
📦 Project-124-RIP-OSPF-Redistribution/
├── 📄 README.md
├── 📁 screenshots/
│   ├── topology.png
│   ├── branch-c-ospf-detail.png
│   ├── branch-d-oe1-routes.png
│   ├── cross-protocol-ping.png
│   ├── http-rip-and-ospf.png
│   ├── isp-show-ip-route.png
│   └── router5-rip-hub.png
└── 📄 Project124.pkt
```

---

## 📸 Screenshots

**Branch c OSPF detail**

![Branch c OSPF detail](screenshots/branch-c-ospf-detail.png)

**Branch d oe1 routes**

![Branch d oe1 routes](screenshots/branch-d-oe1-routes.png)

**Cross protocol ping**

![Cross protocol ping](screenshots/cross-protocol-ping.png)

**HTTP RIP and OSPF**

![HTTP RIP and OSPF](screenshots/http-rip-and-ospf.png)

**ISP show IP route**

![ISP show IP route](screenshots/isp-show-ip-route.png)

**Router5 RIP hub**

![Router5 RIP hub](screenshots/router5-rip-hub.png)

---

## 👤 Author

**Maaz Khan** · CCNA Certified · NOC Engineer
📍 Lower Dir, KPK, Pakistan · Cisco ID: CSCO15140445
🔗 [LinkedIn](https://linkedin.com/in/maazkhanms) · GitHub: github.com/maazkhan

---

> *"RIP counts hops. OSPF calculates cost. Redistribution makes them speak the same language."*
