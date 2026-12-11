# 🧪 JNCIE-DC Claude Code Mock Exam 1 (ContainerLab - Lab Requirements were Claude generated)
 
> A self-built, multi-datacenter practice lab for the **JNCIE-DC** practical: Apstra, a controllerless EVPN-VXLAN fabric, DCI, security, CoS and management, all running in ContainerLab on one host.
 
---

![Three-DC vJunos mega lab topology](topology.png)
 
## 📖 About This Lab
 
This lab models the exam's three-datacenter style on a single machine. DC-A is managed by **Apstra**. DC-B and DC-C are built by CLI, and both live as logical systems inside one vJunos-switch to save resources. An SRX routes between tenants in each DC, and a vMX acts as the WAN router.
 
The tasks are a 114-point mock exam with a self-grading checklist (pass bar 91, about 80%). Work it cold, grade yourself, then study only what you missed.
 
> Forwarding-plane features that depend on nested virtualization may not fully work, such as unicast between logical systems that share the global IRB MAC. Where that happens, validate the control plane and call it out.
 
---
 
## 🗺️ Topology
 
| DC | Managed by | Devices |
|---|---|---|
| DC-A | Apstra | DCA-S1, DCA-S2, DCA-L1, DCA-L2 (four vJunos-switches), SRX-A |
| DC-B | CLI | B-S1, B-S2, B-L1, B-L2, B-BL1 (logical systems), SRX-B |
| DC-C | CLI | C-S1, C-S2, C-L1, C-BL1 (logical systems) |
| WAN | CLI | EXT-R1 (vMX) on B-BL1 |
 
- **One vJunos-switch** (`DCB-DCC-vjunos`) carries every DC-B and DC-C device as a logical system stitched together via logical-tunnels to conserve resources. B-BL1 is the default (root) logical system.
- **One vSRX** carries SRX-A and SRX-B as two separate routing instances, with no route leaking between them.
- **Hosts:** H-A1, H-A2, H-A3 (DC-A), H-B1, H-B2, H-B3 (DC-B) and H-C1 (DC-C). H-A2 and H-B2 are dual-homed with an LACP bond.
 
---
 
## 🔌 Physical Links
 
ContainerLab `ethN` maps to `ge-0/0/(N-1)` on the vJunos nodes.
 
| Link | Endpoint A | Endpoint B |
|---|---|---|
| DC-A fabric | DCA-L1 eth1, eth2 | DCA-S1 eth1, DCA-S2 eth1 |
| DC-A fabric | DCA-L2 eth1, eth2 | DCA-S1 eth2, DCA-S2 eth2 |
| Hosts on DCA-L1 | eth3, eth4, eth5 | H-A1, H-A2 (bond member 1), H-A3 |
| Host on DCA-L2 | eth3 | H-A2 (bond member 2) |
| SRX-A | DCA-L2 eth4 | vsrx eth1 |
| DCI | DCA-L2 eth5 | DCB-DCC-vjunos eth1 |
| SRX-B | vsrx eth2 | DCB-DCC-vjunos eth2 |
| WAN | DCB-DCC-vjunos eth3 | vmx-wan eth1 |
| DC-B hosts | DCB-DCC-vjunos eth4, eth5 | H-B1, H-B2 (bond member 1) |
| DC-B hosts | DCB-DCC-vjunos eth6, eth7 | H-B3, H-B2 (bond member 2) |
| DC-C host | DCB-DCC-vjunos eth8 | H-C1 |
 
DC-B and DC-C fabric links are logical tunnels (`lt-0/0/0` units, mirrored by `peer-unit`) inside the single vJunos-switch.
 
---
 
## 🔢 Numbering Plan
 
| Item | Value |
|---|---|
| Loopbacks | DC-A 10.1.0.0/24, DC-B 10.2.0.0/24, DC-C 10.3.0.0/24 |
| Fabric /31s | DC-A 172.16.1.0/24 (Apstra), DC-B 172.16.2.0/24, DC-C 172.16.3.0/24 |
| DCI links | B-BL1 to C-BL1 172.16.100.0/31, A-L2 to B-BL1 172.16.100.2/31 |
| SRX links | SRX-A 172.16.90.0/24, SRX-B 172.16.91.0/24 (VLAN 901 RED, VLAN 902 BLUE) |
| EXT-R1 | AS 65500, loopback 10.9.0.1/32, link 172.16.9.0/31 |
| DC-B ASNs | spines 65200, leaves 65201 and 65202, border 65203 |
| DC-C ASNs | spines 65300, leaf 65301, border 65302, sessions present 65350 (local-as) |
| DC-A ASNs | Apstra pool 65100 to 65199, SRX-A 65401, SRX-B 65402 |
| Management services | 10.255.0.0/24: NTP .1, syslog .2, SNMP and telemetry .3 |
| Tenants | RED VLANs 10 and 20, BLUE VLANs 30 and 40, L3 VNIs 50001 and 50002 |
| Ad hoc DCI VLANs | DC-A RED 50 and BLUE 70, DC-B RED 80 |
| Route targets | the same explicit targets in all three DCs |
 
The full interface-by-interface address table is in the mock exam document.
 
---
 
## 🚀 Getting Started
 
```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
sudo clab deploy -t topology.yml
```
 
Destroy when done:
 
```bash
sudo clab destroy -t topology.yml
```
 
**Before you start the clock:**
 
- On every CLI device, save a baseline (`save baseline.conf`). Reset with `load override baseline.conf`.
- Snapshot the Apstra blueprint so DC-A can be reset too.
- Hosts configure themselves at deploy time (VRF plus VLAN subinterfaces). If a host comes up unconfigured, check that its first `apt update` didn't race the management network.
 
---
 
## 🧭 Mock Exam Structure
 
| Part | Topic | Points |
|---|---|---|
| 1 | Underlay and system services | 22 |
| 2 | Overlay (EVPN-VXLAN, multihoming, SRX inter-tenant, multicast, route policy) | 26 |
| 3 | DCI (DC-C overlay, stitching, Apstra over-the-top, VNI discovery) | 26 |
| 4 | Security and CoS | 15 |
| 5 | Apstra | 25 |
 
Total 114 points, about seven hours. Grade each task pass or fail, and note the cause of each miss as knowledge, speed or a typo.
 
---
 
## ⚠️ Known Limitations
 
- **IRB MAC on logical systems:** symmetric-IRB unicast between logical systems on one box can break because they share the global IRB MAC. L2 stitching and multicast avoid it.
- **PIM register:** register encapsulation did not work on vMX or vJunos in earlier labs, so avoid tasks that need it.
- **BFD:** short intervals (300 ms) can flap on nested virtual images.
- **Resources:** the Apstra server, four vJunos-switches, the big vJunos-switch, the vSRX and the vMX need a large host. Scale down if it struggles.
 
---
 

 
---
 
*Trust the process.* 🙏
