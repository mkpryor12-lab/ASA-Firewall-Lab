# ASA-Firewall-Lab
Based on ITTechStudies, "Cisco ASA Firewall Configuration in Packet Tracer" (39:15, Sep 14, 2026): https://youtu.be/u3O__d31fD8
Built from scratch, not the video's downloadable topology.
Devices — 10 total
Network gear:
Switch0 — 2960-24TT, inside
Router0 — 2911, outside
ASA 5505
DMZ switch — 2960-24TT
Endpoints:
PC0, PC1 — inside
Server0 — outside / internet stand-in
WebServer — DMZ
DNS server — DMZ
FTP server — DMZ
Packet Tracer has one Server-PT device type. The Web, DNS, and FTP roles are set in each server's Services tab.
File: ASA-Firewall-Lab.pkt
IP plan
Inside 192.168.10.0/24, Security Level 100:
PC0 192.168.10.10/24, gateway 192.168.10.1
PC1 192.168.10.11/24, gateway 192.168.10.1
ASA VLAN 1 (inside) 192.168.10.1/24
Transit 192.168.20.0/30:
ASA VLAN 2 (outside) 192.168.20.1/30, Security Level 0
Router0 Gig0/0 192.168.20.2/30
Outside 203.0.113.0/30:
Router0 Gig0/1 203.0.113.1/30
Server0 203.0.113.2/30, gateway 203.0.113.1
DMZ 10.0.0.0/24, Security Level 50:
ASA VLAN 3 (dmz) 10.0.0.1/24
WebServer 10.0.0.10/24, gateway 10.0.0.1
DNS server 10.0.0.11/24, gateway 10.0.0.1
FTP server 10.0.0.12/24, gateway 10.0.0.1
Cabling
PC0 FastEthernet0 → Switch0 Fa0/1
PC1 FastEthernet0 → Switch0 Fa0/2
Switch0 Fa0/24 → ASA Ethernet0/1 (inside)
ASA Ethernet0/0 → Router0 Gig0/0 (outside)
Router0 Gig0/1 → Server0 FastEthernet0
ASA Ethernet0/2 → DMZ switch Fa0/24 (DMZ)
WebServer FastEthernet0 → DMZ switch Fa0/1
DNS server FastEthernet0 → DMZ switch Fa0/2
FTP server FastEthernet0 → DMZ switch Fa0/3
All cables are Copper Straight-Through.
Step 1 — Baseline office network (verified)
No ASA yet. Router0 Gig0/0 was 192.168.10.1, Gig0/1 was 203.0.113.1.
All pings worked: PC0→PC1, PC0→gateway, PC0→Server0, Server0→PC0.
Step 2 — Insert ASA (verified)
ASA:
interface vlan 1 — nameif inside, security-level 100, ip address 192.168.10.1 255.255.255.0, no shutdown
interface vlan 2 — nameif outside, security-level 0, ip address 192.168.20.1 255.255.255.252, no shutdown
route outside 0.0.0.0 0.0.0.0 192.168.20.2
Router0:
Gig0/0 moved to 192.168.20.2/30
ip route 192.168.10.0 255.255.255.0 192.168.20.1
ICMP inspection (needed for ping replies through the ASA):
class-map inspection_default / match default-inspection-traffic
policy-map global_policy / class inspection_default / inspect icmp
service-policy global_policy global
Tests — all verified 2026-11-18:
PC0→PC1 192.168.10.11 — works
PC0→ASA inside 192.168.10.1 — works
PC0→Router0 192.168.20.2 — works
PC0→Server0 203.0.113.2 — works
Server0→PC0 192.168.10.10 — fails, as designed (outside Level 0 cannot start traffic to inside Level 100)
Step 3 — NAT/PAT (verified)
ASA only:
object network INSIDE-NET
 subnet 192.168.10.0 255.255.255.0
 nat (inside,outside) dynamic interface
Proof — show xlate:
ICMP PAT from inside:192.168.10.10 to outside:192.168.20.1/39844
Inside PCs are hidden behind the ASA outside address 192.168.20.1.
Step 4 — Static NAT (verified 2026-12-14)
PC0 gets a permanent one-to-one outside address, 192.168.20.10:
ASA:
object network PC0-STATIC
 host 192.168.10.10
 nat (inside,outside) static 192.168.20.10
Router0:
ip route 192.168.20.10 255.255.255.255 192.168.20.1
Proof — show xlate:
NAT from inside:192.168.10.10/32 to outside:192.168.20.10/32 flags s
Tests:
PC0→Server0 203.0.113.2 — works (0% loss on the second ping)
Server0→192.168.20.10 — still fails, as designed. Static NAT creates the translation, but nothing has allowed outside traffic in yet. That is the ACL in Step 5.
Step 5 — ACL (verified 2026-12-14)
One inbound rule on the outside interface: Server0, and only Server0, may ping PC0. Everything else inbound is denied by the implicit deny.
ASA:
access-list OUTSIDE-IN extended permit icmp host 203.0.113.2 host 192.168.10.10 echo
access-group OUTSIDE-IN in interface outside
Note: the ACL destination is PC0's real inside address 192.168.10.10, not the mapped 192.168.20.10. Server0 still pings 192.168.20.10; the ASA translates first, then checks the ACL.
Tests:
Server0→192.168.20.10 — works now (4/4 replies, 0% loss)
Server0→PC1 192.168.10.11 — still fails, the ACL only allows PC0
PC0→Server0 203.0.113.2 — still works, inside to outside untouched
Step 6 — DMZ (verified 2026-12-25)
Four devices were added: a DMZ switch and Web, DNS, and FTP Server-PT devices on 10.0.0.0/24 at Security Level 50.
ASA:
interface ethernet0/2
 switchport access vlan 3
interface vlan 3
 no forward interface vlan 2
 nameif dmz
 security-level 50
 ip address 10.0.0.1 255.255.255.0
 no shutdown
The ASA 5505 base license allows only two fully functioning named interfaces. The third interface needs a no forward line before nameif. In this lab the restriction is on outside VLAN 2, so inside can reach the DMZ and outside is the license-restricted side.
Inside-to-DMZ PAT was also configured:
object network INSIDE-TO-DMZ
 subnet 192.168.10.0 255.255.255.0
 nat (inside,dmz) dynamic interface
DMZ replies are allowed back to inside, but DMZ devices cannot start ping traffic into inside:
access-list DMZ-IN extended permit icmp any any echo-reply
access-group DMZ-IN in interface dmz
Tests — verified 2026-12-25:
PC0→WebServer 10.0.0.10 — works, 4/4 replies, 0% loss
PC0→DNS server 10.0.0.11 — works after first-packet ARP learning
PC0→FTP server 10.0.0.12 — works after first-packet ARP learning
WebServer→PC0 192.168.10.10 — fails, as designed. The DMZ can answer inside, but it cannot start traffic into inside.
Screenshots
Topology overview

ASA Firewall Lab Topology
Step 2 — ASA interfaces and routes
ASA Vlan1 inside 192.168.10.1 and Vlan2 outside 192.168.20.1 up, with the default route via Router0 192.168.20.2.
⬇⬇ PUT SCREENSHOT HERE: ASA_Step2_Show_Route.png ⬇⬇
ASA Step 2 Show Route
Step 2 — Ping tests
Inside to outside works (PC0 to Router0 192.168.20.2 and Server0 203.0.113.2). Outside to inside is blocked (Server0 to PC0 192.168.10.10 fails, as designed).
⬇⬇ PUT SCREENSHOT HERE: ASA_Step2_Ping_Tests.png ⬇⬇
ASA Step 2 Ping Tests
Step 3 — NAT/PAT proof
show xlate showing PC0 translated behind the ASA outside address: ICMP PAT from inside:192.168.10.10 to outside:192.168.20.1/39844.
⬇⬇ PUT SCREENSHOT HERE: ASA_Step3_NAT_PAT_Show_Xlate.png ⬇⬇
ASA Step 3 NAT PAT Show Xlate
Step 4 — Static NAT proof
show xlate showing the permanent static translation, flags s: NAT from inside:192.168.10.10/32 to outside:192.168.20.10/32.
⬇⬇ PUT SCREENSHOT HERE: ASA_Step4_Static_NAT_Show_Xlate.png ⬇⬇
ASA Step 4 Static NAT Show Xlate
Step 5 — ACL proof
Server0 can now ping PC0 at 192.168.20.10, PC1 at 192.168.10.11 is still blocked, and PC0 to Server0 still works.
⬇⬇ PUT SCREENSHOT HERE: ASA_Step5_ACL_Ping_Tests.png ⬇⬇
ASA Step 5 ACL Ping Tests
Step 6 — DMZ interface
show interface ip brief showing Vlan3 dmz 10.0.0.1 up/up, alongside inside 192.168.10.1 and outside 192.168.20.1.
⬇⬇ PUT SCREENSHOT HERE: ASA_Step6_DMZ_Interface.png ⬇⬇
ASA Step 6 DMZ Interface
Step 6 — DMZ ping tests
PC0 reaches the DMZ servers at 10.0.0.10, 10.0.0.11, and 10.0.0.12. WebServer pinging PC0 192.168.10.10 fails, as designed.
⬇⬇ PUT SCREENSHOT HERE: ASA_Step6_DMZ_Ping_Tests.png ⬇⬇
ASA Step 6 DMZ Ping Tests
Troubleshooting notes
ASA Vlan1 was initially unassigned — it had no IP, so PC0→192.168.10.1 failed. Fixed by re-entering the Vlan1 IP.
Router0 Gig0/0 was initially typed as 192.168.2.2 (missing a zero). The static route would not install because next-hop 192.168.20.1 was unreachable. Corrected to 192.168.20.2, then show ip route showed S 192.168.10.0/24 via 192.168.20.1.
Packet Tracer's ASA has no inspection_default class-map by default — create it first. The policy-map name is global_policy (underscore, not hyphen).
Ping to the ASA's own outside address 192.168.20.1 is dropped by the ASA by default. Test through-traffic (192.168.20.2, 203.0.113.2) instead.
ASA 5505 base license: nameif dmz was rejected until a no forward line was added before it. With no forward interface vlan 1, DMZ replies to inside were dropped completely in Packet Tracer. The DMZ-IN ACL hit count proved the replies reached the ASA. Only one no forward command is allowed, and no no forward is invalid in Packet Tracer, so VLAN 3 was deleted and rebuilt with no forward interface vlan 2. Deleting VLAN 3 also removed the DMZ-IN access-group, so it had to be reapplied.
Packet Tracer ASA ping syntax is plain ping 10.0.0.10. ping dmz 10.0.0.10 is invalid in Packet Tracer.
Exiting too far drops from ciscoasa# to ciscoasa> (logoff), where write memory and show fail. Fix: enable, then press Enter at the blank password.
