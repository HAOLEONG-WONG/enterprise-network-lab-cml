<div align="center">

# 🌐 Enterprise Network Lab

### A hybrid virtual + physical dual-stack enterprise network: campus switching, ISP peering, VPN and SDN

![Cisco CML](https://img.shields.io/badge/Cisco-CML-1BA0D7?logo=cisco&logoColor=white)
![Hybrid](https://img.shields.io/badge/Lab-Virtual%20%2B%20Physical-purple)
![IPv6](https://img.shields.io/badge/IPv4%20%2B%20IPv6-Dual--Stack-blue)
![Routing](https://img.shields.io/badge/Routing-OSPF%20%7C%20BGP-green)
![Security](https://img.shields.io/badge/Security-ACL%20%7C%20IPsec%20%7C%20DAI-red)
![SDN](https://img.shields.io/badge/SDN-Mininet%20%7C%20OpenFlow-orange)

</div>

---

## 📌 About the Project

A 10-lab project where I built a small but realistic **enterprise network**, adding one layer at a time: switching, redundancy, routing, internet access, security, VPN, monitoring, and finally **Software-Defined Networking**.

It is a **hybrid lab**: the internal network (routers and switches) runs **virtually in Cisco CML**, and connects to a **physical Cisco 2911 router acting as the ISP** in a real campus lab. Everything runs on **both IPv4 and IPv6**.

> 📄 **Full documentation (159 pages):** [`docs/Project_Documentation.pdf`](docs/Project_Documentation.pdf)

## 🗺️ Topology

![Network Topology](docs/topology.png)

## 🖥️ Lab Environment

| Layer | Platform | Used for |
|---|---|---|
| Virtual network | Cisco CML on <VMware / VirtualBox> | Routers, switches and end hosts |
| SDN lab | Mininet VM on <VirtualBox / VMware> | Lab 10 OpenFlow topology |
| Physical | Cisco 2911 router, Windows 10 lab PC | ISP router, SNMP/Syslog monitoring |

## 🏢 Real-World Scenario

Imagine a company with a head office and a small branch:

- **Employees** sit in separate departments (VLANs) and must stay online even if a switch or router fails.
- **Public-facing servers** live in a **DMZ**, isolated from the internal network.
- **Guests / private devices** are hidden behind **NAT**.
- The company connects to the **internet through a real ISP router** using BGP, and links to a partner site with a **secure VPN tunnel**.
- The IT team needs **monitoring, logs and time sync** to keep it running.
- Later, the company experiments with **SDN** to control exactly which path each type of traffic takes.

This project builds and tests every part of that story.

## ✨ Highlights

| | |
|---|---|
| 🔁 **High availability** | EtherChannel + HSRP + dual core switches, so no single point of failure |
| 🧭 **Smart routing** | Multi-area OSPF inside, eBGP to the ISPs outside |
| 🛡️ **Defence in depth** | Switch security, authenticated routing, edge ACLs, DMZ policy |
| 🔐 **Secure connectivity** | GRE tunnel and IPsec site-to-site VPN, SSH with AAA |
| 📊 **Operations ready** | NTP, Syslog, SNMPv3, LLDP, iperf3 testing |
| 🔌 **Hybrid virtual + physical** | CML devices peering with a real Cisco 2911 ISP router over BGP |
| 🧪 **SDN path control** | OpenFlow rules to steer ping, HTTP and host-to-host traffic |

## 🧰 Tools

`Cisco CML` (IOL, IOL-L2, IOSv-L2) · `Physical Cisco 2911 ISR` · `VMware` · `VirtualBox` · `Mininet` · `Open vSwitch` · `OpenFlow` · `iperf3` · `draw.io` · `Git & GitHub`

## 🛠️ Techniques & Skills

| Area | What I practised |
|---|---|
| **Switching** | VLANs, VTP, trunking, EtherChannel (LACP), STP tuning |
| **Redundancy** | HSRPv2 for IPv4 and IPv6, floating static routes |
| **Routing** | OSPFv2/v3 (multi-area), eBGP, route origination, NAT/PAT |
| **Security** | ACLs (IPv4/IPv6), anti-spoofing, port security, DHCP snooping, DAI, BPDU Guard, OSPF MD5 |
| **VPN** | GRE, IPsec (IKE + ESP) |
| **Services** | DHCP relay, NTP, Syslog, SNMPv3, LLDP |
| **SDN** | OpenFlow flow rules, per-flow path control in Mininet |
| **Integration** | Connecting a virtual CML network to physical hardware |
| **General** | Troubleshooting, network documentation, baselining, IP planning |


## 🧩 Project Journey

| Lab | Focus |
|:--:|---|
| 2 | VLANs and trunking |
| 3 | Redundancy (EtherChannel, HSRP) |
| 4 | OSPF routing with authentication |
| 5 | NAT and BGP to the ISP |
| 6 | Switch security, DHCP, SSH |
| 7 | ACLs and DMZ |
| 8 | GRE and IPsec VPN |
| 9 | NTP, Syslog, SNMP, performance tests |
| 10 | SDN with Mininet and OpenFlow |

## 🧪 Lab 10: SDN Highlight

A 5-switch, 4-host Mininet network where traffic type decides the path:

| Traffic | Path |
|---|---|
| H1 → H4 ping | vSwitch1 → 4 → 3 → 5 |
| H1 → H4 HTTP | vSwitch1 → 2 → 5 |
| H2 ↔ H3 (all) | vSwitch3 → 4 → 5 → 2 |

## 💡 Key Takeaways

- Redundancy has to be designed at **every layer** (links, switches, gateways, routing).
- **Security is layered**: no single feature protects a network on its own.
- IPv6 needs its own planning and its own security rules, not just a copy of IPv4.
- Good **documentation and verification** matter as much as the configuration.
- **Virtual and physical networks can be combined**, but the real device needs matching addressing, routing and security settings.
- **SDN** separates control from forwarding, giving fine-grained control that traditional routing can't easily offer.

## 📂 Repository Structure

```
├── README.md
├── docs/
│   ├── Project_Documentation.pdf   full documentation
│   ├── topology.png                network diagram
│   └── Task/                       lab task sheets (Lab 1-10)
├── configs/
│   ├── routers/    R1, R2, R3
│   ├── switches/   SW1-SW4 (DSW1-DSW4)
│   ├── isp/        physical ISP router
│   └── hosts/      PC_101, 102, 104, 105
└── sdn/            Lab 10 topology + flow rules
```

> 🔒 All credentials are lab-only values.

