# N1 — IP SLA + tracked primary static route on D1

Do this **after** recording F1 with the baseline floating-static configuration.

IOS command support varies by image. First run `configure terminal` and `ip sla ?` or `ip sla monitor ?`.
If `ip sla` is supported, try:

```text
configure terminal
ip sla 1
 icmp-echo 10.74.34.37 source-interface FastEthernet0/0
 frequency 5
exit
ip sla schedule 1 life forever start-time now
track 1 rtr 1 reachability
! Alternatively, newer IOS: track 1 ip sla 1 reachability
no ip route 0.0.0.0 0.0.0.0 10.74.34.37
ip route 0.0.0.0 0.0.0.0 10.74.34.37 track 1
! Retain the backup default route via 10.74.34.41 AD 200.
end
```

Do **not** enter both forms of `track`—select the supported one using `track 1 ?`.
Some c2691 IOS images use `ip sla monitor` instead. Confirm the available commands.

Verify with `show track`, `show ip route`, and the available `show ip sla statistics` or `show ip sla monitor statistics`.
Ask Person 1 to shut **only** C1 `Fa1/0` (L10), leaving D1 `Fa0/0` up. The probe should fail and D1 should choose B2 as default next hop. Record packet loss and the measured failover time. Restore C1's interface afterward.

To get back to the F1 baseline, remove the tracked route, restore the untracked primary route, and optionally remove the tracking configuration. The tracked route MUST replace the ordinary primary route; keeping both can defeat N1.
