# Azure Governance and Cost Management

Azure Policy • Resource Locks • Tags • Governance Scope • Cost Management • Budgets • Azure Advisor

These controls build on the Azure resource hierarchy. The first question is what you need to achieve: grant access, enforce a configuration, prevent a management action, organise resources, or keep track of spending.

For the resource hierarchy and subscription boundaries, see [Azure Foundations and Resource Management](01-azure-foundations-and-resource-management.md#azure-resource-hierarchy).

---

## Governance Controls
| Requirement | Azure control | Why |
| --- | --- | --- |
| Grant a user or workload permission | Azure RBAC | Controls who can perform an action |
| Restrict or audit resource configuration | Azure Policy | Evaluates the resource against a rule |
| Prevent accidental change or deletion | Resource lock | Restricts management-plane operations |
| Identify ownership, environment, or cost centre | Tag | Adds metadata for filtering and reporting |

For scopes and Azure RBAC inheritance, see [Azure Role-Based Access Control](02-identity-and-access.md#azure-role-based-access-control).

## Azure Policy
**Documentation:**
https://learn.microsoft.com/azure/governance/policy/overview

Azure Policy evaluates whether resources meet organisational standards. It does not grant permissions. Use Azure RBAC for permissions and Azure Policy for permitted configuration.

```text
Definition  → rule to evaluate
Initiative  → collection of related definitions
Assignment  → apply a definition or initiative at a scope
```

Policy assignments can be made at management group, subscription, resource group, or resource scope. Child resources inherit assignments from parent scopes. Use an initiative when several related policies need to be assigned and tracked together.

| Policy effect | Use it when |
| --- | --- |
| `audit` | Identify non-compliant resources without blocking deployment |
| `auditIfNotExists` | Check for a related setting or resource that should exist |
| `deny` | Block non-compliant create or update requests |
| `modify` | Add or change supported properties, such as tags |
| `deployIfNotExists` | Deploy a related configuration when it is missing |

Start with `audit` or `auditIfNotExists` when introducing a new policy. Moving straight to `deny` can break existing deployment automation or workloads that are already non-compliant.

`modify` and `deployIfNotExists` can remediate existing non-compliant resources, but the policy assignment needs a managed identity with the required permissions. Existing resources normally need a remediation task; assigning the policy alone is not enough.

> **EXAM TIP**
> Must prevent an unsupported SKU or region from being deployed → `deny`.
> Must find resources without a required setting first → `audit` or `auditIfNotExists`.

Other effects that appear in questions:

| Effect | Behaviour |
| --- | --- |
| `append` | Adds fields to a request during create or update (for example, an extra IP rule). Older than `modify`, and doesn't remediate existing resources |
| `denyAction` | Blocks specific actions, currently **delete**, on matching resources. It's policy-based delete protection, scoped by rule rather than by lock |
| `disabled` | Turns the policy off for that assignment without deleting it |
| `manual` | Compliance is attested by a person, not evaluated by Azure |

Policy evaluation order: `disabled` is checked first, then `append`/`modify`, then `deny`, then `audit`. `auditIfNotExists` and `deployIfNotExists` run after the resource is created.

### Exclusions vs Exemptions

| | Exclusion | Exemption |
| --- | --- | --- |
| Set on | The **assignment** (child scopes to skip) | A separate **exemption** resource at a scope or on one resource |
| Effect on compliance | Resources aren't evaluated | Resources show as **Exempt**, with a category: **Waiver** or **Mitigated** |
| Expiry | None | Optional expiry date |
| Typical use | "Apply to every RG except RG-Global" | "Temporarily allow this one resource, with a reason, until a date" |

### When Policy Evaluates

- A resource is evaluated when it's created or updated in a scope with an assignment.
- A **new or updated assignment** starts an evaluation of the scope. It doesn't happen instantly, so expect a short delay before compliance appears.
- A standard compliance scan runs **every 24 hours**. Trigger one on demand with `az policy state trigger-scan` (or `Start-AzPolicyComplianceScan`).
- `deny` affects only new create and update requests. Existing non-compliant resources are reported but not removed.
- Policy needs the resource provider to be evaluated: a resource type nobody deployed yet can't be non-compliant.

## Resource Locks
**Documentation:**
https://learn.microsoft.com/azure/azure-resource-manager/management/lock-resources

Resource locks protect deployed infrastructure from accidental management changes. A lock overrides Azure RBAC permissions and is inherited by child resources.

| Lock | Allows | Blocks |
| --- | --- | --- |
| CanNotDelete | Read and modify | Delete |
| ReadOnly | Read | Modify and delete |

Locks can be applied to subscriptions, resource groups, and resources. They cannot be applied to management groups.

When locks exist at several levels, the **most restrictive** applies. A ReadOnly lock on the resource group beats a CanNotDelete lock on a resource inside it. A lock blocks even an Owner until the lock is removed. Deleting a resource group with a lock anywhere inside it fails.

Use CanNotDelete for a critical shared resource where normal updates must continue. Use ReadOnly only where configuration changes must stop too. ReadOnly can block operations that appear harmless but require a management-plane write.

Locks apply to the management plane only. They do not stop data-plane operations, such as deleting rows from a database or blobs from a storage account.


### Resource lock behaviour and permissions

A **ReadOnly** lock can block more than ordinary edits because some read operations use management-plane `POST` requests.

Examples:
- A ReadOnly lock on a storage account can block listing account keys and creating a blob container.
- A ReadOnly lock on a resource group containing a VM can block VM start or restart operations.
- A **CanNotDelete** lock prevents deletion but still allows supported updates.

Managing locks requires `Microsoft.Authorization/*` or `Microsoft.Authorization/locks/*` permissions. **Owner** and **User Access Administrator** have them. Microsoft says some specialised built-in roles also do, without listing them, so use a custom role with `locks/*` for least privilege. **Contributor** cannot create or remove locks.

A lock is inherited by resources under its scope. Check both the resource and its parent scopes when an operation unexpectedly fails.

## Tags
**Documentation:**
https://learn.microsoft.com/azure/azure-resource-manager/management/tag-resources

Tags are key-value metadata applied to subscriptions, resource groups, and resources. Use them for ownership, environment, application, or cost-centre information.

Tags do not inherit automatically from a resource group to its resources. Use Azure Policy if a tag must be applied or enforced consistently.

Tags are plain text. Do not put passwords, connection strings, or other secrets in them. Not every resource type supports tags, so check support if a tagging policy depends on a particular service.

Cost Management can use tag inheritance to show resource-group or subscription tags on cost records. This improves reporting but does not add the tag to the underlying resource.

> **EXAM TIP**
> Required tag on every new resource → Azure Policy.
> Find or allocate costs by owner or environment → tags plus Cost Management.

## Cost Management, Budgets, and Advisor
### Cost Management and Budgets
**Documentation:**
https://learn.microsoft.com/azure/cost-management-billing/costs/cost-mgt-alerts-monitor-usage-spending

Cost Analysis shows where costs are coming from. A budget sets a cost or usage threshold and sends alerts when actual or forecast spend reaches it.

Budgets are an early-warning control. They do not stop resources or prevent charges by default. At subscription and resource-group scope, a budget alert can notify an action group, which can trigger automation if a response is required.

Use budgets at the scope that owns the spending. Use tags to break that scope down by team, application, or environment in Cost Analysis.

### Azure Advisor
**Documentation:**
https://learn.microsoft.com/azure/advisor/advisor-overview

Azure Advisor analyses resource configuration and usage telemetry. It makes recommendations across cost, reliability, security, performance, and operational excellence.

Advisor is a recommendation engine, not an enforcement mechanism. Review the workload requirement before acting on a recommendation. An underused VM may be deliberate for failover capacity, and resizing it could reduce resilience.

> **EXAM TIP**
> Need proactive cost, reliability, performance, or security recommendations → Azure Advisor.
> Need notification when spend reaches a threshold → Cost Management budget alert.

## Management Group Details

**Documentation:**
https://learn.microsoft.com/azure/governance/management-groups/overview

- Up to **six levels** of management groups below the root, not counting the root or subscription levels.
- Up to **10,000** management groups per directory.
- Each management group and subscription has **exactly one parent**.
- The **Tenant Root Group** is created automatically. Nobody has access to it by default, until a Global Administrator elevates access.
- Moving a subscription needs write access on the subscription (for example, **Owner**) **and** on both the current and the target parent management groups (for example, **Management Group Contributor**). Moving from the root needs only the target permission.
- Moving a subscription immediately changes the RBAC and Policy it **inherits**. Check both hierarchies before moving.

## Numbers Worth Knowing

| Item | Value |
| --- | --- |
| Management group depth | 6 levels (excluding root and subscription) |
| Management groups per directory | 10,000 |
| Standard Policy compliance scan | Every 24 hours |
| Lock types | 2 (CanNotDelete, ReadOnly); not available on management groups |
| Tags per resource, resource group or subscription | 50 tag name/value pairs |
| Tag name / value length | 512 / 256 characters (128 for tag names on storage accounts) |

## Common Pitfalls
- Using Azure Policy when the requirement is to grant or remove a user's permission. Use Azure RBAC for access.
- Using a lock to enforce a configuration standard. A lock prevents management actions; it does not validate configuration.
- Applying `deny` without understanding the impact on existing resources and deployment automation.
- Expecting `modify` or `deployIfNotExists` to remediate existing resources without the required managed identity and remediation task.
- Assuming a resource lock prevents deletion of data through the service's data plane.
- Treating tags as an access, lifecycle, or security boundary.
- Assuming resource-group tags automatically appear on resources.
- Confusing an exclusion (set on the assignment) with an exemption (Waiver or Mitigated, optional expiry).
- Expecting a new `deny` assignment to fix or delete resources that already exist.
- Treating a budget as a hard spending cap. It alerts unless an action group and automation are configured.
- Acting on an Advisor recommendation without checking the workload's availability, performance, or capacity requirements.

## Design Considerations
- Shared configuration standard across subscriptions → management group Policy assignment.
- Required setting, but uncertain impact → start with `audit`, then enforce when ready.
- Critical resource should not be deleted → CanNotDelete lock at the narrowest useful scope.
- Normal updates must also stop → ReadOnly lock, after checking operational impact.
- Consistent ownership and cost reporting → tags enforced with Azure Policy.
- Spending needs visibility only → Cost Analysis and budget alerts.
- Spending threshold needs an operational response → budget alert plus action group and automation.
- Recommendation conflicts with workload design → validate the trade-off before applying it.
