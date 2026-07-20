# Lab 2 — MikroTik RouterOS firewall (edge router)

**Prereq:** a MikroTik to lab on. Cheapest/safest options:
- **CHR** (Cloud Hosted Router) — free image, run in VirtualBox / GNS3 / EVE-NG.
- **containerlab** with a RouterOS image, or a physical **hAP** if you have one.

Build a topology: `[client LAN] — [MikroTik] — [WAN]`, plus a management host. Access via Winbox (port 8291), SSH (22),
or WebFig. **Keep a serial/console path** so a bad rule can't lock you out.

> Router firewalls differ from host firewalls in one big way: the interesting policy is in **`forward`** (traffic
> *through* the router = your customers), while **`input`** protects the router itself. Don't confuse them.

---

## Part A — Study the shipped default config first

RouterOS ships a genuinely good default firewall. Read it before writing your own:
```
/ip firewall filter print
/ip firewall nat print
```
For each rule, ask the four questions. Notice the shape: conntrack accept early, drop invalid, allow ICMP, protect
`input`, fasttrack, then drop. **This is your reference ruleset** — you're about to rebuild it deliberately.

---

## Part B — Address-lists (name your management sources once)

Hardcoding IPs across rules is the copy-paste trap. Use an **address-list** instead:
```
/ip firewall address-list
add list=mgmt address=10.0.0.0/24  comment="management LAN"
add list=mgmt address=10.10.10.5    comment="admin workstation"
```
Now `mgmt` is referenced by name everywhere — change the members in one place.

---

## Part C — Protect the router itself (`input` chain)

Build it top-to-bottom. `interface=WAN`/`LAN` = your actual interface names.
```
/ip firewall filter
add chain=input connection-state=established,related action=accept comment="1 return traffic"
add chain=input connection-state=invalid action=drop            comment="2 drop invalid"
add chain=input protocol=icmp action=accept                     comment="3 allow ping/diagnostics"
add chain=input src-address-list=mgmt protocol=tcp dst-port=22,8291 action=accept comment="4 SSH+Winbox from mgmt ONLY"
add chain=input in-interface=WAN action=drop                    comment="5 nothing else from the internet"
add chain=input action=drop                                     comment="6 default deny to router"
```

**Test the lock-down** (this is the whole point):
- From a **mgmt** address: Winbox/SSH connect. ✅
- From a **non-mgmt** LAN host or the WAN side: Winbox (8291) / SSH (22) refused. ✅

> This is the direct fix for the **public-Winbox finding** from the assessment (`RB4011 Winbox NATed public`): management
> ports must be reachable only from an address-list, never the internet. You just built the remediation.

---

## Part D — Customer traffic (`forward` chain) + fasttrack

```
/ip firewall filter
add chain=forward connection-state=established,related action=fasttrack-connection comment="1 fasttrack (perf)"
add chain=forward connection-state=established,related action=accept                comment="2 return traffic"
add chain=forward connection-state=invalid action=drop                              comment="3 drop invalid"
add chain=forward connection-state=new in-interface=LAN out-interface=WAN action=accept comment="4 LAN can reach internet"
add chain=forward connection-state=new in-interface=WAN action=drop                 comment="5 internet cannot initiate inward"
add chain=forward action=drop                                                       comment="6 default deny through router"
```
**Segmentation drill (ties to the multi-tenancy methodology):** add a second LAN (e.g. a `guest`/`mgmt` VLAN) and write
a rule that **prevents the customer VLAN from reaching the management subnet** — the technical version of "customer plane
must not reach management plane":
```
add chain=forward in-interface=vlan-customer dst-address=10.0.0.0/24 action=drop comment="customers cannot reach mgmt"
```
Test it: from a customer-VLAN host, try to reach the mgmt subnet — it must fail.

---

## Part E — Watch a packet hit a rule

Two RouterOS tools make rules concrete:
```
/tool torch interface=WAN                 # live per-flow traffic
/tool sniffer quick interface=WAN          # packet capture in the terminal
```
Bump a rule's `log=yes log-prefix=fw:` and watch `/log print follow` while you generate traffic. Seeing the counter on a
rule increment (`/ip firewall filter print stats`) tells you which rule is actually matching.

---

## Done-when (tick in progress-tracker)
- [ ] Read and narrated the shipped default config.
- [ ] Management ports (22/8291) reachable only from the `mgmt` address-list; proven from a non-mgmt host.
- [ ] `forward` chain: LAN→internet works, internet→LAN initiation blocked.
- [ ] Customer-VLAN → management-subnet blocked and tested (segmentation).
- [ ] Watched a rule's counter increment / saw a packet in Torch or the sniffer.
- [ ] Can explain, in one sentence, how this fixes the public-Winbox finding.
