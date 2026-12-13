# Lakeview Office Network: Small-Office Design for a 12-Person Clinic

**Client (fictional):** Lakeview Physio Clinic, 12 staff on one floor, reception desk, 2 printers, VoIP phones, guest Wi-Fi for patients, one internet line, budget about **$3,000 CAD**.

My job was to design a network the clinic could buy and install, then prove it works in Cisco Packet Tracer 9.0.

![Topology](screenshots/01-topology-cabled.png)

## 1. Requirements

| Need | Why | How I met it |
|---|---|---|
| Staff PCs and laptops | Patient records and booking | VLAN 10 Staff, wired and Wi-Fi |
| VoIP phones | Front desk and treatment rooms | VLAN 20 Voice on the same desk ports (voice VLAN) |
| Printers | Shared by everyone | VLAN 30, fixed IP 192.168.30.10 |
| Patient Wi-Fi | Waiting room | VLAN 40 Guest, its own SSID, blocked from internal networks |
| Remote management | IT support without a site visit | VLAN 99 Mgmt |
| Room to grow | The clinic may hire | /24 per VLAN (250+ hosts each) and a 24-port switch |

## 2. IP and VLAN plan

| VLAN | Name | Subnet | Gateway | DHCP range |
|---|---|---|---|---|
| 10 | Staff | 192.168.10.0/24 | 192.168.10.1 | .21 to .254 |
| 20 | Voice | 192.168.20.0/24 | 192.168.20.1 | .21 to .254 |
| 30 | Printers | 192.168.30.0/24 | 192.168.30.1 | static only |
| 40 | Guest | 192.168.40.0/24 | 192.168.40.1 | .21 to .254 |
| 99 | Mgmt | 192.168.99.0/24 | 192.168.99.1 | static only (SW1 = .2) |
| 999 | Native (unused) | n/a | n/a | n/a |
| WAN | ISP link | 203.0.113.0/30 | 203.0.113.1 | n/a |

## 3. Equipment list (CAD prices checked Oct to Dec 2026)

| Item | Model (example) | Qty | Approx. price | Why |
|---|---|---|---|---|
| Router / firewall | Ubiquiti UniFi Cloud Gateway Ultra (UCG-Ultra) | 1 | $186 ([Ubiquiti CA](https://ca.store.ui.com/ca/en/products/ucg-ultra)) | Routing, DHCP, NAT, firewall rules, VLANs |
| PoE switch | Ubiquiti UniFi Switch 24 PoE (USW-24-POE) | 1 | $571 ([Ubiquiti CA](https://ca.store.ui.com/ca/en/products/usw-24-poe)) | VLANs and trunks; powers the APs and phones over the cable |
| Wi-Fi access points | Ubiquiti UniFi U6+ (Wi-Fi 6) | 2 | $284 ($142 each, [Ubiquiti CA](https://ca.store.ui.com/ca/en/products/u6-plus)) | Covers one floor; each broadcasts Staff and Guest SSIDs |
| UPS | APC Back-UPS Pro 1500VA (BR1500MS2) | 1 | $380 ([Newegg.ca](https://www.newegg.ca/apc-br1500ms2/p/N82E16842301736)) | Keeps the network and phones up through short outages |
| Wall rack | 9U wall-mount rack | 1 | ~$180 (estimate) | Keeps gear secure and tidy |
| Patch panel + patch cords | 24-port Cat6 panel + 24 short cords | 1 | ~$120 (estimate) | Clean, labelled cabling |
| Cat6 cable runs | 305 m box + jacks | 1 | ~$250 (estimate) | Drops to each desk and AP |
| **Hardware total** | | | **~$1,970** | |
| Install labour | 1 day | | ~$800 | |
| **Project total** | | | **~$2,770** | Under the $3,000 budget |

*Main hardware prices are from the Ubiquiti Canada store (including its surcharge) and Newegg.ca. The rack, patch panel and cable are estimates. Prices change, so re-check before quoting a client.*

## 4. What I configured in Packet Tracer

- **SW1 (2960):** VLANs 10/20/30/40/99/999, access ports with PortFast, voice VLAN on desk ports, trunk to the router (native 999, allowed list pruned), unused ports shut down, management SVI.
- **R1-Office (ISR4331):** router-on-a-stick with one subinterface per VLAN, DHCP pools for Staff, Voice and Guest, PAT to the ISP, a default route, and the GUEST-IN extended ACL.
- **Wireless:** two APs, `Lakeview-Staff` (VLAN 10) and `Lakeview-Guest` (VLAN 40), WPA2-PSK with AES, non-overlapping channels 1 and 6.

## 5. Proof it works

| Screenshot | What it proves |
|---|---|
| [02](screenshots/02-show-vlan-brief.png) | Every port is in the right VLAN |
| [03](screenshots/03-router-subinterfaces.png) | All 6 subinterfaces are up/up with the right gateways |
| [04](screenshots/04-switch-trunk.png) | The trunk carries VLANs 10, 20, 30, 40 and 99, native 999 |
| [08](screenshots/08-ping-internet-and-printer.png) | Staff reaches the internet (TTL 126) and the printer in another VLAN (TTL 127) |
| [09](screenshots/09-guest-internet-ok-staff-blocked.png) | The Guest laptop reaches the internet but is blocked from Staff |
| [10](screenshots/10-acl-and-nat-translations.png) | ACL match counters plus PAT translating the guest to the public IP |

## 6. Troubleshooting story: swapped cables

**Symptom:** every PC got a 169.254.x.x (APIPA) address, so DHCP failed.

1. **Checked config:** subinterfaces up/up, trunk up, DHCP pools correct ([03](screenshots/03-router-subinterfaces.png), [04](screenshots/04-switch-trunk.png)).
2. **Split the problem:** a static IP still couldn't ping the gateway, so this was Layer 2, not DHCP ([05](screenshots/05-apipa-dhcp-failed.png)).
3. **MAC table:** the switch saw all 3 PCs but **no router MAC** on the uplink ([06](screenshots/06-mac-table-no-router.png)).
4. **CDP:** the router's LAN port G0/0/0 was connected to the **ISP**, not the switch. The cables were swapped ([07](screenshots/07-cdp-swapped-cables.png)).
5. **Fix:** re-cabled the two router links, and DHCP and pings worked straight away ([08](screenshots/08-ping-internet-and-printer.png)).

*Lesson: check Layer 1 first. `show cdp neighbors` shows what's really plugged in, whatever the diagram says.*

## 7. Rollout plan (on-site install day)

1. Mount the rack, UPS, patch panel and switch; terminate and test the cable runs.
2. Pre-stage the router and switch configs on the bench the day before.
3. Connect the ISP, confirm internet on the router, then connect the switch trunk.
4. Bring up the wired desks, test DHCP, the printer and a phone at each desk.
5. Mount the APs and test both SSIDs; confirm Guest cannot reach Staff.
6. **Handover:** a password sheet in a sealed envelope, this README, a network diagram and backups of the running configs.

## Tools
Cisco Packet Tracer 9.0 · Cisco IOS CLI · 2960 switch · ISR4331 router · AccessPoint-PT
