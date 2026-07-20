# Lab 1 — Default-deny host firewall with nftables (+ the Docker trap)

**Prereq:** two Linux machines you own — **TARGET** (the box you firewall) and **ATTACKER** (a second box/VM to test
from). Cloud VMs, VirtualBox, or two containers all work. You need `sudo` on TARGET and `nmap` on ATTACKER.

> **Golden rule of this lab:** after every rule change, **verify from ATTACKER**. A rule you haven't tested from outside
> is a guess. Keep a console/out-of-band way onto TARGET so you can't lock yourself out.

---

## Part A — See what's there now

On TARGET:
```bash
sudo nft list ruleset          # nftables view (may be empty)
sudo iptables -S               # legacy view (UFW/Docker write here)
sudo ufw status verbose        # if UFW is in use
```
Narrate any existing rules against the four questions (match / action / why / what-breaks-if-removed). Record in
`progress-tracker.md`.

---

## Part B — Build a default-deny INPUT firewall, one rule at a time

Do this **interactively first** so you feel each rule land. Replace `203.0.113.5` with your ATTACKER's IP (your SSH
source).

```bash
# 1. fresh table + input chain, DEFAULT DENY
sudo nft add table inet lab
sudo nft 'add chain inet lab input { type filter hook input priority 0 ; policy drop ; }'

#   >>> TEST from ATTACKER now:  nmap -Pn -p 22,443 <TARGET>
#   Everything should be filtered. If your SSH drops, use the console. This proves default-deny works.

# 2. conntrack: return traffic + drop invalid  (the skeleton from the cheat sheet)
sudo nft add rule inet lab input ct state established,related accept
sudo nft add rule inet lab input ct state invalid drop

# 3. loopback is always allowed
sudo nft add rule inet lab input iif lo accept

# 4. allow SSH ONLY from your admin source
sudo nft add rule inet lab input ip saddr 203.0.113.5 tcp dport 22 accept

#   >>> TEST: from ATTACKER (203.0.113.5) ssh works; from any OTHER IP, port 22 is filtered.

# 5. allow HTTPS from anywhere
sudo nft add rule inet lab input tcp dport 443 accept

# 6. log-then-drop is implicit via policy; add an explicit LOG so you can SEE drops
sudo nft add rule inet lab input log prefix \"lab-drop: \" level info counter
```

Watch the drops live (TARGET), while ATTACKER probes a blocked port:
```bash
sudo journalctl -kf | grep 'lab-drop'      # or: dmesg -w | grep lab-drop
```
From ATTACKER: `nmap -Pn -p 22,80,443,5432 <TARGET>` — 443 open, 22 open only from your IP, the rest filtered and
**logged**. Seeing your own probe appear in the log is the point of this part.

---

## Part C — The ordering lesson (break it on purpose)

Insert a broad allow **above** a specific deny and watch the deny die.

```bash
# add a specific deny for port 443 from ATTACKER, at the END:
sudo nft add rule inet lab input ip saddr 203.0.113.5 tcp dport 443 drop
#   >>> TEST: 443 from ATTACKER is now blocked (rule matched before policy). Good.

# now insert a broad accept for 443 at the TOP of the chain (handle 0):
sudo nft insert rule inet lab input tcp dport 443 accept
#   >>> TEST: 443 from ATTACKER works AGAIN — the broad accept above the deny wins.
```
**Lesson to write down:** first-match wins. The deny didn't change; its *position* did. This is the single most common
real-world firewall bug.

---

## Part D — Turn it into a versioned config file

Interactive rules vanish on reboot. Professionals keep rules as a **file** (Week-4 theme: rules-as-code).

Create `/etc/nftables-lab.conf`:
```nft
#!/usr/sbin/nft -f
flush ruleset

table inet lab {
  chain input {
    type filter hook input priority 0; policy drop;

    ct state established,related accept
    ct state invalid drop
    iif "lo" accept

    ip saddr 203.0.113.5 tcp dport 22 accept   # SSH from admin only
    tcp dport 443 accept                        # HTTPS public

    log prefix "lab-drop: " level info counter   # see what we deny
  }
  chain forward { type filter hook forward priority 0; policy drop; }
  chain output  { type filter hook output  priority 0; policy accept; }
}
```
Load and verify:
```bash
sudo nft -f /etc/nftables-lab.conf
sudo nft list ruleset
```
**Now diff it against intent.** Every line should map to a sentence you can say out loud. If it doesn't, delete it.

---

## Part E — The Docker trap (the one that fools everyone)

Prove to yourself that Docker bypasses the host firewall, then fix it.

```bash
# with your default-deny firewall loaded, publish a container port:
sudo docker run -d --name trap -p 8080:80 nginx

#   >>> TEST from ATTACKER:  curl http://<TARGET>:8080
#   It WORKS — even though nothing in your nft ruleset (or `ufw status`) allowed 8080.
#   Docker inserted its own NAT + accept rules below your view.

sudo iptables -t nat -L DOCKER -n          # see Docker's DNAT
sudo iptables -S DOCKER-USER               # the hook where YOUR rules must go
```

Two correct fixes — try both:
```bash
# FIX 1 — filter container traffic in DOCKER-USER (evaluated before Docker's accepts):
sudo iptables -I DOCKER-USER -i eth0 ! -s 203.0.113.5 -j DROP
#   >>> TEST: 8080 now reachable only from ATTACKER's IP.

# FIX 2 — don't expose publicly at all; bind to localhost:
sudo docker rm -f trap
sudo docker run -d --name trap -p 127.0.0.1:8080:80 nginx
#   >>> TEST: curl from ATTACKER fails; curl from TARGET's localhost works.
```
**Lesson to write down:** `ufw status` / `nft list ruleset` do **not** show the whole picture when Docker is running.
Always check `iptables -t nat -L` and `DOCKER-USER`. This is exactly the mechanism documented on the prod host.

---

## Cleanup
```bash
sudo docker rm -f trap
sudo nft delete table inet lab
sudo iptables -D DOCKER-USER -i eth0 ! -s 203.0.113.5 -j DROP 2>/dev/null || true
```

## Done-when (tick in progress-tracker)
- [ ] Default-deny proven from ATTACKER (all filtered before any allow).
- [ ] SSH-from-one-source and 443-public working and tested.
- [ ] Saw my own probe in the drop log.
- [ ] Broke and explained the ordering bug (Part C).
- [ ] Reproduced the Docker bypass AND fixed it two ways (Part E).
- [ ] Ruleset lives in a versioned file where every line maps to an intent.
