# CSC11004 Internet Routing — Person 2 starter pack (K = 7434)

This folder contains initial Cisco IOS console-paste scripts for B1, B2, B3, D1, exact K=7434 addressing, and testing guides. All commands are **proposed configurations** based on the assignment, **not tested outputs** from a real GNS3/c2691 runtime.

## How to use within an existing Git repo

1. Copy the directories `configs/person2/`, `docs/`, and `advanced/` into the repository.
2. Open GNS3's single team topology. Install NM-1FE-TX in slot 1 for B1/B2/B3 and connect interfaces per `docs/person2-address-table.md`.
3. For each router, open its console and paste the corresponding `.cli` file. **Do not paste the whole file into another router**.
4. If the image rejects `ip ospf 1 area 0`, configure the corresponding internal interfaces with OSPF `network` statements under `router ospf 1` instead.
5. Verify stages in this order: IP links, static routes, OSPF, BGP, F1/F3, advanced N5 and N1.
6. Only B1/B2/B3 run OSPF and BGP. D1 has static routes only.
7. After testing each router, capture its actual `show running-config` as `configs/B1-7434.txt` etc for submission.

### Caveats

- External links L4, L9, and L10 require Person 1's A2/C1 configurations before they can be fully tested.
- Partner must configure C1 static route `ip route 10.174.134.192 255.255.255.192 10.74.34.38` to return to LAN-D.
- BGP in AS B requires iBGP full mesh using loopback interfaces; OSPF must be working first.
- The original assignment requires B2 and C1 to originate LAN-D, and B2 to originate LAN-B; these scripts only configure your half.
- Full end-to-end connectivity and policy outcomes cannot be verified without integration.
- N1 may require `ip sla monitor` / `track rtr` on older IOS images.
- Treat the script files as configuration sources, not final evidence. Final screenshots and running-config dumps must be captured from the actual routers.

## Suggested Git commits

```bash
git switch -c feature/person2-routing
git add configs/person2/ docs/person2-address-table.md PERSON2-README.md
git commit -m "feat(person2): add K7434 interface routing configurations"
# Once basic IP and OSPF are actually verified:
git add docs/person2-tests.md advanced/
git commit -m "test(person2): document static OSPF BGP and failure experiments"
git push -u origin feature/person2-routing
```

For staged work, split the `.cli` commands into basic/OSPF/BGP sections, apply incrementally, and save snapshots after each tested milestone.
