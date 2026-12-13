# Northbridge Network: Two-Site Enterprise Lab (Cisco Packet Tracer)

I designed, built and troubleshot a two-site company network (HQ + Branch) in Cisco Packet Tracer 9.0, using the topics on the Cisco CCNA 200-301 exam. I typed every configuration myself, then checked each one with `show` commands and test pings.

![Final topology](screenshots/B01-final-topology.png)

## What I built

| Area | What I configured |
|---|---|
| Switching | VLANs 10 Staff, 20 Guest, 30 Voice, 99 Management, 999 native; 802.1Q trunks; LACP EtherChannel |
| Spanning tree | Rapid PVST+ with a chosen root bridge, PortFast and BPDU Guard on access ports |
| Inter-VLAN routing | Layer 3 switch (3650) with SVIs and `ip routing` |
| Routing | /30 point-to-point links, static routes, then single-area OSPF; default route sent into OSPF |
| Services | Central DHCP server on HQ-R1 with `ip helper-address` relays; NTP and Syslog to a management server |
| Internet access | PAT (NAT overload) on the edge router |
| Security | DHCP snooping and Dynamic ARP Inspection, port security, a named ACL that blocks Guest from internal networks, SSH v2 only with a VTY access-class |
| IPv6 | Dual stack with SLAAC/EUI-64 and static IPv6 routes |
| Wireless | Two access points, one SSID per VLAN, WPA2-PSK (AES), channels 1/6/11 |

## Addressing

| Network | Subnet | Gateway |
|---|---|---|
| HQ Staff (VLAN 10) | 10.1.10.0/24 | 10.1.10.1 |
| HQ Guest (VLAN 20) | 10.1.20.0/24 | 10.1.20.1 |
| HQ Voice (VLAN 30) | 10.1.30.0/24 | 10.1.30.1 |
| HQ Management (VLAN 99) | 10.1.99.0/24 | 10.1.99.1 |
| Branch Staff / Guest | 10.2.10.0/24, 10.2.20.0/24 | .1 |
| Router links | /30s in 10.0.0.0/24 | n/a |
| Internet (simulated ISP) | 203.0.113.0/30 | n/a |
| IPv6 | 2001:DB8:1::/48 (HQ), 2001:DB8:2::/48 (Branch) | n/a |

## Phase A: Campus switching (HQ)

| Screenshot | What it proves |
|---|---|
| [A01](screenshots/A01-phaseA-topology.png) | HQ campus: core switch, two access switches, double links bundled into EtherChannels |
| [A02](screenshots/A02-show-vlan-brief.png) | `show vlan brief`: VLANs created and access ports assigned |
| [A03](screenshots/A03-etherchannel-summary.png) | `show etherchannel summary`: Po1 and Po2 are up (SU), using LACP |
| [A04](screenshots/A04-spanning-tree-root.png) | `show spanning-tree vlan 10`: HQ-Core is the root bridge (I set the priority myself) |
| [A05](screenshots/A05-dhcp-snooping.png) | DHCP snooping on, with only the uplinks trusted |
| [A06](screenshots/A06-hqcore-svis.png) | SVIs for every VLAN are up/up on the Layer 3 switch |
| [A07](screenshots/A07-hqcore-route-table.png) | Route table shows every VLAN as directly connected |
| [A08](screenshots/A08-intervlan-ping.png) | Ping between VLANs works (TTL 127 = one routed hop) |

## Phase B: Routing, services and security (HQ + Branch)

| Screenshot | What it proves |
|---|---|
| [B01](screenshots/B01-final-topology.png) | Final two-site topology with routers, ISP, servers and wireless |
| [B02](screenshots/B02-hqr1-route-table-ospf.png) | HQ-R1 learns every subnet by OSPF (O) and has a default route to the ISP |
| [B03](screenshots/B03-ospf-neighbors-full.png) | OSPF neighbors in FULL state |
| [B04](screenshots/B04-hq-to-branch-ping.png) | HQ Staff reaches Branch Staff across the WAN (TTL 125 = three routed hops) |
| [B05](screenshots/B05-dhcp-snooping-binding.png) | The DHCP snooping binding table on the branch switch |
| [B06](screenshots/B06-dynamic-arp-inspection.png) | Dynamic ARP Inspection on for VLANs 10 and 20 |
| [B07](screenshots/B07-nat-translations.png) | PAT: many inside hosts share one public address |
| [B08](screenshots/B08-guest-acl-before.png) | **Before:** a Guest PC could reach a Staff PC (security gap found) |
| [B09](screenshots/B09-guest-acl-after.png) | **After:** the GUEST-IN ACL blocks Guest from internal networks but still allows the internet |
| [B10](screenshots/B10-show-access-lists.png) | `show access-lists`: the match counters prove the ACL is doing the work |
| [B11](screenshots/B11-ssh-into-switch.png) | SSH v2 into a switch over the management VLAN (Telnet off) |
| [B12](screenshots/B12-ntp-synchronized.png) | NTP synchronized to the management server |
| [B13](screenshots/B13-syslog-server.png) | All devices send logs to a central Syslog server, with correct time stamps |
| [B14](screenshots/B14-ipv6-ping.png) | IPv6 end to end, using an address worked out by hand with EUI-64 |
| [B15](screenshots/B15-wireless-ssids.png) | The laptop joins the WPA2 Staff SSID |
| [B16](screenshots/B16-guest-laptop-dhcp.png) | The wireless Guest laptop gets an address in VLAN 20 by DHCP |
| [B17](screenshots/B17-guest-blocked-ping.png) | Wireless Guest is blocked from internal networks (the ACL covers Wi-Fi too) |

## Problems I troubleshot (the interview stories)

1. **Hosts got no DHCP address at HQ.** DHCP snooping was dropping the server's replies because they came in on the EtherChannel (Port-channel), which was not trusted. Packet Tracer can't trust a Port-channel, so I moved snooping and DAI to the branch switch, which has plain uplinks. *Lesson: snooping trust must be on the logical interface the replies come in on.*
2. **The Branch had no internet.** `show ip nat translations` showed only HQ addresses. The router's link to the branch was missing `ip nat inside`. *Lesson: every interface that faces an inside network needs the inside label.*
3. **Guest could reach Staff.** I tested it from the guest side (B08), wrote an extended named ACL inbound on the Guest gateway, and checked again (B09, B10). Later the guest got through again because the file hadn't been saved, and I re-applied the ACL. *Lesson: test the "should fail" cases and save your work.*
4. **SSH was refused.** No RSA key, and then no local user or VTY login. I fixed them in order: domain name, RSA key, user, then `login local` and `transport input ssh`.
5. **Syslog showed 1993 dates.** The devices had no NTP time yet. After NTP synchronized, the logs showed real time stamps.

## Tools

Cisco Packet Tracer 9.0 · Cisco IOS CLI · devices: Catalyst 2960, Catalyst 3650, ISR 4331, AccessPoint-PT

*Lab passwords used in this project are for lab use only.*
