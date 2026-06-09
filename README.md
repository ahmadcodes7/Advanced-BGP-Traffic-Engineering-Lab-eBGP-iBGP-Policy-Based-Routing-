# 🌐 Advanced BGP Traffic Engineering Lab (eBGP, iBGP & Policy-Based Routing)

## 📘 Overview

This GNS3 lab demonstrates advanced BGP traffic engineering concepts in a multi-homed enterprise environment. The topology consists of three autonomous systems interconnected through multiple eBGP links while AS 112 uses EIGRP internally to provide reachability between border routers.

The primary objective is to control both **outbound traffic (traffic leaving AS 112)** and **inbound traffic (traffic entering AS 112)** using BGP path manipulation techniques.

The lab showcases:

* eBGP and iBGP operation
* Multi-homed enterprise design
* Policy-Based Routing (PBR)
* Local Preference
* AS Path Prepending
* Primary and Backup Exit Points
* Traffic Engineering
* Redundant WAN Connectivity

---

# 📸 Topology

![Network Topology](topology.png)
---

# 🎯 Lab Objectives

* Configure eBGP sessions between AS 112 and external autonomous systems.
* Configure iBGP between all BGP-speaking routers inside AS 112.
* Implement Policy-Based Routing (PBR) for traffic steering.
* Configure primary and backup exit points.
* Control outbound traffic using Local Preference.
* Control inbound traffic using AS Path Prepending.
* Provide WAN redundancy.
* Verify path selection during primary-link failures.

---

# 🏗️ Autonomous Systems

## ASN 112 (Enterprise Network)

Internal Routing Protocol:

```text
EIGRP 100
```

### Internal Routers

| Router | Function        |
| ------ | --------------- |
| R2     | ISP Edge Router |
| R3     | ISP Edge Router |
| R4     | ISP Edge Router |
| R5     | Core Router     |
| R6     | ISP Edge Router |
| R7     | ISP Edge Router |
| R8     | ISP Edge Router |

---

## ASN 113

External Service Provider

### Advertised Networks

```text
101.0.0.0/8
111.0.0.0/8
```

Connected through:

```text
R1 ↔ R2
R1 ↔ R3
R1 ↔ R4
```

---

## ASN 114

External Service Provider

### Advertised Networks

```text
192.168.11.0/24
```

Connected through:

```text
R9 ↔ R6
R9 ↔ R7
R9 ↔ R8
```

---

# 🔹 BGP Design

## eBGP Peerings

### Left Side

```text
R1 (AS113) ↔ R2 (AS112)
R1 (AS113) ↔ R3 (AS112)
R1 (AS113) ↔ R4 (AS112)
```

### Right Side

```text
R9 (AS114) ↔ R6 (AS112)
R9 (AS114) ↔ R7 (AS112)
R9 (AS114) ↔ R8 (AS112)
```

---

## iBGP Design

All BGP routers inside AS112 exchange routes through iBGP.

```text
R2
R3
R4
R6
R7
R8
```

share BGP information internally while EIGRP provides next-hop reachability.

---

# 🚦 Traffic Engineering Requirements

## Outbound Traffic Policy (AS112 → AS114)

Traffic destined for ASN 114 should leave AS112 using the following preference order.

### Primary Exit

```text
R6 → R9
```

This link is configured as:

```text
ETO (Entire Traffic Out)
```

All outbound traffic from AS112 toward ASN114 should prefer R6.

---

### Secondary Exit

```text
R8 → R9
```

Used only if R6 path becomes unavailable.

---

### Tertiary Exit

```text
R7 → R9
```

Used only when both R6 and R8 fail.

---

## Implementation

Using Local Preference:

```text
R6 = Local Preference 300
R8 = Local Preference 200
R7 = Local Preference 100
```

Result:

```text
R6 preferred
↓
R8 backup
↓
R7 backup
```

---

# 🚦 Inbound Traffic Policy (ASN114 → ASN112)

Traffic entering AS112 from ASN114 should follow:

### Preferred Path

```text
R9 → R7
```

(TI Circuit)

---

### Secondary Path

```text
R9 → R8
```

(ETO Backup)

---

### Least Preferred Path

```text
R9 → R6
```

(ETO)

---

## Implementation

Using AS Path Prepending

### R7

No prepending

```text
AS112
```

Most attractive path.

---

### R8

Medium preference

```text
AS112 AS112
```

---

### R6

Lowest preference

```text
AS112 AS112 AS112
```

---

Result:

```text
Incoming Traffic

R9
 ↓
R7 (Preferred)

If failure

R9
 ↓
R8

If failure

R9
 ↓
R6
```

---

# 🔹 Traffic Engineering Requirements (AS113 Side)

Similar policy is implemented toward ASN113.

## Outbound Traffic

Preferred Exit:

```text
R2 → R1
```

ETO Circuit

````

Backup:

```text
R3 → R1
````

TI Circuit

Backup:

```text
R4 → R1
```

RTO Circuit

---

## Inbound Traffic

Traffic entering AS112 from ASN113 should prefer:

```text
R3
```

Then:

```text
R2
```

Then:

```text
R4
```

Achieved using AS Path Prepending.

---

# 🔹 Policy Based Routing (PBR)

PBR is used to override normal routing decisions for selected traffic.

Example use cases:

* Force business-critical traffic through TI links.
* Direct application traffic through ETO links.
* Provide deterministic WAN utilization.
* Override routing table decisions.

Example:

```cisco
route-map BUSINESS permit 10
 match ip address 101
 set ip next-hop <preferred-next-hop>

interface FastEthernet0/0
 ip policy route-map BUSINESS
```

---

# 🧪 Verification Commands

## BGP

```cisco
show ip bgp summary

show ip bgp

show ip bgp neighbors

show ip route bgp
```

---

## EIGRP

```cisco
show ip eigrp neighbors

show ip eigrp topology
```

---

## Policy-Based Routing

```cisco
show route-map

show ip policy

show access-lists
```

---

# ✅ Expected Results

### Outbound Traffic

```text
AS112 → ASN114

Primary:
R6 → R9

Backup:
R8 → R9

Backup:
R7 → R9
```

---

### Inbound Traffic

```text
ASN114 → AS112

Primary:
R9 → R7

Backup:
R9 → R8

Backup:
R9 → R6
```

---

### ASN113 Side

Outbound:

```text
R2 → R1
```

Backup:

```text
R3 → R1
```

Backup:

```text
R4 → R1
```

Inbound:

```text
R1 → R3
```

Backup:

```text
R1 → R2
```

Backup:

```text
R1 → R4
```

---

# 🛠 Technologies Used

* Cisco IOS
* GNS3
* eBGP
* iBGP
* EIGRP
* Policy Based Routing (PBR)
* Local Preference
* AS Path Prepending
* Route Maps
* Prefix Lists
* Access Lists
* Traffic Engineering

---

# 🎓 Key Learning Outcomes

* Understanding eBGP and iBGP interaction.
* Designing multi-homed enterprise networks.
* Implementing outbound traffic engineering using Local Preference.
* Implementing inbound traffic engineering using AS Path Prepending.
* Using PBR for application-based forwarding decisions.
* Building primary and backup WAN architectures.
* Verifying BGP path selection and failover behavior.
* Understanding real-world ISP traffic engineering practices.

---

**Platform:** GNS3
**Focus:** eBGP, iBGP, PBR, Local Preference, AS Path Prepending, Traffic Engineering, Multi-Homed BGP Design

---

## 👤 Author

**Ahmad07**

Network Engineer


[LinkedIn](https://www.linkedin.com/in/bakhtiyark)
