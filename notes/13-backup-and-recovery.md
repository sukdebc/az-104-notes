# Backup and Recovery

---

Azure Backup • Recovery Services Vault • Backup Vault • VM Backup • Restore • Soft Delete • Azure Site Recovery • RTO • RPO

Backup and disaster recovery are related, but they are not interchangeable. **Backup gives you recovery points for data or workloads; disaster recovery gets the service running again after a major failure.** Start with the recovery requirement before choosing the service.

## Azure Backup
**Documentation:**

https://learn.microsoft.com/azure/backup/backup-overview

Azure Backup provides managed backup and recovery for supported Azure and on-premises workloads.

For AZ-104, common scenarios include:

- Azure VMs
- Azure Files
- SQL Server
- Supported on-premises workloads

A typical backup flow looks like this:

```text
Workload
   ↓
Backup configuration
   ↓
Vault
   ↓
Recovery point
   ↓
Restore
```

Backup creates recovery points that can be used to restore data or workloads after accidental deletion, corruption, or other failures.

Backup is not replication. Backup gives you recovery points; replication keeps a copy of the workload at another location so it can be failed over.

## Recovery Services Vault
**Documentation:**

https://learn.microsoft.com/azure/backup/backup-azure-recovery-services-vault-overview

A **Recovery Services vault** stores recovery points for supported workloads such as Azure VMs.

It is also used for Azure Site Recovery replicated workloads.

Typical VM backup flow:

```text
Azure VM
   ↓
Recovery Services vault
   ↓
Recovery point
   ↓
Restore
```

A vault is an Azure resource and therefore has its own region, access control, and configuration.

For **Azure VM Backup**, the Recovery Services vault must be in the **same Azure region** as the protected VM. The VM and vault can be in different subscriptions in supported scenarios. Create a vault in each region where you need to back up VMs; backup data cannot be sent to a vault in another region.

For **Azure-to-Azure Site Recovery**, create the Recovery Services vault in a region **other than the source VM region** (normally the target/recovery region). The cache storage account is in the source region. Do not mix up the opposite region rules for Backup and Site Recovery.

## Backup Vault
**Documentation:**

https://learn.microsoft.com/azure/backup/backup-vault-overview

A **Backup vault** is another Azure vault type used by newer Azure Backup workloads.

Do not treat Recovery Services vault and Backup vault as interchangeable.

The vault type depends on the workload and Azure Backup capability being used.

For an exam scenario, first identify **what is being protected**, then determine which vault and backup solution supports it.


**Vault storage redundancy is a creation-time decision:** for a Recovery Services vault, choose LRS or GRS before storing the first backup. After backup data exists, the replication setting can't be changed. If Cross Region Restore is required for Azure VM backups, use GRS and enable Cross Region Restore on the vault (where supported).


### Which vault for which workload?

| Workload | Vault |
| --- | --- |
| Azure Virtual Machines | Recovery Services vault |
| SQL Server / SAP HANA in Azure VMs | Recovery Services vault |
| Azure Files shares | Recovery Services vault |
| On-premises workloads using MARS, MABS or DPM | Recovery Services vault |
| Azure Blobs | Backup vault |
| Azure Managed Disks | Backup vault |
| Azure Database for PostgreSQL (supported configurations) | Backup vault |
| AKS (supported backup scenarios) | Backup vault |

**Documentation:**

https://learn.microsoft.com/azure/backup/backup-support-matrix

Always check the current workload support matrix because support varies by region, workload configuration and feature.

## Azure VM Backup
**Documentation:**

https://learn.microsoft.com/azure/backup/backup-azure-vms-introduction

Azure Backup can protect Azure VMs without requiring you to build and manage a separate backup infrastructure.

A VM backup policy defines settings such as:

- Backup schedule
- Retention
- Instant restore-related settings where supported

The backup process creates recovery points that can later be used to restore the VM or its data.

Backup is incremental after the initial backup in supported scenarios, which reduces the amount of data that needs to be transferred for subsequent backups.

## Backup Policy and Retention
**Documentation:**

https://learn.microsoft.com/azure/backup/backup-azure-vms-enhanced-policy

A backup policy determines **when backups occur and how long recovery points are retained**.

Think about the requirement:

```text
Daily backup
     ↓
Keep daily recovery points

Monthly compliance copy
     ↓
Longer retention
```

Do not confuse:

- **Backup frequency** → how often recovery points are created
- **Retention** → how long recovery points are kept

A policy should reflect the business recovery requirement rather than simply using the default settings.

### Standard vs Enhanced Azure VM Backup Policy

**Documentation:**

https://learn.microsoft.com/azure/backup/backup-azure-vms-enhanced-policy

Azure Backup supports Standard and Enhanced policies for Azure VM backups.

| Capability | Standard policy | Enhanced policy |
| --- | --- | --- |
| Backup frequency | Once daily | Multiple backups per day |
| Minimum backup interval | Daily | Can be as frequent as every 4 hours |
| Snapshot retention | Shorter operational snapshot retention | Longer snapshot retention, up to 30 days |
| Zone-resilient instant recovery snapshots | No | Supported |
| Premium SSD v2 and Ultra Disk support | Not supported | Supported |

Enhanced policy increases snapshot costs, and a VM on Enhanced cannot be changed back to Standard.

> **EXAM TIP**
> Daily backup is sufficient → Standard.
> Several backups a day or a shorter RPO → Enhanced.
> Premium SSD v2 or Ultra Disk → Enhanced.

### Azure Backup Configuration Workflow

A typical Azure VM backup configuration follows this sequence:

```text
Create or select Recovery Services vault
                 ↓
Configure vault settings
                 ↓
Create or select backup policy
                 ↓
Select Azure VM
                 ↓
Enable backup
                 ↓
Verify initial backup job
                 ↓
Monitor backup status
                 ↓
Restore when required
```

After enabling backup, verify that the initial backup job completes successfully. Assigning a policy alone does not prove that a usable recovery point has been created.

### Azure Files and Blob Backup

Choose the vault by workload using the [Which vault for which workload?](#which-vault-for-which-workload) table above. Do not assume that enabling storage redundancy or soft delete is equivalent to configuring Azure Backup.

## Restore Options
**Documentation:**

https://learn.microsoft.com/azure/backup/backup-azure-arm-restore-vms

Azure VM backup supports different restore scenarios depending on the requirement.

For example, you may restore:

- A VM
- Disks
- Files from a recovery point

The important decision is whether the requirement is to recover the **whole VM**, recover **disk data**, or retrieve **specific files**.

Restoring to a new VM can be useful when the original VM must remain untouched or when the original VM is unavailable.

| Restore option | What it does | Use when |
| --- | --- | --- |
| **Create new VM** | Builds a new VM from the recovery point (quick, basic settings) | The original is gone or must stay untouched |
| **Restore disks** | Restores managed disks to a resource group, plus a template to build a VM yourself | You need custom settings (size, availability set, network), or want to attach the disks elsewhere |
| **Replace existing** | Swaps the disks of the existing VM with the restored ones. The current disks are kept as a snapshot first | The VM still exists and you want it back as it was |
| **File Recovery** (item-level restore) | Downloads a script that **mounts the recovery point as drives** on a machine, so you copy only the files you need | One folder or file was deleted or corrupted |
| **Cross Region Restore** | Restores in the paired secondary region (GRS vault with CRR enabled) | The primary region is unavailable |

Restore points come from two tiers: **snapshot** (instant restore, fast, kept 1–5 days on Standard policy and up to 30 days on Enhanced) and **vault** (kept as long as the policy says). Restoring from a snapshot is much faster.


**Cross Region Restore (CRR):** for supported Azure VM backup scenarios using managed disks, CRR lets you restore VM backup data in the secondary region. It requires GRS and must be enabled on the Recovery Services vault. Check the current support matrix and regional availability before relying on it.

## Backup Security and Soft Delete
**Documentation:**

https://learn.microsoft.com/azure/backup/backup-azure-security-feature-cloud

Soft delete keeps backup data recoverable for a defined period after deletion, helping protect against accidents or compromised credentials. Combine it, where supported, with immutability, multi-user authorisation, appropriate RBAC, and vault security settings.

The person or process that can destroy production data should not automatically have unrestricted ability to destroy its backups.

| Feature | Detail |
| --- | --- |
| **Soft delete** | Deleted backup data is kept for **14 days** by default at no extra cost and can be undeleted. **Enhanced soft delete** allows 14–180 days and can be made **always-on** (it can't then be turned off) |
| **Immutable vault** | Stops recovery points being deleted or retention reduced before they expire. Can be **locked**, after which it's irreversible |
| **Multi-user authorisation (MUA)** | Critical operations (for example, turning off soft delete, reducing retention) need permission on a separate **Resource Guard**, owned by another team or tenant |
| Stopping protection | **Stop and retain data**: recovery points are kept, and you keep paying for storage. **Stop and delete data**: they go to soft delete |
| Roles | **Backup Operator** (back up and restore, can't change policies or delete), **Backup Contributor** (manage, can't delete the vault or grant access), **Backup Reader** |

## Azure Site Recovery
**Documentation:**

https://learn.microsoft.com/azure/site-recovery/site-recovery-overview

Azure Site Recovery (ASR) provides disaster recovery through replication and orchestration.

For Azure VMs, Site Recovery can replicate workloads to another Azure region.

```text
Primary region
     ↓
   Replication
     ↓
Recovery region
     ↓
   Failover
```

Use Site Recovery when the requirement is to recover the **service/workload in another location** after a major outage.

Azure-to-Azure Site Recovery components:

| Component | Role |
| --- | --- |
| Recovery Services vault | In the **target** (or any non-source) region. Holds the replication configuration |
| **Mobility service** extension | Installed automatically on each replicated VM. It captures disk writes |
| **Cache storage account** | In the **source** region. Changes are staged here before going to the target |
| Replica managed disks | In the target region, kept up to date |
| **Replication policy** | Recovery point retention (up to 15 days) and app-consistent snapshot frequency (for example, every 4 hours) |
| **Network mapping** | Maps source VNets to target VNets, so failed-over VMs land in the right network. Test failover should use a **separate, isolated** VNet |
| **Recovery plan** | Groups VMs to fail over together **in order**, with manual steps or Automation scripts between groups (for example, database tier before web tier) |
| Target settings | Target resource group, VNet, availability set or zone, and VM size can be customised before failover |

Crash-consistent recovery points are created about every 5 minutes. App-consistent points follow the policy frequency.

It is not primarily a long-term backup service.

## Backup vs Site Recovery
| Requirement | Azure Backup | Azure Site Recovery |
| --- | --- | --- |
| Recover deleted/corrupted data | Strong fit | No |
| Point-in-time recovery | Yes | Not the primary purpose |
| Long-term retention | Yes | No |
| Protect against regional outage | Can support data recovery | Strong fit |
| Replicate workloads | No | Yes |
| Planned/unplanned failover | No | Yes |
| Disaster recovery orchestration | No | Yes |

The simplest distinction is:

**Backup → recover data**

**Site Recovery → recover service**

They can be used together.

For example:

```text
Azure VM
 ├── Azure Backup → recover data
 └── Site Recovery → recover service in another region
```

## RTO and RPO
**Documentation:**

https://learn.microsoft.com/azure/site-recovery/site-recovery-overview

Two requirements drive most recovery decisions:

- **RPO (Recovery Point Objective)** → how much data loss is acceptable
- **RTO (Recovery Time Objective)** → how long the service can be unavailable

Example:

```text
RPO = 15 minutes
→ Losing up to 15 minutes of data is acceptable

RTO = 1 hour
→ Service should be restored within 1 hour
```

A low RPO generally requires more frequent replication or backup.

A low RTO usually requires a recovery environment and a well-tested failover process rather than waiting to rebuild everything manually.

Do not confuse RTO with RPO:

> RTO = time to recover
> RPO = amount of data you can afford to lose

## Site Recovery Failover
**Documentation:**

https://learn.microsoft.com/azure/site-recovery/azure-to-azure-tutorial-failover-failback

For Azure-to-Azure VM replication, choose the recovery point based on the RPO/RTO requirement:

| Recovery point | Meaning |
| --- | --- |
| Latest | Processes all replicated data before failover; lowest RPO, but can take longer. |
| Latest processed | Uses the latest recovery point already processed; lower RTO because no extra processing is needed. |
| Latest app-consistent | Uses the latest application-consistent recovery point. |
| Custom | Select a specific recovery point; available for a single VM in the supported scenario. |

If the source region is unavailable, use the latest processed recovery point. After failover, **Commit** finalises the failover and removes the available recovery points for that replicated item. Then **Re-protect** to reverse replication from the new active region. Re-protect is required before planned failback to the original region.

A planned failover is used when the source is available and can be synchronised; an unplanned failover is used when it is not.

## Recovery Testing
**Documentation:**

https://learn.microsoft.com/azure/site-recovery/site-recovery-test-failover-to-azure

A disaster recovery plan is not complete simply because replication is configured.

Site Recovery supports **test failover**, allowing the recovery process to be tested without disrupting production.

A useful recovery cycle is:

```text
Design
  ↓
Replicate
  ↓
Test failover
  ↓
Identify problems
  ↓
Improve
  ↓
Fail over when required
```

Test recovery procedures regularly. A recovery plan that has never been tested should not be assumed to meet the stated RTO/RPO.

## Backup Reports and Alerts
**Documentation:**
[Microsoft Learn — Monitoring and reporting for Azure Backup](https://learn.microsoft.com/azure/backup/monitoring-and-alerts-overview)
[Microsoft Learn — Configure Azure Backup reports](https://learn.microsoft.com/azure/backup/configure-reports)

- **Reports** show backup jobs, protected instances, usage, policy adherence, and optimisation opportunities. They use Azure Monitor Logs and workbooks; configure vault diagnostic settings to send the required data to Log Analytics.
- **Alerts** identify issues such as backup or restore failures and security events involving backup data. Use Azure Monitor alerts and action groups/alert processing rules to route notifications.

Use reports to assess backup coverage and trends; use alerts to trigger action when a failure or security event occurs.

## Storage-Native Protection
For blob and container soft delete, versioning, point-in-time restore, and Azure Files snapshots, see [Blob Storage and Azure Files](05-blob-storage-and-azure-files.md#blob-versioning-soft-delete-and-point-in-time-restore). For deleted storage accounts, see [Storage Account Recovery](06-azure-file-sync-and-storage-recovery.md#storage-account-recovery).

## Numbers Worth Knowing

| Item | Value |
| --- | --- |
| Backup soft delete (default) | 14 days (enhanced: 14–180 days) |
| Instant restore snapshot retention | Standard policy 1–5 days; Enhanced up to 30 days |
| Enhanced policy minimum frequency | Every 4 hours |
| Site Recovery recovery point retention | Up to 15 days |
| Vault region for VM backup | Same region as the VM |
| Vault region for Site Recovery | Not the source region (normally the target) |

## Common Pitfalls
- Using "Restore disks" or a full VM restore when only a few files are needed; use File Recovery.
- Choosing "Stop and delete data" when the requirement is to keep existing recovery points.
- Confusing backup recovery points with Site Recovery replication and failover.
- Mixing up RPO (acceptable data loss) and RTO (acceptable recovery time).
- Assuming a VM is protected without enabling Azure Backup and assigning a policy.
- Confusing backup frequency with retention duration.
- Assuming deleted workloads or backup data are always recoverable without checking soft-delete and retention settings.
- Treating Site Recovery as a substitute for long-term backup.
- Choosing a vault without checking whether it supports the workload and required capabilities.
- Assuming storage-native protections replace workload-level backup in every scenario.

## Quick Selection
- Deleted or corrupted data → Azure Backup or the workload's native recovery capability.
- Point-in-time data recovery → choose a suitable recovery point or native restore feature.
- Long-term recovery copies → Azure Backup with an appropriate retention policy.
- Regional workload outage → Azure Site Recovery.
- Acceptable data loss → define the RPO.
- Maximum service interruption → define the RTO.

Set backup frequency and retention to match the business requirements. A lower disaster-recovery RTO usually means keeping more infrastructure ready in advance, which adds cost and operational complexity.

Use Azure Backup and Site Recovery together when both recoverable data and regional workload failover are required.
