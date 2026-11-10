# Person 2 validation and evidence plan (K = 7434)

## Stage 0: physical/IP

On all four routers: `show ip interface brief`; collect screenshots. For L6/L7/L8/L11, ping neighbor interface addresses. For L4/L9/L10 verify once Person 1 has configured their ends. The full project needs successful ping on all 11 links.

## Part A: static routes

- D1: `show ip route`; `show running-config | include ip route`
- B2: `show running-config | include ip route`
- C1 (Person 1): `ip route 10.174.134.192 255.255.255.192 10.74.34.38`; capture its static route configuration.
- D1's usual default next-hop: 10.74.34.37. Backup: 10.74.34.41 with AD 200.

## Part C: OSPF

- B1/B2/B3: `show ip ospf neighbor`. Expect two FULL entries each.
- B2: `show ip route ospf`; note that locally connected LAN-B is not listed as an OSPF route on B2.
- On B1 or B3: `show ip route 10.174.134.64` — verify /26 OSPF advertisement.
- `show ip ospf interface brief` to verify L4, L9, and L11 are excluded.

## Part D: BGP

- B1/B2/B3: `show ip bgp summary`. Expect B1: 3 neighbors; B2: 2; B3: 3 (when Person 1 has configured external peers).
- B2: `show ip bgp`; `show ip route bgp`; check LAN-B/LAN-D `network` prefix origins.
- Partner must configure A2-to-B1 eBGP and C1-to-B3 eBGP.
- LAN pair tests (source Loopback1): A–B, A–C, A–D, B–C, B–D, C–D.

## F1: static failure

- Run continuous source Loopback1 pings from D1 to LAN-A 10.174.134.1.
- Shut down **both** C1 Fa1/0 and D1 Fa0/0 on L10.
- Observe D1 backup default route via 10.74.34.41; count lost packets and measure time until reachability returns.
- Restore both ends before next experiment.

## F3: OSPF failure

- Start repeated reachability checks while monitoring route/neighbor tables. Baseline first.
- On B1 only, `interface FastEthernet1/0` / `shutdown` (L8).
- Measure OSPF convergence, monitor BGP `Up/Down` and session state; do not assume it stays up.
- Restore B1 Fa1/0 after testing.

## N5: cost steering

- Before applying costs, from B1: `traceroute 10.174.34.6 source Loopback0` and `show ip route 10.174.34.6`.
- B1 Fa1/0: `ip ospf cost 100`; optionally B3 Fa0/1 too for reverse direction.
- After: show B1->B2->B3 path; capture before/after traceroutes.

## N1: IP SLA

- Follow advanced/N1-IP-SLA-guide.md and test a **one-sided** shutdown at C1.
- Record actual recovery time. Compare with F1 and explain local versus remote detection.

## Report and submission

- Store router outputs from `show running-config` for B1, B2, B3, D1 as the final required `.txt` files; CLI starter files are **not** proof of running state.
- Save test results, screenshot filenames, elapsed time, observed ping loss, observed BGP Up/Down.
- Export final integrated GNS3 portable project, excluding the IOS image.
