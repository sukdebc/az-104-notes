# Azure Foundations and Resource Management

---

Resource Hierarchy • Management Groups • Subscriptions • Resource Groups • Azure Resource Manager • Management Plane and Data Plane • Regions • Availability Zones

Azure's resource hierarchy is the starting point for many administration questions. Work out which scope the requirement applies to before choosing where to assign access, policy, or other controls.

## Azure Resource Hierarchy
**Documentation:**
https://learn.microsoft.com/azure/azure-resource-manager/management/overview

```text
Microsoft Entra tenant
└── Root management group
    └── Management groups
        └── Subscriptions
            └── Resource groups
                └── Resources
```

The hierarchy determines where Azure RBAC, Azure Policy, and locks are applied. Settings assigned at a higher scope inherit to child scopes.

| Requirement | Azure boundary | Why |
| --- | --- | --- |
| Common governance across subscriptions | Management group | Policy and RBAC can inherit across child subscriptions |
| Billing, quota, or strong environment isolation | Subscription | Separate billing and management boundary |
| Resources deployed and retired together | Resource group | Shared lifecycle boundary |
| Cost, owner, or environment metadata | Tag | Classification only, not a boundary |

Use the lowest scope that meets the requirement. A subscription-wide assignment is convenient, but affects every resource group and resource below it.

> **EXAM TIP**
> Required configuration across several subscriptions → management group.
> Shared lifecycle within one subscription → resource group.

## Management Groups and Subscriptions
### Management Groups
**Documentation:**
https://learn.microsoft.com/azure/governance/management-groups/overview

Management groups provide a governance scope above subscriptions. Use them where subscriptions need the same access, compliance, or Azure Policy controls.

- A management group can contain subscriptions and child management groups.
- A subscription has one parent management group at a time. Moving it can change the Azure Policy assignments and RBAC access it inherits from the management group.
- Keep the hierarchy reasonably flat. A deep structure makes inherited access and policies harder to trace.
- The root management group applies to the entire Microsoft Entra tenant. Put only essential global controls there.

Typical management group boundaries are platform, workload type, or business requirements. Do not create one for every team or application.

### Subscriptions
A subscription is a billing and management boundary. It has its own quotas and limits, and contains resource groups.

Use separate subscriptions when there is a real boundary:

- Billing or chargeback
- Production versus non-production isolation
- Different owners or operational teams
- Compliance or data-residency requirements
- Quota isolation

Do not use a new subscription just to group a small set of related resources. A resource group is normally the right boundary for that.

## Resource Groups and Tags
**Documentation:**
https://learn.microsoft.com/azure/azure-resource-manager/management/overview#resource-groups

A resource group is a container for resources with a shared lifecycle. Put resources together when they are normally deployed, updated, and removed together.

- A resource belongs to one resource group at a time.
- A resource group belongs to one subscription and has a location for its metadata. Resources inside it can be in different regions.
- Deleting a resource group deletes its contained resources. It is a lifecycle boundary, not just a folder.
- Resource moves are supported only for some resource types and configurations. Check support before treating a move as a migration method.

Tags add metadata for ownership, environment, cost allocation, or automation. They do not create a lifecycle, access, or isolation boundary.

> **EXAM TIP**
> Group by lifecycle, not geography. A resource group can contain resources from different Azure regions.

## Azure Resource Manager
**Documentation:**
https://learn.microsoft.com/azure/azure-resource-manager/management/overview

Azure Resource Manager (ARM) is the management layer through which Azure resources are deployed and managed. It provides a consistent management model across Azure resources and supports deployments at different scopes.

For ARM templates, Bicep, deployment scopes and deployment behaviour, see [Note 07](07-arm-bicep-and-resource-deployment.md).

### Resource Movement

**Documentation:**
https://learn.microsoft.com/azure/azure-resource-manager/management/move-resources-overview

Azure supports moving resources between resource groups and subscriptions, subject to resource-type and configuration restrictions. A move changes the resource ID, so update scripts, templates, dashboards, or other references that use the old ID.


| Requirement | Approach |
| --- | --- |
| Move within the same subscription to another resource group | ARM resource move |
| Move to another subscription | ARM resource move |
| Move to another Azure region | Azure Resource Mover or supported service-specific relocation process |
| Move to another Microsoft Entra tenant | Not supported by the standard ARM resource move operation |

For a cross-subscription resource move:

- Source and destination subscriptions must belong to the same Microsoft Entra tenant.
- The resource type must support the move.
- Dependent resources may need to be moved together.
- The destination subscription must have sufficient quota and permissions.
- Some resources have additional restrictions or require special preparation.
- For a cross-subscription move, the resource and its dependent resources must be in the same source resource group and moved together. For example, move a VM and its managed disks as a dependency set.
- A ReadOnly lock on the source or destination resource group or subscription can block a move. Check and remove applicable locks before starting; the move operation also locks both source and destination resource groups while it runs. Existing workloads continue running, but resource changes are blocked during the move.
- Recreate direct role assignments at the destination and recheck inherited RBAC, Policy and tags against the destination scope. Do not assume source-scope governance automatically applies after the move.
- The move requires `Microsoft.Resources/subscriptions/resourceGroups/moveResources/action` on the source resource group and `Microsoft.Resources/subscriptions/resourceGroups/write` on the destination resource group.

A resource move between resource groups or subscriptions is generally a management-scope change. It does not automatically change the resource's Azure region.

### Azure Resource Mover

**Documentation:**
https://learn.microsoft.com/azure/resource-mover/overview

Azure Resource Mover helps relocate supported Azure resources between regions.

It helps with:

- Identifying dependencies between resources.
- Preparing resources for relocation.
- Configuring destination resources.
- Initiating and validating the move.
- Testing the move before committing it.

Typical process:

```text
Select source resources
        ↓
Identify dependencies
        ↓
Prepare destination resources
        ↓
Initiate move
        ↓
Validate destination
        ↓
Commit or discard
        ↓
Clean up source resources
```

Not every Azure resource can be moved using Azure Resource Mover. Check the supported resource types and service-specific relocation guidance.

> **EXAM TIP**
> Resource group/subscription change → ARM resource move.
> Cross-region relocation → Azure Resource Mover or the service-specific relocation process.
> Cross-tenant move → transfer or recreate resources using an appropriate migration approach; not a standard ARM resource move.

## Management Plane and Data Plane
**Documentation:**
https://learn.microsoft.com/azure/azure-resource-manager/management/control-plane-and-data-plane

| Management plane (ARM) | Data plane |
| --- | --- |
| Create a storage account | Read or write blobs |
| Create a VM | RDP or SSH to the VM |
| Configure a Key Vault | Read a secret from the vault |

Management-plane requests go through ARM. This is where Azure applies resource locks, records Activity Log events, and evaluates Azure RBAC and Policy for resource-management operations.

Data-plane access uses the resource's own endpoint and can need different permissions or credentials. A lock can stop deletion of a database resource, but it does not stop a user with database access from deleting rows.

> **EXAM TIP**
> A management-plane control does not automatically protect the data inside the resource. Check the service's data-plane permissions and access model.

## Azure Regions and Availability Zones
### Regions
**Documentation:**
https://learn.microsoft.com/azure/reliability/regions-overview

A region is a set of Azure datacentre and networking infrastructure in a geographic area. Choose a region based on latency, data residency, service and SKU availability, cost, and the resilience options available there.

Region pairs can help some Azure services with geo-replication and disaster recovery. Do not assume every region is paired or that pairing is required for every cross-region design. Many newer regions are nonpaired, and some services support geo-replication between arbitrary regions. Check the individual service's regional and replication support rather than relying on region pairing.

### Availability Zones
**Documentation:**
https://learn.microsoft.com/azure/reliability/availability-zones-overview

Availability zones are physically separate datacentre groups within a supported region. They have independent power, cooling, and networking.

| Requirement | Design choice |
| --- | --- |
| Survive a zone failure | Zonal or zone-redundant deployment where the service supports it |
| Survive a regional outage | Second region with replication, backup, or failover design |
| Need both levels of protection | Multi-zone and multi-region design |

Zonal resources are pinned to a chosen zone. Zone-redundant services are spread across zones by Azure. Support varies by region, service, and SKU, so do not assume a workload is zone resilient by default.

Availability sets use fault and update domains; availability zones use separate datacentres. See [Note 08 — Virtual Machines and Scale Sets](08-virtual-machines-and-scale-sets.md) for the compute availability choice.

## Common Pitfalls
- Using a management group for application lifecycle grouping instead of governance across subscriptions.
- Assuming a resource group's location forces all contained resources into that region.
- Treating tags as an access-control or isolation boundary.
- Applying broad RBAC or Azure Policy assignments without considering inherited impact.
- Assuming every resource type supports moves, or that moving a resource changes its region.
- Expecting management-plane locks or RBAC to control data-plane actions.
- Treating availability zones as protection against a complete regional outage.
- Assuming zone support exists for every service, SKU, and region.

## Design Considerations
Start with the requirement boundary:

- Organisation-wide governance → management group
- Billing, quota, or isolation → subscription
- Shared deployment and retirement → resource group
- Metadata and reporting → tags

For resilience, first identify whether the failure to tolerate is a single zone or an entire region. Multi-zone design improves in-region availability, while regional recovery requires a separate design with defined RTO and RPO.

Keep governance broad only where it genuinely needs to be broad. Centralised Policy and RBAC reduce repeated configuration, but overly broad assignments increase the blast radius and make exceptions harder to manage.
