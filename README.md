# Packet Tracer – Basic Device Configuration (ID: 111)

## Overview
This lab demonstrates basic Cisco IOS configuration on a router (`Floor14`) and a Layer 2 switch (`Room-146`) connecting two dual-stack (IPv4/IPv6) local area networks. The goal is to establish full end-to-end IPv4 and IPv6 connectivity across all hosts and network devices.

---

## Objectives
* Complete the network documentation (Addressing Table).
* Perform basic device configurations on a router and a switch (`Floor14` and `Room-146`).
* Configure dual-stack (IPv4 and IPv6) addressing on router interfaces and end hosts.
* Document all active interfaces with descriptive labels.
* Verify end-to-end connectivity and troubleshoot any issues.

---

## Completed Addressing Table

| Device | Interface | IP Address / Prefix | Default Gateway |
| :--- | :--- | :--- | :--- |
| **Floor14** | G0/0 | `172.14.5.1/24` | N/A |
| **Floor14** | G0/0 | `2001:DB8:CAFE:1::1/64` | N/A |
| **Floor14** | G0/0 | `FE80::1` *(Link-Local)* | N/A |
| **Floor14** | G0/1 | `172.14.10.1/24` | N/A |
| **Floor14** | G0/1 | `2001:DB8:CAFE:2::1/64` | N/A |
| **Floor14** | G0/1 | `FE80::2` *(Link-Local)* | N/A |
| **Room-145** | VLAN 1 | `172.14.5.35/24` | `172.14.5.1` |
| **Room-146** | VLAN 1 | `172.14.10.35/24` | `172.14.10.1` |
| **Manager-A** | NIC | `172.14.5.50/24` | `172.14.5.1` |
| **Manager-A** | NIC | `2001:DB8:CAFE:1::50/64` | `FE80::1` |
| **Reception-A** | NIC | `172.14.5.60/24` | `172.14.5.1` |
| **Reception-A** | NIC | `2001:DB8:CAFE:1::60/64` | `FE80::1` |
| **Manager-B** | NIC | `172.14.10.50/24` | `172.14.10.1` |
| **Manager-B** | NIC | `2001:DB8:CAFE:2::50/64` | `FE80::2` |
| **Reception-B** | NIC | `172.14.10.60/24` | `172.14.10.1` |
| **Reception-B** | NIC | `2001:DB8:CAFE:2::60/64` | `FE80::2` |

> **Note:** `Room-145` is locked/inaccessible in this activity, and switch `VLAN 1` interfaces will not be reachable over IPv6.

---

## Configuration Guide

### 1. Router Configuration (`Floor14`)
```ios
enable
configure terminal

! Hostname and Security
hostname Floor14
enable secret class
service password-encryption
banner motd # Authorized Access Only! #

! Console and VTY Lines
line console 0
 password cisco
 login
exit
line vty 0 15
 password cisco
 login
exit

! Enable IPv6 Routing
ipv6 unicast-routing

! Interface GigabitEthernet0/0 (Room-145 LAN)
interface GigabitEthernet0/0
 description Connection to Room-145 LAN
 ip address 172.14.5.1 255.255.255.0
 ipv6 address 2001:DB8:CAFE:1::1/64
 ipv6 address FE80::1 link-local
 no shutdown
exit

! Interface GigabitEthernet0/1 (Room-146 LAN)
interface GigabitEthernet0/1
 description Connection to Room-146 LAN
 ip address 172.14.10.1 255.255.255.0
 ipv6 address 2001:DB8:CAFE:2::1/64
 ipv6 address FE80::2 link-local
 no shutdown
exit

! Save Configuration
end
copy running-config startup-config
```

### 2. Switch Configuration (`Room-146`)
```ios
enable
configure terminal

! Hostname and Security
hostname Room-146
enable secret class
service password-encryption
banner motd # Authorized Access Only! #

! Console and VTY Lines
line console 0
 password cisco
 login
exit
line vty 0 15
 password cisco
 login
exit

! Management Interface (VLAN 1)
interface vlan 1
 description Management Interface for Room-146
 ip address 172.14.10.35 255.255.255.0
 no shutdown
exit
ip default-gateway 172.14.10.1

! Save Configuration
end
copy running-config startup-config
```

### 3. Host Configuration
On each PC (`Manager-A`, `Reception-A`, `Manager-B`, `Reception-B`), open **Desktop > IP Configuration** and enter the corresponding **IPv4 Default Gateway**, **IPv6 Address**, **Prefix Length (`/64`)**, and **IPv6 Default Gateway** from the Addressing Table above.

---

## Verification & Troubleshooting
* **Check Interface Status & Descriptions:**
  * `show ip interface brief`
  * `show ipv6 interface brief`
  * `show interfaces description`
* **Common Issues to Check:**
  * Missing `ipv6 unicast-routing` on `Floor14` (prevents inter-VLAN/inter-LAN IPv6 routing).
  * Missing `no shutdown` on `Floor14` (`G0/0`, `G0/1`) or `Room-146` (`VLAN 1`).
  * Missing IPv4 default gateway on `Room-146` (`ip default-gateway 172.14.10.1`) or on the PC hosts.
  * Missing `description` statements on `G0/0`, `G0/1`, or `VLAN 1`.
