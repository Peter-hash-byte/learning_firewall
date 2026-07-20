# Concepts cheat sheet — the five models + reference tables

Read this first; return to it whenever a rule "doesn't make sense". Most firewall confusion is really confusion about
one of the five models below.

---

## Model 1 — First-match, top-to-bottom

Rules are evaluated **in order**; the **first match wins** (in a filter chain, a matching `accept`/`drop` ends
evaluation for that packet). The most common bug in the world is a **broad allow placed above a specific deny** — the
deny never runs.

**Read a ruleset the way a packet does:** start at the top, stop at the first rule that matches. If you can't say which
rule a given packet hits, you don't yet understand the ruleset.

---

## Model 2 — Stateful connection tracking (conntrack) ← the one that unlocks everything

The firewall remembers connections and classifies each packet:

| State | Meaning | Typical handling |
|---|---|---|
| `NEW` | first packet of a connection you haven't seen | match against your allow-list |
| `ESTABLISHED` | part of a connection already allowed | accept early, blanket |
| `RELATED` | new connection *related* to an allowed one (e.g. FTP data, ICMP errors) | accept with ESTABLISHED |
| `INVALID` | doesn't fit any tracked connection | drop early |

**The pattern this produces** (memorise the skeleton):
```
1. ct state established,related  accept   # return traffic for anything already allowed
2. ct state invalid              drop     # garbage
3. <your NEW allow rules>                 # only the connections you want to *initiate*
4. log ; drop (default policy)            # everything else
```
Once this clicks, "my server receives but can't reply" answers itself: the reply is `ESTABLISHED`, and rule 1 already
allowed it — you never write a rule for return traffic.

---

## Model 3 — Default-deny + allow-list

Set the chain's **default policy to `drop`**, then explicitly permit only what's needed. If you're writing `drop` rules
for specific bad things, you've inverted the model — you'll always miss something. Allow-list, don't deny-list.

---

## Model 4 — Direction and the packet's path

**Three chains** you must not confuse:

| Chain | Traffic | Matters most on |
|---|---|---|
| `INPUT` | *to* this box | servers, the router's own management |
| `OUTPUT` | *from* this box | egress filtering (often left `accept`) |
| `FORWARD` | *through* this box | routers/gateways — **customer traffic lives here** |

**Netfilter packet flow** (learn this one picture):
```
        ┌─────────────┐      routing      ┌────────┐
in ───▶ │ PREROUTING  │ ────decision────▶ │ INPUT  │ ──▶ local process
        │ (dnat)      │        │          └────────┘
        └─────────────┘        │           ┌─────────┐
                               └─────────▶ │ FORWARD │ ──┐
                                           └─────────┘   │
        ┌────────────┐        ┌────────┐                 │
out ◀── │ POSTROUTING│ ◀───── │ OUTPUT │ ◀── local proc  │
        │ (snat/masq)│ ◀──────────────────────────────────┘
        └────────────┘
```
DNAT/port-forwards happen in **PREROUTING**; SNAT/masquerade in **POSTROUTING**; allow/deny in the **filter** hooks
(INPUT/FORWARD/OUTPUT).

---

## Model 5 — DROP vs REJECT, and the three tables

- **`DROP`** — silent black hole. Good facing the internet (slows scanners), annoying internally (your own tools hang
  instead of failing fast).
- **`REJECT`** — sends an ICMP/TCP-reset "no". Friendlier for internal segments where you want fast, clear failures.

**Three tables — know which does what:**

| Table | Job | You use it for |
|---|---|---|
| `filter` | allow / deny | 90% of your rules |
| `nat` | DNAT / SNAT / masquerade | port-forwards, internet sharing |
| `mangle` | packet marking | QoS, policy routing (advanced) |

---

## Reference — the same idea in each stack

| Concept | Linux nftables | Linux iptables | MikroTik RouterOS | Azure NSG |
|---|---|---|---|---|
| Default deny | `policy drop` on chain | `-P INPUT DROP` | final `action=drop` rule in chain | built-in `DenyAllInbound` (65500) |
| Conntrack accept | `ct state established,related accept` | `-m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT` | `connection-state=established,related action=accept` | stateful by default (no rule needed) |
| Allow a port from a source | `ip saddr X tcp dport 22 accept` | `-s X -p tcp --dport 22 -j ACCEPT` | `src-address-list=mgmt protocol=tcp dst-port=22 action=accept` | rule: source prefix + port + Allow + priority |
| Group of IPs | named `set` | ipset | `address-list` | ASG / service tag |
| See the ruleset | `nft list ruleset` | `iptables -S` | `/ip firewall filter print` | `az network nsg rule list` |
| Watch a packet | `nft monitor trace` (+ `meta nftrace set 1`) | `-t raw -j TRACE` | `/tool torch`, `/tool sniffer` | NSG flow logs / Connection Monitor |

---

## The Docker gotcha (write this on your wall)

Docker **inserts its own chains** (`DOCKER`, `DOCKER-USER`) and does its own NAT. Publishing a container port with
`-p 5432:5432` **bypasses UFW** — the host firewall looks closed (`ufw status` says so) while the port is wide open to
the internet. This is the cause of half of all "the firewall says blocked but nmap says open" incidents.

- **Admin rules go in `DOCKER-USER`** (evaluated before Docker's own accepts):
  `iptables -I DOCKER-USER -i eth0 ! -s <allowed-cidr> -j DROP`
- **Or don't expose publicly at all:** bind to localhost — `-p 127.0.0.1:5432:5432`.
- Lab this yourself in `lab-1` — seeing it once means never being fooled by it again.

---

## The professional habit
**Translate policy → rules, never the reverse.** Start from a plain-English intent ("only the staff VPN range may reach
the admin interface"), then derive rules so each one traces back to a stated purpose. A rule you can't explain the
*intent* of is either dead or a hole — both are findings.
