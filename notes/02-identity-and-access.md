# Identity and Access

Microsoft Entra ID • Users and Groups • Group Types and Nesting • Role-Assignable Groups • Group-Based Licensing • Custom Security Attributes • Deleting and Restoring • Guest Users • Licences • SSPR • Azure RBAC • Role Assignments • Managed Identities

Start with the identity and the task: who needs access, what do they need to do, and where should that permission apply? Keep Microsoft Entra directory roles separate from Azure RBAC roles; they control different things.

---

## Microsoft Entra Users, Groups, and Licences
**Documentation:**
https://learn.microsoft.com/entra/identity/users/

Microsoft Entra ID is the identity directory for users, groups, applications, and managed identities. Use it to manage the identities. Use Azure RBAC to authorise access to Azure resources.

Groups are the normal way to grant the same access, application assignment, or licence to several users. Assign an Azure role to a group where possible instead of creating matching role assignments for each user.

| Requirement | Better choice | Why |
| --- | --- | --- |
| Give a team the same Azure access | Group + Azure RBAC role assignment | Membership changes do not require changing resource access repeatedly |
| Assign a Microsoft 365 licence to many users | Group-based licensing | Centralised licence management |
| Grant an individual exception | Direct role assignment | Use sparingly and document it |
| Give an application or Azure workload access | Service principal or managed identity | Not a user account |

Dynamic groups reduce manual membership management when a reliable user attribute can drive the rule. Dynamic user or device membership requires Microsoft Entra ID P1 (or Intune for Education); for user-based groups, the tenant needs a qualifying licence for each unique user who is a member of one or more dynamic groups. Check the separate licensing requirements for group-based licensing.

Licences enable services and features. They do not grant access to an Azure subscription, resource group, or resource. Azure RBAC does that.

### Group types

**Documentation:**
[Learn about groups and membership types](https://learn.microsoft.com/entra/fundamentals/concept-learn-about-groups) · [Group types in Microsoft Graph](https://learn.microsoft.com/graph/api/resources/groups-overview)

The group type matters when a question asks about nesting, licensing, role assignments or deletion. Check the type before choosing the action.

| Group type | Graph properties | Managed in | Members | Use it for |
| --- | --- | --- | --- | --- |
| **Security group** | `securityEnabled: true`, `mailEnabled: false` | Entra admin center | Users, devices, service principals, **other groups** | Access to apps and resources, Azure RBAC, Conditional Access, group-based licensing |
| **Microsoft 365 group** | `groupTypes: ["Unified"]`, `mailEnabled: true`, `securityEnabled` true or false | Entra or Microsoft 365 admin center | **Users only** (guests allowed) | Collaboration: shared mailbox, Teams, SharePoint site, Planner |
| **Mail-enabled security group** | `mailEnabled: true`, `securityEnabled: true` | **Exchange / Microsoft 365 admin center only** (read-only in Entra and Graph) | Users | Access control plus email to the group |
| **Distribution group** | `mailEnabled: true`, `securityEnabled: false` | **Exchange / Microsoft 365 admin center only** | Users, contacts | Email distribution only; no access control |
| **Synced from on-premises AD** | `onPremisesSyncEnabled: true` | **On-premises AD only** | Whatever AD syncs | Hybrid; change it in AD and let sync update Entra |

- Users and service principals can own security groups and Microsoft 365 groups. **A group can't be an owner.** A group can have at most 100 owners.
- **The group type can't be changed after creation.** To change it, delete the group and create a new one. You *can* change the membership type later, except on a role-assignable group.
- At least **Groups Administrator** or **User Administrator** is needed to create groups in the admin center. A non-admin user can create up to 250 groups, if the tenant allows self-service group creation.

### Membership types

**Documentation:**
https://learn.microsoft.com/entra/identity/users/groups-dynamic-membership

| Membership type | How members get in | Notes |
| --- | --- | --- |
| **Assigned** | An admin or owner adds them | The only option for role-assignable groups |
| **Dynamic user** | A rule on user attributes | Works for security and Microsoft 365 groups |
| **Dynamic device** | A rule on device attributes | **Security groups only**, because Microsoft 365 groups can't contain devices |

Dynamic membership rules to remember:

- **Licensing:** Microsoft Entra ID P1 (or Intune for Education) for **each unique user** who is a member of any dynamic group. You don't assign the licence to each user, but you must own enough. Device members need no licence.
- **You can't manually add or remove members** of a dynamic group. Change the user's attribute or the rule instead.
- A rule covers users **or** devices, never both. A device rule can use only device attributes (not the device owner's attributes).
- Supported user properties include `department`, `jobTitle`, `city`, `usageLocation`, `userType`, `proxyAddresses` and `assignedPlans`. On-premises `extensionAttribute1`–`15` and custom `extension_<appId>_<name>` attributes also work as strings. Custom security attributes aren't in the supported-property list (see below).
- A rule can be up to 3,072 characters. A tenant can have up to 15,000 dynamic groups and dynamic administrative units combined.

```text
user.department -eq "Sales"
(user.department -eq "Sales") -or (user.department -eq "Marketing")
(user.userType -eq "Member") -and (user.usageLocation -eq "GB")
device.deviceOSType -eq "Windows"
```

> **EXAM TIP**
> "Users should be added automatically when Department = Finance" → dynamic user group, P1.
> "Add a device to the group" → it must be a **security** group (assigned or dynamic device).
> "Add this one extra user to the dynamic group" → not possible. Change the rule or the user's attribute, or use a separate assigned group.

### Nesting: what can go inside what

**Documentation:**
[Manage groups – add a group to another group](https://learn.microsoft.com/entra/fundamentals/how-to-manage-groups) · [Service limits – nested groups](https://learn.microsoft.com/entra/identity/users/directory-service-limits-restrictions)

Only **security groups** nest in a supported way. Everything else in this table is a "no".

| Add this… | …into this | Supported? |
| --- | --- | --- |
| Security group | Security group | **Yes** |
| Security group | Microsoft 365 group | No |
| Microsoft 365 group | Security group | No |
| Microsoft 365 group | Microsoft 365 group | No |
| Security group | Mail-enabled security group | No |
| Any group | **Role-assignable group** | No |
| Any group | Group synced from on-premises AD | No (manage on-premises) |
| Distribution group | Any nesting in Entra | No |

Microsoft Graph exposes a `disableNesting` property for eligible security groups. It is documented in the **beta API**, so treat it as supporting knowledge rather than a normal AZ-104 configuration step. Beta APIs can change and are not recommended for production use.

### Does a nested member actually get the access?

Being *allowed* to nest isn't the same as the nested members *receiving* what the parent group was given. This is the most common trap.

| What was assigned to the parent group | Do members of a nested group get it? |
| --- | --- |
| Azure RBAC role assignment on an Azure scope | **Yes.** Azure RBAC evaluates group membership transitively |
| Conditional Access policy scoped to the group | **Yes** |
| SSPR scoped to a selected group | **Yes** |
| Scope for who can Entra join or register devices | **Yes** |
| Group claims in tokens | **Yes** (nested groups the user belongs to are included) |
| **Enterprise app / SSO assignment and provisioning** | **No.** Only direct members of the assigned group |
| **Group-based licensing** | **No.** Only first-level (direct) members get the licence |
| Entra role through a role-assignable group | N/A, because nesting into a role-assignable group is blocked |

Microsoft's Azure RBAC overview says role assignments are **transitive for groups**. Some third-party practice explanations say Azure RBAC doesn't support nested groups. They're mixing it up with **role-assignable groups**, which hold *Entra* roles and block nesting.

> **EXAM TIP**
> GroupA (licensed with E5 + P2) contains GroupB, and User1 is in GroupB only → User1 **does not** get the licence.
> The same GroupA has Contributor on RG1 → User1 **does** get Contributor.

### Which group for which requirement

| Requirement | Pick | Watch for |
| --- | --- | --- |
| Give a team access to Azure resources (RBAC) | Security group | Nesting works; assign at the narrowest scope |
| Assign a **Microsoft Entra role** (for example, Helpdesk Administrator) to a group | **Role-assignable** security or Microsoft 365 group | See the next section; it must be created that way |
| Assign licences to many users | Security, mail-enabled security or Microsoft 365 group | Direct members only; usage location needed |
| Assign users to an enterprise app | Group assignment (needs P1 or higher) | Nested members don't get access |
| Teams, SharePoint, shared mailbox, guest collaboration | Microsoft 365 group | Users only; no devices, no nested groups |
| Email only | Distribution group | Created in the Exchange or Microsoft 365 admin center |
| Access control **and** email | Mail-enabled security group | Created in the Exchange or Microsoft 365 admin center; can't contain security groups |
| Target devices (Intune, policies) | Security group (assigned or dynamic device) | Microsoft 365 groups can't hold devices |
| Membership driven by attributes | Dynamic group | P1 per unique member user; no manual members |
| Expire unused groups after N days | Group expiration policy | **Microsoft 365 groups only** |

### Role-assignable groups

**Documentation:**
https://learn.microsoft.com/entra/identity/role-based-access-control/groups-concept

Only a **role-assignable** group can be given a Microsoft Entra role (directory role). Azure RBAC roles can be assigned to any security group, so this rule applies to Entra roles only.

- Set **"Microsoft Entra roles can be assigned to the group" = Yes** (`isAssignableToRole: true`) **when you create the group**. It can't be turned on for an existing group, and it can't be turned off later.
- Security or Microsoft 365 group, **Assigned membership only** (no dynamic), and **no groups as members**.
- Requires **Microsoft Entra ID P1**. PIM just-in-time activation of the role requires **P2**.
- Creating one requires at least **Privileged Role Administrator**. By default only Privileged Role Administrators manage membership, unless you add group owners.
- Members are protected: changing their credentials or MFA needs **Privileged Authentication Administrator** (or higher), not a Helpdesk or User Administrator.
- Maximum **500** role-assignable groups per tenant. You can't assign Entra roles to groups synced from on-premises.
- Deleted role-assignable groups are soft-deleted for 30 days, and their owners can restore them.

> **EXAM TIP**
> "Assign the Helpdesk Administrator role to existing group Group1" → not possible if Group1 wasn't created as role-assignable. Create a new role-assignable group and move the members.
> "Role-assignable group with dynamic membership" → not supported.

### Licences: P1, P2 and group-based licensing

**Documentation:**
[Group-based licensing](https://learn.microsoft.com/entra/fundamentals/concept-group-based-licensing) · [Rules and limitations](https://learn.microsoft.com/entra/identity/users/licensing-group-advanced)

| Capability | Minimum Entra licence |
| --- | --- |
| Users, groups, basic SSO, security defaults | Free |
| Dynamic groups, group-based licensing, role-assignable groups, Conditional Access, SSPR with on-premises writeback, administrative units (for the scoped admins), group-based app assignment | **P1** (also included in Microsoft 365 E3/E5 and Business Premium) |
| Privileged Identity Management (PIM), ID Protection risk-based policies, access reviews | **P2** (or Entra ID Governance for the governance features) |
| Custom security attributes | Included in every edition |

How group-based licensing behaves:

- Supported on **security groups, mail-enabled security groups and Microsoft 365 groups**. Assign licences in the Entra admin center or the Microsoft 365 admin center.
- **Nested groups aren't supported.** Only direct members of the licensed group get the licence.
- **Usage location:** a licence can't be assigned to a user without one. With group-based licensing, a user with no usage location **inherits the tenant's location**. A *directly* assigned licence fails instead.
- To assign licences you need at least **License Administrator**, Groups Administrator or User Administrator.
- A user can hold the same product **directly and through a group**. This is fine, and the licence uses one seat.
- **You can't remove an inherited licence from one user on the user's licence page.** Remove the user from the group, or turn off service plans on the group's assignment.
- When moving a user between licensed groups, **add to the new group first, check the licence, then remove from the old group**. Doing it the other way round briefly removes their services.

Common processing errors:

| Error | Cause | Fix |
| --- | --- | --- |
| Not enough licences | The group needs more seats than are free | Buy more, or free seats from unused direct assignments |
| Conflicting service plans | E.g. E1 assigned directly and E3 through a group (Exchange Plan 1 vs Plan 2) | Remove the direct licence, or disable one plan |
| Other products depend on this licence | Removing a product another product needs | Remove the dependent product first |
| Usage location isn't allowed | The service isn't available in the user's country | Change the location, or remove the user from the group |
| Add-on assigned alone | An add-on without its base product | Assign the base product and add-on in the same group |

If one product on a group fails for a user, the other products on that group may not be assigned to that user either.

### Custom security attributes

**Documentation:**
https://learn.microsoft.com/entra/fundamentals/custom-security-attributes-overview

Custom security attributes are business-specific key-value pairs (for example, `Project = Phoenix`, `CostCentre = 1234`) that you define in Entra and use for access decisions. They're separate from normal user properties so that only specific roles can see or change them.

| Question | Answer |
| --- | --- |
| Which objects can have them? | **Users and enterprise applications (service principals) only.** **Not groups**, not devices |
| Licence? | None. Included in all editions |
| Structure | **Attribute set** → **attribute definitions** (Boolean, Integer or String; single or multi-value; optional predefined values) → values on objects |
| Who defines them? | **Attribute Definition Administrator** |
| Who assigns values? | **Attribute Assignment Administrator** |
| Who can read them? | Attribute Definition Reader / Attribute Assignment Reader |
| Does Global Administrator have access? | **No, not by default.** A Global Administrator must assign themselves an attribute role first |
| Scope of the attribute roles | Tenant, or a single attribute set (to delegate one set to one team) |
| What are they used for? | **Azure ABAC conditions** on role assignments (for example, Storage Blob Data Reader only where the user's `Project` matches the blob index tag), and filtering users and apps |
| Can they drive dynamic group membership? | Not listed as a supported dynamic-rule property. Use `extensionAttribute1–15` or directory extension attributes for dynamic rules |
| Are they sent in tokens? | No. They aren't supported in SAML or JWT claims |
| Can they be deleted? | No. Definitions are **deactivated**, not deleted. Each tenant can have 500 active definitions and 500 attribute sets, with up to 50 values per object |

An attribute can be changed from "only predefined values" Yes to No, but not from No to Yes.

> **EXAM TIP**
> "Tag Group1 with a custom security attribute" → not possible, because groups aren't supported.
> "Global Administrator can't see the attribute set" → expected. Assign Attribute Definition Administrator or Attribute Assignment Administrator.
> "Fine-grained blob access per project without many role assignments" → ABAC condition using a custom security attribute on the user.

### Deleting and restoring users and groups

**Documentation:**
[Restore deleted users](https://learn.microsoft.com/entra/fundamentals/users-restore) · [Restore deleted groups](https://learn.microsoft.com/entra/identity/users/groups-restore-deleted) · [Recover from deletions](https://learn.microsoft.com/entra/architecture/recover-from-deletions)

**What is soft-deleted (restorable for 30 days):**

| Object | Delete behaviour |
| --- | --- |
| User | Soft-deleted for **30 days**, then permanently deleted automatically (can't be stopped) |
| Microsoft 365 group (assigned or dynamic) | Soft-deleted for **30 days**. Restoring brings back the mailbox, Planner and SharePoint content (can take up to 24 hours) |
| Cloud security group | Soft-deleted for **30 days** (preview, public clouds) |
| Role-assignable group | Soft-deleted for **30 days**; owners can restore it |
| Distribution group | Not restorable through Entra |
| Most other objects | Hard-deleted |

The 30-day period can't be changed. **Permanent deletion can't be undone, even by Microsoft support.**

**Users:**

- Deleting or restoring users needs at least **User Administrator**. Deleting a user who holds a privileged admin role needs a higher role (for example, Privileged Authentication Administrator).
- **Synced users:** delete or disable them in on-premises AD. A cloud-side delete can be undone by the next sync if the account still exists on-premises.
- **Licences on restore:** the licences the user had when deleted are **restored even if no seats are free**, which can leave you temporarily over-allocated.
- **Azure RBAC:** a deleted principal's role assignments remain, shown as **"Identity not found"**. Clean them up if the user is gone for good.

**Groups:**

- Deleting groups needs at least **Groups Administrator** (or User Administrator). Owners can restore groups they own. A User Administrator can't restore a group that holds the Global Administrator role.
- **A group with licences assigned can't be deleted until all its licences are removed.** Members keep a product only if they also hold it directly or through another group.
- A group used in Azure RBAC role assignments, app assignments or Conditional Access can be deleted, but that access stops working. Its role assignments are left orphaned.
- **Synced groups** are deleted in on-premises AD.

### Scenario check: users and groups with P1/P2 licences

| Scenario | Can you do it? | Result |
| --- | --- | --- |
| Delete User1, who has **P1 assigned directly** | Yes | Soft-deleted for 30 days. Restoring User1 restores the P1 assignment even if no seats are free |
| Delete User2, who gets **P2 from GroupA** | Yes | Soft-deleted. GroupA's assignment is unchanged |
| Remove the **inherited** P2 from User2 only, without deleting them | Not on User2's licence page | Remove User2 from GroupA, or change GroupA's licence options |
| Delete **GroupA, which has P1/P2 assigned** | **Not until the licences are removed from GroupA** | After removal, members lose the products unless they hold them directly or through another group |
| Delete GroupB (no licences), whose members have direct P1 | Yes | Members keep their direct licences |
| Delete a Microsoft 365 group | Yes | Soft-deleted; restorable for 30 days with its Exchange, Planner and SharePoint content |
| Delete a role-assignable group that holds an Entra role | Yes (Privileged Role Administrator or owner) | Soft-deleted for 30 days; members lose the role meanwhile |
| Delete a group synced from on-premises in the cloud | Not the right place | Delete it in AD; sync removes it |
| User3 is in GroupC, which is nested inside licensed GroupA | — | User3 never had the licence, because nested members aren't licensed |
| Restore a user after their licence seats were reassigned | Yes | Licences come back anyway, and the tenant can be over-allocated until fixed |

### External Users
**Documentation:**
https://learn.microsoft.com/entra/external-id/what-is-b2b

Microsoft Entra B2B collaboration lets an external partner use their own identity to access resources you share. The invited user normally appears in the tenant as a guest.

Creating or inviting a guest does not grant Azure access by itself. Assign the guest to a group, application, or Azure RBAC role as required.

Use B2B collaboration for partners who need access to workforce resources. Do not create and manage a separate local password for a partner when B2B collaboration meets the requirement.

Settings that often decide a guest question:

| Requirement | Where to configure |
| --- | --- |
| Allow invitations only to (or block) specific partner domains | **External collaboration settings → Collaboration restrictions** (allow list or deny list) |
| Control who may send invitations (admins only, members, guests too) | External collaboration settings → Guest invite settings |
| Limit what guests can see in the directory | External collaboration settings → Guest user access |
| Trust MFA or device claims from a specific partner tenant, or allow/block a tenant | **Cross-tenant access settings** (per organisation) |
| Invite many guests from a CSV | Users → **Bulk invite** (Bulk create is for member users) |

- A guest has `UserType = Guest`. You can change it to `Member` (and back) without re-inviting.
- Guests can be added to security groups and Microsoft 365 groups, and given Azure RBAC roles, like any other user.
- B2B guests are billed on **monthly active users** (with a free allowance). You don't assign a P1 licence to each guest for normal collaboration.

### Device Identity and Join Types

**Documentation:**
https://learn.microsoft.com/entra/identity/devices/overview

Microsoft Entra supports different ways of registering devices:

| Device type | Meaning |
| --- | --- |
| Microsoft Entra registered | Device has a work identity but is commonly personally owned |
| Microsoft Entra joined | Device is joined to the organisation's Entra tenant |
| Microsoft Entra hybrid joined | Device is joined to on-premises Active Directory and registered with Entra ID |

For AZ-104, focus on the identity and group concepts rather than detailed endpoint-management configuration.

### Related Entra Services

These services are useful supporting context around identity administration, but they are not individually named in the current AZ-104 skills outline. Know their purpose and the key distinction; prioritise the explicitly listed objectives first.

| Service | What it is for | Key distinction |
| --- | --- | --- |
| **Microsoft Entra Connect Sync** | Synchronises identities and selected attributes from on-premises Active Directory to Microsoft Entra ID. | Password Hash Synchronisation (PHS), Pass-through Authentication (PTA), and federation are different authentication approaches; directory synchronisation itself is not the same as authentication. |
| **Microsoft Entra Application Proxy** | Publishes supported on-premises web applications for remote access. | The on-premises connector makes outbound connections to the cloud service; it is not a site-to-site VPN and does not provide general network access. |
| **Entitlement Management** | Governs requests, approvals, assignments, and expiry for access packages. | An access package bundles resources and applies policies for who can request access and under what conditions. |
| **Administrative Units** | Delegate Microsoft Entra directory administration over a defined subset of users, groups, or devices. | They scope directory administration; they are not Azure subscription/resource-group scopes for Azure RBAC. |

### Self-Service Password Reset
**Documentation:**
https://learn.microsoft.com/entra/identity/authentication/concept-sspr-howitworks

Self-service password reset (SSPR) lets users reset or change their password without help-desk involvement. Users need to register the required authentication methods before they can use it. Licensing depends on the scenario: Microsoft 365 Business Standard supports cloud-only password reset, while hybrid password writeback requires Microsoft Entra ID P1/P2 or Microsoft 365 Business Premium. See [Microsoft's SSPR licensing matrix](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sspr-licensing).

For hybrid identities, check whether the password also needs to be written back to on-premises Active Directory. Enabling SSPR alone does not make an on-premises password change happen automatically.

**Administrator accounts use a separate, stronger SSPR policy.** The default administrator policy requires two verification methods and does not allow security questions. Do not assume that the user SSPR method configuration applies identically to administrator accounts.

**Security questions are being retired for SSPR in March 2027.** Avoid using them in new designs and plan to move users to supported authentication methods. See [Microsoft's security questions guidance](https://learn.microsoft.com/entra/identity/authentication/concept-authentication-security-questions) and [administrator SSPR policy differences](https://learn.microsoft.com/entra/identity/authentication/concept-sspr-policy#administrator-reset-policy-differences).

> **EXAM TIP**
> Password reset for cloud users → SSPR.
> Password reset must update on-premises AD too → SSPR plus a supported password writeback configuration.
> Administrator SSPR → separate two-gate policy; security questions are not permitted.

## Microsoft Entra Roles and Azure RBAC
**Documentation:**
https://learn.microsoft.com/azure/role-based-access-control/rbac-and-directory-admin-roles

These are separate role systems:

| Need to manage | Role system | Example |
| --- | --- | --- |
| Users, groups, applications, or domains in the directory | Microsoft Entra roles | User Administrator, Groups Administrator |
| Azure resources or their data | Azure RBAC | Virtual Machine Contributor, Storage Blob Data Reader |

Microsoft Entra roles manage directory resources. Azure RBAC manages Azure resources at an Azure scope. A Global Administrator is not automatically an Owner of every Azure subscription. However, a Global Administrator can explicitly [elevate access to manage subscriptions and management groups](https://learn.microsoft.com/azure/role-based-access-control/elevate-access-global-admin); this assigns User Access Administrator at root scope (`/`), allowing access management across subscriptions and management groups in the tenant. Turn elevation off when finished.

Use the least privileged Microsoft Entra role for directory administration. A User Administrator can manage users without receiving broad Azure resource permissions.

Common Microsoft Entra roles in AZ-104 questions (least privilege first):

| Requirement | Role |
| --- | --- |
| Reset passwords for non-admin users only | **Password Administrator** (Helpdesk Administrator also works, with a few extra rights) |
| Reset passwords and manage MFA for any user, including Global Administrators | Privileged Authentication Administrator |
| Create and manage users and groups, and reset passwords for non-admins | User Administrator |
| Create and manage groups and group settings only | Groups Administrator |
| Assign product licences | License Administrator (can't create users) |
| Invite guest users | Guest Inviter |
| Assign Microsoft Entra roles, and create role-assignable groups | Privileged Role Administrator |
| Define or assign custom security attributes | Attribute Definition / Attribute Assignment Administrator |
| Read everything a Global Administrator can see, without changing it | Global Reader |

A role can be scoped to an **administrative unit** (for example, the Manchester users) so that a User Administrator manages only that subset.

## Azure Role-Based Access Control
**Documentation:**
https://learn.microsoft.com/azure/role-based-access-control/overview

Azure RBAC grants a security principal a role at a scope.

```text
Security principal + role definition + scope = role assignment
```

The principal can be a user, group, service principal, or managed identity. The scope can be a management group, subscription, resource group, or individual resource.

Role assignments inherit down the resource hierarchy. A role at subscription scope applies to every resource group and resource in that subscription.

Azure RBAC is additive. A narrower assignment does not remove permissions from a broader assignment. If someone is Contributor at subscription scope, Reader on one resource group does not reduce their access there.

### Common Built-In Roles
**Documentation:**
[Azure built-in roles](https://learn.microsoft.com/azure/role-based-access-control/built-in-roles)

| Role | Can do | Cannot do |
| --- | --- | --- |
| Owner | Full access to manage resources and assign Azure RBAC roles | No data-plane access by default (no `DataActions`), but it can list storage account keys and reach the data through Shared Key |
| Contributor | Manage resources | Assign Azure RBAC roles |
| Reader | View resources and configuration | Change resources |
| User Access Administrator | Manage user access and Azure RBAC role assignments | Manage the resources themselves through that role |
| Role Based Access Control Administrator | Manage Azure RBAC role assignments | Manage the resources themselves through that role |

Prefer a service-specific built-in role when it meets the requirement. `Virtual Machine Contributor` is safer than `Contributor` when the user only needs to manage VMs. If the requirement is to create or manage Azure role assignments without managing the resources themselves, use `User Access Administrator` or `Role Based Access Control Administrator` rather than `Owner`.

Use a custom role only when built-in roles are too broad or do not provide the required combination of permissions. Custom roles add maintenance overhead, so they should not be the default answer.

### Reading a Role Definition

**Documentation:**
https://learn.microsoft.com/azure/role-based-access-control/role-definitions

Exam exhibits often show a custom role in JSON and ask what the holder can do:

```json
{
  "Name": "VM Operator",
  "Actions": [
    "Microsoft.Compute/virtualMachines/read",
    "Microsoft.Compute/virtualMachines/start/action",
    "Microsoft.Compute/virtualMachines/restart/action"
  ],
  "NotActions": [],
  "DataActions": [],
  "NotDataActions": [],
  "AssignableScopes": [ "/subscriptions/<subscription-id>" ]
}
```

| Property | Meaning |
| --- | --- |
| `Actions` | Management-plane operations allowed. `*` is a wildcard (for example, `Microsoft.Compute/*`) |
| `NotActions` | Operations **subtracted** from `Actions`. Not a deny: another role assignment can still grant them |
| `DataActions` / `NotDataActions` | The same, for data-plane operations (for example, reading blob contents) |
| `AssignableScopes` | Where the role **can be assigned** (management group, subscription or resource group). It doesn't grant anything by itself |

Read it literally. The role above can start and restart VMs but **not** deallocate them (`deallocate/action`), power them off (`powerOff/action`) or delete them. Effective access is the union of all the principal's role assignments, minus any deny assignments.

### Scope and Effective Access
**Documentation:**
https://learn.microsoft.com/azure/role-based-access-control/scope-overview

Use the smallest scope that meets the requirement. A managed identity that needs to read one storage account should receive its role at that storage account, not at the subscription.

When access does not behave as expected, check:

1. Direct role assignments.
2. Role assignments inherited from resource group, subscription, and management group scopes.
3. Group membership, including nested groups.
4. Whether the required action is management plane or data plane.
5. Any applicable deny assignment or role-assignment condition.

Deny assignments are created and managed by Azure, not directly by users. They can block actions even when an RBAC role grants those actions. By default, they apply to child scopes, but they can exclude specific principals or be configured not to apply to child scopes. Deployment stacks are one example of a feature that creates deny assignments.

For the control-plane and data-plane distinction, see [Management Plane and Data Plane](01-azure-foundations-and-resource-management.md#management-plane-and-data-plane).

### Resource Management and Data Access
Azure RBAC role definitions can contain management actions and data actions. This distinction matters for services that support Azure RBAC for their data plane.

`Reader` on a storage account lets a user view the storage account resource. It does not let them read blob contents. A data role such as `Storage Blob Data Reader` is required for that.

This is separate from using a service-specific access method such as a SAS token or storage account key. Match the access method to the requirement and avoid handing out account keys where identity-based access is suitable.

> **EXAM TIP**
> View a storage account's configuration → Reader.
> Read blobs using Microsoft Entra credentials → Reader (or another management-plane role) **plus** Storage Blob Data Reader.
> The portal needs the management-plane role to navigate to the account and a data role to read blob contents. If using account keys instead, the principal needs `Microsoft.Storage/storageAccounts/listkeys/action`.

### Managed Identities
**Documentation:**
https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/overview

A managed identity is a Microsoft Entra identity managed by Azure for an Azure resource. Assign it an Azure RBAC role when the workload needs to access another Azure resource.

Use a managed identity rather than storing a client secret in code or configuration where the workload runs on Azure and the target supports Microsoft Entra authentication.

- System-assigned identity: tied to one Azure resource and deleted with it.
- User-assigned identity: independent resource that can be attached to multiple supported Azure resources.

## Common Pitfalls
- Trying to nest a Microsoft 365 group (or nest anything into a Microsoft 365 group). Only security groups nest.
- Expecting nested members to receive group-based licences or enterprise app access; only direct members do.
- Trying to make an existing group role-assignable, or to give a role-assignable group dynamic membership.
- Trying to add a device to a Microsoft 365 group, or to put a custom security attribute on a group.
- Deleting a licensed group without first removing its licences.
- Assuming Global Administrator can see custom security attributes by default.
- Deleting a synced user or group in the cloud instead of in on-premises AD.
- Confusing Microsoft Entra roles with Azure RBAC roles. Managing users is not the same as managing Azure resources.
- Assuming a Global Administrator automatically has Owner access to Azure subscriptions. A Global Administrator must explicitly elevate access; the resulting root-scope role is User Access Administrator, not Owner.
- Assigning Contributor when the requirement includes assigning Azure roles. Contributor cannot create role assignments.
- Expecting a narrower role assignment to reduce permissions granted at a higher scope.
- Inviting a B2B guest but forgetting to grant the guest access to the required resource, group, or application.
- Treating a Microsoft 365 licence as an Azure resource permission.
- Assuming dynamic group membership is available with the free Entra tier; user-based dynamic groups require Entra ID P1 licensing for the unique users covered.
- Using `Reader` when the requirement is to read data inside a resource, such as blobs.
- Using a user account or client secret for an Azure workload when a managed identity is appropriate.

## Numbers Worth Knowing

| Item | Value |
| --- | --- |
| Soft-delete period for users, Microsoft 365 groups and cloud security groups | 30 days (fixed) |
| Role-assignable groups per tenant | 500 |
| Owners per group | 100 (a group can't be an owner) |
| Groups a non-admin user can create | 250 |
| Dynamic groups and dynamic administrative units per tenant | 15,000 |
| Dynamic rule length | 3,072 characters |
| Custom security attribute definitions / attribute sets per tenant | 500 / 500 |
| Custom security attribute values per object | 50 |
| Group memberships before access can be blocked (direct + nested) | 2,048 |
| Group expiration policy for a selected list of groups | Up to 500 Microsoft 365 groups |

## Design Considerations
- Directory administration → Microsoft Entra role.
- Resource administration → Azure RBAC role.
- Repeated access for people in the same job function → group-based role assignment.
- Access to one resource only → assign at resource scope.
- Application or Azure-hosted workload access → service principal or managed identity, then Azure RBAC at the required scope.
- External partner access → B2B guest plus explicit application, group, or Azure RBAC access.

Start with the principal, then choose the role, then choose the scope. This prevents the common mistake of selecting a broad role first and trying to compensate for it later.
