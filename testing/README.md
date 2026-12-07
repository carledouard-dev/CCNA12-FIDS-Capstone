# Verification and Testing

Owner: Michael Pietrewicz (Verification and Testing Lead)

All 16 acceptance tests pass. Tests T-01 to T-15 come from Appendix F of the signed scope. T-16 checks the device hardening that the sponsor set as a pass or fail requirement. The full log with notes is in `CCNA12_Test_Log.xlsx`.

## Results

| ID | Test | Expected result | Result | Date | Evidence |
|---|---|---|---|---|---|
| T-01 | Ping between devices in the same zone | All pings succeed in every zone | Pass | Oct 27 | `T-01_ENG`, `T-01_CORP`, `T-01_GUEST`, `T-01_DMZ`, `T-01_MGMT` |
| T-02 | `show ip ospf neighbor` on every routing device | All neighbors FULL | Pass | Oct 27 | `T-02_Router0`, `T-02_Router1`, `T-02_MS0`, `T-02_MS1` |
| T-03 | Routing table summary routes | Each zone shows as one O IA route | Pass | Nov 12 | `T-03_R0`, `T-03_R1` |
| T-04 | Traceroute Engineering to Corporate | Path matches the Week 2 design | Pass | Nov 12 | `T-04` |
| T-05 | Corporate to Engineering | Allowed | Pass | Nov 13 | `T-09_row5` |
| T-06 | Corporate to two services on a DMZ server | Web works, FTP is blocked | Pass | Nov 13 | `T-06_web`, `T-06_ftp` |
| T-07 | Guest to Engineering | Blocked, deny counter goes up | Pass | Nov 13 | `T-09_row9` |
| T-08 | Guest to Server/DMZ | Blocked, deny counter goes up | Pass | Nov 13 | `T-09_row11` |
| T-09 | Every zone pair, both directions | All 20 pairs match the policy matrix | Pass | Nov 13 | `T-09_row1` to `T-09_row20` |
| T-10 | ACL logging on a deny rule | Blocked attempt is recorded | Pass (alternate evidence) | Nov 28 | `T-10_log_error`, `T-10_counter_before`, `T-10_counter_after`, `T-10_simulation` |
| T-11 | `show ip access-lists` on every ACL device | Rules in order, counters match tests | Pass | Nov 13 | `T-11_MS0_acl`, `T-11_MS0_applied`, `T-11_MS1_acl`, `T-11_MS1_applied` |
| T-12 | Break an ACL rule, then fix it | Gap opens, then closes after the fix | Pass | Nov 13 | `T-12_broken`, `T-12_fixed` |
| T-13 | OSPF neighbor without the MD5 key | Neighbor refused, then back to FULL | Pass | Nov 28 | `T-13_auth`, `T-13_neighbor_down`, `T-13_neighbors` |
| T-14 | Remove an ACL, then reapply it | Blocking returns after reapply | Pass | Nov 13 | `T-14_removed`, `T-14_reapplied` |
| T-15 | Shut the R0 to R1 link, 3 runs | OSPF reroutes, ACLs still hold | Pass | Nov 13 | `T-15_run1`, `T-15_run2`, `T-15_run3`, `T-15_acl` |
| T-16 | Hardening on all 9 devices | Encrypted passwords, SSH only, HTTP off | Pass | Nov 29 | `T-16_R0`, `T-16_R1`, `T-16_MS0`, `T-16_MS1`, `T-16_SW-ENG`, `T-16_SW-CORP`, `T-16_SW-GUEST`, `T-16_SW-DMZ`, `T-16_SW-MGMT` |

All dates are 2026. Evidence files are PNG screenshots in this folder.

## Zone pair matrix (T-09)

Only 3 of the 20 ordered zone pairs are allowed. For every blocked pair, the deny counter on the source zone's ACL went up by 4 (one per ping).

| Row | From | To | Expected | Result |
|---|---|---|---|---|
| 1 | Engineering | Corporate | Blocked (replies only) | Pass |
| 2 | Engineering | Guest | Blocked | Pass |
| 3 | Engineering | DMZ | Allowed (web, DNS, ping) | Pass |
| 4 | Engineering | Management | Blocked | Pass |
| 5 | Corporate | Engineering | Allowed | Pass |
| 6 | Corporate | Guest | Blocked | Pass |
| 7 | Corporate | DMZ | Allowed (web, DNS, ping) | Pass |
| 8 | Corporate | Management | Blocked | Pass |
| 9 | Guest | Engineering | Blocked | Pass |
| 10 | Guest | Corporate | Blocked | Pass |
| 11 | Guest | DMZ | Blocked | Pass |
| 12 | Guest | Management | Blocked | Pass |
| 13 | DMZ | Engineering | Blocked (replies only) | Pass |
| 14 | DMZ | Corporate | Blocked (replies only) | Pass |
| 15 | DMZ | Guest | Blocked | Pass |
| 16 | DMZ | Management | Blocked | Pass |
| 17 | Management | Engineering | Blocked | Pass |
| 18 | Management | Corporate | Blocked | Pass |
| 19 | Management | Guest | Blocked | Pass |
| 20 | Management | DMZ | Blocked | Pass |

## Retests

- Nov 28: T-10, T-13 and T-16 were rerun after the Sprint 5 changes (OSPF MD5 on all 5 backbone links and router hardening). All passed.
- Nov 29: The 5 access switches were hardened and T-16 was rerun on all 9 devices. All passed.

## Demo video

`demo/Cisco_Team_4_Demo_Recording.mp4` shows all 16 tests running in Packet Tracer, with a title card before each one.

## How to run each test

Open `diagrams/Topology Configured.pkt` in Packet Tracer 8.2 or later. Routers and switches: click the device, open the CLI tab, and log in. Type `enable` to get to privileged mode. Login credentials are provided with the Canvas submission. PCs: click the PC, then Desktop, then Command Prompt.

Key addresses: PC0 (Engineering) 10.1.0.1, PC2 (Corporate) 10.2.0.1, PC4 (Guest) 10.3.0.1, web server 10.4.0.4, DNS server 10.4.0.3, Management 10.0.0.1. The Guest ACL lives on MS0, so most blocking checks start with `show ip access-lists GUEST_IN` on MS0.

**T-01 Same-zone connectivity.** On one PC in each zone, run `ipconfig` to see its gateway. Ping the gateway, then ping the other PC in the same zone. Expected: 4 of 4 replies every time.

**T-02 OSPF neighbors.** On Router0, Router1, MS0 and MS1 run `show ip ospf neighbor`. Expected: each router shows 3 neighbors and each multilayer switch shows 2, all FULL.

**T-03 Summary routes.** On Router0 and Router1 run `show ip route ospf`. Expected: each zone appears once as an O IA route: 10.1.0.0, 10.2.0.0, 10.3.0.0 and 10.4.0.0.

**T-04 Traceroute.** On PC2 run `tracert 10.1.0.1`. Expected: 2 hops, first the Corporate gateway on MS0 (10.2.1.254), then PC0. Run it from Corporate because Engineering's ACL only lets replies back to Corporate.

**T-05 Corporate to Engineering (allowed).** On MS0 run `show ip access-lists CORP_IN` and note line 20. On PC2 run `ping 10.1.0.1`. Run the show command again. Expected: 4 replies, and the line 20 permit counter goes up by 4.

**T-06 Per-service DMZ rules.** On PC2 open Web Browser and go to `http://10.4.0.4`. Then in Command Prompt run `ftp 10.4.0.4`. Expected: the web page loads, and FTP times out.

**T-07 Guest to Engineering (blocked).** On MS0 run `show ip access-lists GUEST_IN`. On PC4 run `ping 10.1.0.1`. Run the show command again. Expected: Destination host unreachable, and the line 20 deny counter goes up by 4.

**T-08 Guest to DMZ (blocked).** Same as T-07, but ping `10.4.0.4` from PC4. Expected: blocked, and the line 50 deny counter goes up by 4.

**T-09 All 20 zone pairs.** For each row of the matrix above, check the source zone's ACL counters, ping from a PC in the source zone to a PC or server in the destination zone, then check the counters again. ACLs: ENG_IN, CORP_IN and GUEST_IN on MS0. DMZ_IN and MGMT_IN on MS1. Expected: every row matches the matrix. Allowed rows get replies and a permit counter goes up. Blocked rows fail and a deny counter goes up by 4.

**T-10 Recording a blocked attempt.** On MS0 enter `conf t`, then `ip access-list extended TEST_LOG`, then `deny ip any any log`. Expected: `% Invalid input`, because Packet Tracer's 3560 does not support ACL logging. Remove the test ACL with `exit` and `no ip access-list extended TEST_LOG`, then `end`. Then show the blocked attempt two other ways:
1. Counters: repeat T-07 and watch the GUEST_IN line 20 counter go up.
2. Simulation mode: click Simulation (bottom right), set the filter to ICMP only, ping 10.1.0.1 from PC4, and press Play. Click the packet at MS0. Expected: MS0 sends back an ICMP Administratively Prohibited message, which means an ACL dropped it.

**T-11 ACL order and placement.** On MS0 and MS1 run `show ip access-lists`, then `show run | include interface|access-group`. Expected: all 5 ACLs present, each ending in a deny or the Guest internet permit. ENG_IN, CORP_IN and GUEST_IN are inbound on MS0 Vlan10, 20 and 30. DMZ_IN and MGMT_IN are inbound on MS1 Vlan40 and 99.

**T-12 Break a rule, then fix it.** On MS0:
```
conf t
ip access-list extended GUEST_IN
no 60
end
```
On PC4 run `ping 10.0.0.1`. Expected: replies, because the gap is open. Put the rule back:
```
conf t
ip access-list extended GUEST_IN
60 deny ip any 10.0.0.0 0.0.0.255
end
```
Ping again from PC4. Expected: blocked.

**T-13 OSPF authentication.** On Router0:
```
conf t
interface g0/0/1
no ip ospf message-digest-key 1
end
```
Wait up to 40 seconds and run `show ip ospf neighbor`. Expected: Router1 (10.0.0.34) drops from FULL to DOWN, leaving 2 neighbors. Put the key back:
```
conf t
interface g0/0/1
ip ospf message-digest-key 1 md5 <OSPF key>
end
```
Use the team's OSPF key from the Canvas submission. Expected: Router1 returns to FULL.

**T-14 Remove and reapply an ACL.** On MS0:
```
conf t
interface vlan 30
no ip access-group GUEST_IN in
end
```
On PC4 run `ping 10.0.0.1`. Expected: replies. Reapply it:
```
conf t
interface vlan 30
ip access-group GUEST_IN in
end
```
Ping again. Expected: blocked right away.

**T-15 Link failure.** On Router0 run `show ip ospf neighbor` (3 FULL) and `show ip route ospf`. Then:
```
conf t
interface g0/0/1
shutdown
end
```
Run both show commands again. Expected: 2 neighbors, Router1 is still reachable through MS0 and MS1, and all 4 zone routes stay in the table. On PC4 run `ping 10.1.0.1`. Expected: still blocked, so the ACLs hold on the new path. Bring the link back with `no shutdown` on the same interface and confirm 3 FULL again. Repeat 3 times.

**T-16 Device hardening.** On each of the 9 devices (Router0, Router1, MS0, MS1, SW-ENG, SW-CORP, SW-GUEST, SW-DMZ, SW-MGMT) run:
```
show running-config | include hostname|secret|password-encryption|http
show running-config | section line
```
Expected: `enable secret`, `service password-encryption`, `username admin ... secret`, and `no ip http server`. Every console and vty line has `login local`, and vty 0 4 and vty 5 15 have `transport input ssh`.
