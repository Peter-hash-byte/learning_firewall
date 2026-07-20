# Progress tracker

Log honestly. The most valuable entries are the ones where something **broke** and you worked out why — those are where
the learning actually happens. Date each entry.

---

## Milestones

- [ ] **Week 1 — Understand.** Narrated a real ruleset line by line; can draw the packet-flow diagram from memory.
- [ ] **Week 2 — nftables host (Lab 1).** Default-deny built, tested from outside, ordering bug reproduced, Docker trap
      fixed two ways, ruleset in a versioned file.
- [ ] **Week 3 — MikroTik (Lab 2).** Management ports locked to an address-list; forward chain + VLAN segmentation
      tested; watched a rule counter increment.
- [ ] **Week 4 — Rules-as-code (Lab 3).** NSG + Terraform for one policy; reconciled against the host firewall.

---

## Week 1 — reading a ruleset

**Ruleset I narrated:** _(source: ____)_

| # | Rule (paraphrase) | Matches | Action | Why it's here | Breaks if removed |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |

**Questions this raised:**

---

## Lab log (break → diagnose → fix)

> Template — copy per session.

**Date:** ____
**Lab / part:** ____
**What I tried:**
**What I expected:**
**What actually happened:**
**Why (root cause):**
**Fix / takeaway:**

---

## NSG-vs-host reconciliation (Lab 3, Part C)

| Port | NSG says | Host says | Intended | Consistent? |
|---|---|---|---|---|
| 22 | | | mgmt only | |
| 443 | | | public | |
| 5432 | | | private | |

---

## Self-assessment history

Re-grade monthly (Can't / With notes / Fluent). Copy the table from `README.md` and date each pass — watch the ticks
move right over time.

**2026-__ pass:**
