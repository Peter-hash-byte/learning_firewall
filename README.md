# Firewall Mastery — a roadmap from "reads rules" to "writes and defends them"

**For:** Rich Kariuki · **Started:** 2026-07-20
**Goal:** fluency in *understanding* and *writing* firewall rules across the four stacks I actually work in —
MikroTik RouterOS, Linux host (nftables/UFW + Docker), and Azure NSG — with the judgement to derive rules from a stated
policy and verify them from outside.

> **The through-line.** *Understanding* = reading a ruleset the way a packet does, and knowing connection-tracking cold.
> *Writing* = default-deny skeletons derived from stated intent, managed as code, and proven from an external vantage.
> This kit is built to move me along both, in order.

---

## How to use this folder

| File | What it's for |
|---|---|
| `README.md` (this) | The roadmap, milestones, and self-assessment. Start here. |
| `00-concepts-cheatsheet.md` | The five mental models + reference tables. Read first, return often. |
| `lab-1-linux-nftables.md` | Hands-on: build a default-deny host firewall from scratch; the Docker trap. |
| `lab-2-mikrotik.md` | Hands-on: RouterOS input/forward chains, address-lists, lock down Winbox. |
| `lab-3-azure-nsg-iac.md` | Hands-on: the same policy as an NSG *and* as versioned code; diff them. |
| `progress-tracker.md` | Tick milestones, log what broke and why. The real record of learning. |

**Working rule:** never mark a lab step done until you have **verified it from the outside** (nmap/curl from a second
machine). A rule you haven't tested isn't finished — it's a hypothesis.

---

## The four-week progression

Each week has a **focus**, a **drill** (in the lab files), and a **done-when** you can check honestly.

### Week 1 — Understand: read rulesets as a packet
- **Focus:** connection tracking (`NEW/ESTABLISHED/RELATED`), first-match ordering, the netfilter packet-flow path
  (PREROUTING → routing → INPUT/FORWARD → POSTROUTING), DROP vs REJECT, the three tables (filter/nat/mangle).
- **Drill:** take a real ruleset (`iptables -S` or `nft list ruleset` from any Linux box, or the prod host output you
  already reviewed) and narrate **every line** against the four questions: *what does it match · what's the action · why
  is it here · what breaks if I delete it.* Write the narration in `progress-tracker.md`.
- **Done when:** I can draw the packet-flow diagram from memory and explain why `ct state established,related accept`
  belongs near the top of an input chain.

### Week 2 — Write: a default-deny host firewall (nftables)
- **Focus:** writing rules from scratch; log-then-drop; testing from outside; the Docker/UFW bypass.
- **Drill:** `lab-1-linux-nftables.md` — default-deny INPUT, allow SSH from one source, allow 443, log-then-drop; prove
  each rule with nmap from a second box; then deliberately break ordering and watch a deny stop working; then reproduce
  and fix the Docker port-publish bypass.
- **Done when:** I can write a correct default-deny host ruleset in one sitting, and I can explain why `docker run -p`
  punched a hole through UFW and how `DOCKER-USER` fixes it.

### Week 3 — Write: the edge router (MikroTik RouterOS)
- **Focus:** input vs forward chains on a router, address-lists, protecting the router itself, fasttrack.
- **Drill:** `lab-2-mikrotik.md` — study the RouterOS default config, then build a commented ruleset for a small edge
  router: protect `input` (Winbox/SSH to a `mgmt` address-list only), sane `forward` for customer traffic, drop the
  rest. Use Torch + the packet sniffer to watch a packet hit a rule.
- **Done when:** I can lock the router's management ports to a management address-list and explain the fix in terms of
  the public-Winbox finding I flagged in the assessment.

### Week 4 — Engineer: rules-as-code + defense in depth
- **Focus:** the same policy expressed two ways; version control; NSG as the layer in front of the host firewall.
- **Drill:** `lab-3-azure-nsg-iac.md` — express one policy ("only staff/VPN reaches admin; 443 public; DB private") as
  an Azure NSG (CLI) *and* as a versioned nftables file (and/or Terraform), then diff and reconcile them.
- **Done when:** I can articulate why identical-by-policy (managed as code, reviewed exceptions) beats identical-by-copy
  — and connect it back to the multi-tenancy/segmentation methodology.

---

## Self-assessment — am I actually getting better?

Grade honestly, monthly. "Fluent" = could do it under interview pressure with no notes.

| Capability | Can't yet | Can with notes | Fluent |
|---|---|---|---|
| Explain conntrack states and why they matter | ☐ | ☐ | ☐ |
| Read an unfamiliar ruleset top-to-bottom and predict behaviour | ☐ | ☐ | ☐ |
| Diagnose "firewall says closed, nmap says open" (Docker/order/NAT) | ☐ | ☐ | ☐ |
| Write a default-deny nftables host firewall from scratch | ☐ | ☐ | ☐ |
| Write a MikroTik input+forward ruleset that protects the router | ☐ | ☐ | ☐ |
| Lock management planes to an address-list / source range | ☐ | ☐ | ☐ |
| Express a policy as an Azure NSG | ☐ | ☐ | ☐ |
| Translate a plain-English policy into rules (not ad-hoc) | ☐ | ☐ | ☐ |
| Verify rules from an external vantage and read the drop logs | ☐ | ☐ | ☐ |
| Manage rules as versioned code with reviewed exceptions | ☐ | ☐ | ☐ |

---

## Resources (curated — judgement, not listicles)

- **nftables wiki** (wiki.nftables.org) — the modern Linux firewall; learn this, not just iptables.
- **netfilter packet-flow diagram** — bookmark it; it explains where every rule fires.
- **MikroTik RouterOS firewall docs** + the **default-config** walkthrough — the shipped config is a well-designed
  reference ruleset. MTCNA-level material is the right depth.
- **Azure Network Security Groups docs** — priority rules, service tags, application security groups.
- **Book:** Steve Suehring, *Linux Firewalls*.
- **Lab tooling:** MikroTik **CHR** (Cloud Hosted Router) in VirtualBox/GNS3/EVE-NG or **containerlab**; two small VMs
  or containers for attacker/target on the Linux side.
- **Skip:** "top 10 iptables commands" listicles — they teach syntax, not judgement.

---

## Safety note
Everything here is lab work on systems I own or am authorized to test. Firewall changes on production are change-managed
(peer review + rollback), never live experiments. Testing another host's exposure (nmap/hping) is only done against my
own lab or with written authorization — the same rule that governs every other assessment.
