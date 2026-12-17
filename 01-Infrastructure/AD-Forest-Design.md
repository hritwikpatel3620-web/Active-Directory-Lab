# Lab 1 — Step 1.2: Active Directory Forest Design

**Status:** All nine design topics completed. Deployment and runtime validation are pending.

## 1.2.1–1.2.4 — Forest, tree, root and child domains

One forest, one contiguous DNS tree, three domains. Forest root: `hritwik.local`; child domains: `it.hritwik.local` and `sales.hritwik.local`. The forest shares schema and configuration partitions. Each domain has its own domain partition, domain administration and three domain-level FSMO roles. The root holds the Enterprise Admins and Schema Admins groups; the initial root DC holds the two forest-level FSMO roles.

The multi-domain design is for training. In production, use a single domain and OUs where sufficient, and prefer a subdomain of an owned registered DNS name (e.g. ad.example.com) instead of .local.

## 1.2.5 — Domain controllers

| DC | Domain | Simulated site | Host | Type |
|---|---|---|---|---|
| DC01 | hritwik.local | Edmonton HQ | A | Writable |
| DC02 | it.hritwik.local | Edmonton HQ | A | Writable |
| DC03 | sales.hritwik.local | Calgary Branch | B | Writable |
| DC04 | hritwik.local | Calgary Branch | B | Writable |

DC01 is deployed in Stage 3; remaining DCs in Stage 10. DC04 provides root-domain redundancy; child domains have only one DC each. Host capacity may require phased operation.

## Logical architecture

```mermaid
flowchart TD
  R["hritwik.local — forest root"]
  I["it.hritwik.local"]
  S["sales.hritwik.local"]
  R <-->|Parent-child trust| I
  R <-->|Parent-child trust| S
  R --- DC01["DC01 — HQ"]
  R --- DC04["DC04 — Branch"]
  I --- DC02["DC02 — HQ"]
  S --- DC03["DC03 — Branch"]
  DC01 <-.->|Root domain replication| DC04
```

## 1.2.6 — Organizational units

Proposed root-domain structure: custom user OUs for HR, Finance and Operations; workstation OUs for Desktops, Laptops and Kiosks; server OUs for File, Print and Application Servers; Security Groups, Service Accounts, Privileged Accounts, Disabled Accounts; retain default Domain Controllers OU. Use distinct custom parent names such as Corp-Users and Corp-Computers to avoid confusion with built-in containers. Final structure in Stage 5. OUs are management and delegation scopes, while security groups grant resource access.

## 1.2.7 — Global Catalog

All four writable DCs planned as GC servers. Each GC holds its own full domain partition and partial read-only replicas of other domains. GC supports forest-wide search, universal group membership and UPN resolution. LDAP 389/636; GC LDAP 3268/3269 (TLS on 636 and 3269).

## 1.2.8 — Trusts

Two automatic two-way transitive parent-child trusts. IT and Sales can authenticate through the root-domain trust path without a separate direct trust. Trust enables authentication; authorization still depends on permissions. Forest, external, shortcut, tree-root and realm trust concepts reviewed; only parent-child trusts required here.

## 1.2.9 — Security boundaries

Forest is the AD security boundary. Domains separate administration and replication; OUs delegate administration and scope GPOs; sites describe network topology. Domain administrator compromise may lead to forest compromise. Plan least privilege, separated privileged accounts, LAPS, delegation, GPO hardening and firewall segmentation.

## Planned validation

After deployment: Get-ADForest, Get-ADDomain, Get-ADDomainController -Filter *, Get-ADOrganizationalUnit -Filter *, Get-ADTrust -Filter *, dcdiag, repadmin /replsummary, netdom query fsmo, and DNS GC SRV lookup. Execute queries in the appropriate domain context. No runtime validation or screenshots exist for this design-only step.

Reference: https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/understanding-the-active-directory-logical-model

Next: Step 1.3 — Active Directory Sites Design.
