# AZ-104 Exam Domains Overview

**Exam objectives (updated 17 April 2026)**

These are the current AZ-104 exam domains and their weightings, based on Microsoft's study guide. Check the [Microsoft Learn study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/az-104/) before your exam in case anything changes.

| Domain | Weighting |
| --- | ---: |
| Manage Azure identities and governance | 20–25% |
| Implement and manage storage | 15–20% |
| Deploy and manage Azure compute resources | 20–25% |
| Implement and manage virtual networking | 15–20% |
| Monitor and maintain Azure resources | 10–15% |

The larger exam domains deserve more revision time, but questions often span multiple areas. For example, a VM scenario may also involve RBAC, Azure Policy, networking, monitoring, backup, and cost management.

## Identity and governance (20–25%)

Microsoft Entra users and groups, licences, guest users and SSPR, Azure RBAC role assignments and scope, Azure Policy, resource locks, tags, resource groups, subscriptions, management groups, budgets, cost alerts and Azure Advisor recommendations.

My shortcut:

```text
Who can do it?                    → RBAC
What configuration is allowed?    → Policy
What must not be changed/deleted? → Lock
How should it be labelled/costed? → Tags
Where should governance inherit?  → Management group
```

The usual mistake is treating RBAC and Policy as alternatives. RBAC controls who can perform actions and at what scope. Policy controls or audits resource configuration. A resource lock can prevent certain changes or deletions even when a user has sufficient RBAC permissions.

**Scope matters**. RBAC assignments at higher levels of the hierarchy can inherit downwards. Choose the narrowest scope that meets the requirement, rather than granting access more broadly than necessary.

## Storage (15–20%)

Storage account configuration, redundancy, encryption, object replication, Storage Explorer, AzCopy, storage firewalls and VNet rules, SAS, stored access policies, access keys, identity-based access for Azure Files, Blob containers, file shares, tiers, lifecycle management, versioning, snapshots and soft delete.

I split storage scenarios into three separate questions:

```text
Who/how can access it?  → Entra ID, SAS, key, firewall, VNet rule, private access
What failure must it survive? → Redundancy choice
What needs recovering? → Versioning, soft delete, snapshots, backup
```

Redundancy is not recovery from accidental deletion. A SAS provides delegated, limited access; it is not the same as an RBAC assignment. Also check whether an option is a Blob Storage feature or an Azure Files feature rather than assuming it applies to both.

## Compute (20–25%)

ARM templates and Bicep: read, change, export, convert, and deploy them. VMs: sizes, disks, encryption at host, moves, availability sets, availability zones, and VM Scale Sets. Containers: ACR, ACI, and Container Apps. App Service: plans, scaling, TLS, custom domains, backup, networking, and deployment slots.

The service choice tends to come first:

```text
Need OS control / server workload?        → VM
Need a set of matching VMs that scales?   → VM Scale Set
Need a simple container run?              → ACI
Need managed container app scaling?       → Container Apps
Need managed hosting for a web app/API?   → App Service
```

ACR stores images; it does not run them. ACI runs containers but is not a registry. App Service scaling belongs to the App Service plan.

For resilience, availability sets spread VMs across fault and update domains; availability zones spread them across separate zones in a region. They address different failure boundaries.

## Networking (15–20%)

VNets, subnets, peering, public IPs, UDRs, and connectivity troubleshooting. NSGs, ASGs, effective security rules, Bastion, service endpoints, private endpoints, Azure DNS, and internal/public Load Balancer.

Work through the traffic path:

```text
Can it reach the destination?                           → Address space, peering, route
Is traffic permitted?                                   → NSG effective rules
Need private PaaS access?                               → Private endpoint + DNS
Need secure browser-based RDP/SSH without VM public IP? → Bastion
```

A private endpoint gives a specific PaaS resource a private IP address in your VNet. A service endpoint still accesses the service through its public endpoint, but traffic from the VNet uses the Microsoft backbone. This difference — and the DNS configuration required for private endpoints — is a common exam discriminator.

VNet peering is not transitive. Check routes and peering settings rather than assuming two VNets can communicate through a third VNet.

Azure Load Balancer operates at Layer 4 (TCP/UDP). If the requirement depends on Layer 7 HTTP behaviour, such as URL-based routing, look at Application Gateway instead.

## Monitoring and recovery (10–15%)

Azure Monitor metrics, logs, queries, alerts, action groups, alert processing rules, Insights, Network Watcher, and Connection Monitor. Recovery Services vaults, Backup vaults, backup policies, restore, Site Recovery, failover, and backup reports/alerts.

Useful distinction:

```text
Need numerical time-series data?          → Metrics
Search and analyse recorded data?         → Logs
Detect a condition and respond?           → Alert rule + action group
Monitor connectivity between endpoints?   → Connection Monitor
Diagnose network connectivity?            → Network Watcher
Recover data or a workload?               → Azure Backup
Fail over a workload after a disaster?    → Azure Site Recovery
```

An alert rule detects a condition. An action group defines the notification or action to trigger. Alert processing rules can suppress notifications or apply an action group to alerts during specified conditions.

Azure Backup provides recovery points for restoring data or workloads. Azure Site Recovery replicates workloads to support disaster-recovery failover and failback. Both can be part of a recovery plan, but they are not interchangeable.

## What I would keep in mind in scenarios

- Look for the constraint that rules an option out: scope, private versus public path, protocol layer, recovery target, or management responsibility.
- Read “minimum permissions” and “must enforce” carefully. They often point towards RBAC scope and Azure Policy, respectively.
- If two options both work technically, prefer the one that meets the requirement with the least additional infrastructure or administrative overhead.
- Use the blueprint to see what Microsoft expects you to know. In a question, work out what is actually required and check which Azure service or setting meets it.
