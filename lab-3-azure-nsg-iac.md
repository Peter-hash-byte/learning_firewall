# Lab 3 — Azure NSG + rules-as-code (defense in depth)

**Prereq:** an Azure subscription (free tier is enough) and the `az` CLI (`az login`). Optional but recommended:
Terraform for the IaC half. You'll express **one policy** two ways and reconcile them.

> **The point of this lab:** a cloud NSG sits *in front of* the host firewall — two independent layers (defense in
> depth), which is exactly the "assume Azure NSG in front, confirm it" note in the cloud doc. And expressing the policy
> **as code** is what turns "similar rules everywhere" into "identical *by policy*, with reviewed exceptions."

---

## The policy we will implement (write it in English first)

> 1. HTTPS (443) is public.
> 2. SSH (22) is reachable **only** from the management CIDR.
> 3. The database port (5432) is **never** public.
> 4. Everything else inbound is denied.

Every rule below must trace to one of those four lines. That traceability *is* the skill.

---

## Part A — NSG via the CLI

Set variables (replace the mgmt CIDR with yours):
```bash
RG=fw-lab-rg
LOC=westeurope
NSG=prod-nsg
MGMT_CIDR=203.0.113.0/24

az group create -n $RG -l $LOC
az network nsg create -g $RG -n $NSG
```

Rules — **lower priority number = evaluated first** (100 before 200). NSGs are **stateful**, so you do *not* write
return-traffic rules (Azure handles it — contrast with nftables/MikroTik where you write the conntrack rule yourself).
```bash
# 1. HTTPS public
az network nsg rule create -g $RG --nsg-name $NSG -n allow-https \
  --priority 100 --direction Inbound --access Allow --protocol Tcp \
  --destination-port-ranges 443 --source-address-prefixes '*'

# 2. SSH from mgmt only
az network nsg rule create -g $RG --nsg-name $NSG -n allow-ssh-mgmt \
  --priority 110 --direction Inbound --access Allow --protocol Tcp \
  --destination-port-ranges 22 --source-address-prefixes $MGMT_CIDR

# 3. Explicitly deny DB from everywhere (belt-and-braces; the default deny also covers it)
az network nsg rule create -g $RG --nsg-name $NSG -n deny-postgres \
  --priority 120 --direction Inbound --access Deny --protocol Tcp \
  --destination-port-ranges 5432 --source-address-prefixes '*'

# 4. (default) Azure's built-in DenyAllInbound at priority 65500 handles "everything else"
az network nsg rule list -g $RG --nsg-name $NSG -o table
az network nsg rule list -g $RG --nsg-name $NSG --include-default -o table   # see the built-in rules
```

**Reading exercise:** run the `--include-default` list and find `AllowVNetInBound`, `AllowAzureLoadBalancerInBound`,
and `DenyAllInBound (65500)`. Understanding these built-ins is half of NSG fluency — many "why is this reachable?"
puzzles are an over-broad `AllowVNetInBound`.

---

## Part B — The same policy as Terraform (rules-as-code)

`main.tf`:
```hcl
resource "azurerm_network_security_group" "prod" {
  name                = "prod-nsg"
  location            = var.location
  resource_group_name = var.rg

  security_rule {
    name                       = "allow-https"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_address_prefix      = "*"
    source_port_range          = "*"
    destination_address_prefix = "*"
    destination_port_range     = "443"
  }
  security_rule {
    name                       = "allow-ssh-mgmt"
    priority                   = 110
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_address_prefix      = var.mgmt_cidr   # one variable, one place to change
    source_port_range          = "*"
    destination_address_prefix = "*"
    destination_port_range     = "22"
  }
  security_rule {
    name                       = "deny-postgres"
    priority                   = 120
    direction                  = "Inbound"
    access                     = "Deny"
    protocol                   = "Tcp"
    source_address_prefix      = "*"
    source_port_range          = "*"
    destination_address_prefix = "*"
    destination_port_range     = "5432"
  }
}
```
```bash
terraform init && terraform plan     # READ the plan — it's the review artefact
terraform apply
```
**Why this matters:** the `plan` output is a reviewable diff. Change `mgmt_cidr` in one variable and every dependent
rule updates consistently. "Similar rules across hosts" becomes "one module, reviewed exceptions" — the exact remedy
from the multi-tenancy methodology.

---

## Part C — Reconcile the two layers (defense in depth)

Now you have an NSG (cloud edge) *and*, from Lab 1, an nftables host firewall. Put them side by side and answer:

- Does the **host firewall** also deny 5432 publicly, independently of the NSG? (It should — never rely on one layer.)
- If someone deleted the `deny-postgres` NSG rule tomorrow, would the host still be safe? (Defense in depth = yes.)
- Are the two layers **consistent**? A port open at the NSG but closed at the host is confusing; document why, or fix it.

Write the reconciliation in `progress-tracker.md` as a small table: *port · NSG says · host says · intended · consistent?*

---

## Cleanup
```bash
terraform destroy      # if used
az group delete -n $RG --yes --no-wait
```

## Done-when (tick in progress-tracker)
- [ ] NSG implements the four-line policy; each rule traces to one line.
- [ ] Read the built-in default rules and can explain `DenyAllInBound` + `AllowVNetInBound`.
- [ ] Same policy expressed as Terraform; read the `plan` diff.
- [ ] Reconciled NSG vs host firewall in a table; confirmed each layer stands alone (defense in depth).
- [ ] Can explain why identical-by-code beats identical-by-copy.
