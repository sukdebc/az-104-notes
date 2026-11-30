# Blob Storage and Azure Files

Blob Storage • Access Tiers • Lifecycle Management • Versioning • Soft Delete • Point-in-Time Restore • Azure Files • Snapshots • Blob vs Files



---

## Blob Storage
**Documentation:**
https://learn.microsoft.com/azure/storage/blobs/storage-blobs-overview

Blob Storage is Azure's object storage service, commonly used for large amounts of unstructured data such as documents, images, backups and application content.

The hierarchy is:

```text
Storage account
└── Container
    └── Blob
```

Use containers to organise blobs and apply access settings.

### Anonymous Access
**Documentation:**
https://learn.microsoft.com/azure/storage/blobs/anonymous-read-access-configure

Anonymous read access is controlled at two levels:

- **Storage account** → `AllowBlobPublicAccess` must be enabled. It is disabled by default, and when disabled it overrides every container setting.
- **Container** → **Private** (no anonymous access), **Blob** (anonymous read of blobs, no listing), or **Container** (anonymous read and listing).

Setting a container to Blob or Container does nothing while the account setting is disabled. If some data must be public, keep it in a separate storage account rather than enabling anonymous access on an account that holds private data.

Blob types:

- **Block blobs** → general-purpose object data
- **Append blobs** → append-oriented workloads such as logs
- **Page blobs** → random-access data, such as VHDs

### Access Tiers
**Documentation:**
https://learn.microsoft.com/azure/storage/blobs/access-tiers-overview

| Tier | Typical use |
| --- | --- |
| Hot | Frequently accessed data |
| Cool | Infrequently accessed data |
| Cold | Rarely accessed data that still needs online access |
| Archive | Very rarely accessed data with longer retrieval requirements |

The tier is a cost/performance decision. Lower storage cost can come with higher access or retrieval costs.

Archive blobs are offline and must be rehydrated before normal access.


**Archive tier constraints:**
- Archive is supported only with **LRS, GRS and RA-GRS**. It isn't supported with ZRS, GZRS or RA-GZRS.
- Archive data is offline. Rehydrate it to an online tier before normal reads; rehydration can take up to **15 hours**, depending on priority.
- For general-purpose v2 accounts, minimum retention durations are **30 days (cool), 90 days (cold) and 180 days (archive)**. Early deletion charges can apply. Blob Storage accounts have different cool/cold minimum-retention behaviour, so don't apply the GPv2 rule indiscriminately.
- Archive isn't an account-level default access tier; it is set on individual blobs.

A lifecycle rule that moves blobs to Archive must therefore be checked against the account redundancy setting.

**Rehydrating from Archive:**

| Method | Result |
| --- | --- |
| **Set Blob Tier** to Hot, Cool or Cold | Rehydrates the same blob in place |
| **Copy Blob** to an online tier | Creates a new online copy; the original stays in Archive |
| Priority **Standard** | Up to 15 hours |
| Priority **High** | May finish **in under one hour for blobs smaller than 10 GB** (costs more; demand can affect the time) |

While rehydrating, the blob shows a pending status and can't be read. High priority is not a guarantee: Azure can take longer during busy periods. Priority retrieval is also limited to 10 GiB per storage account per hour. Event Grid can notify you when rehydration finishes.

**Default account tier** is Hot or Cool (and Cold in supported cases). Blobs without an explicit tier inherit it. Changing the account default changes the tier for all blobs that **inherit** it, which can trigger charges.

### Blob Lifecycle Management
**Documentation:**
https://learn.microsoft.com/azure/storage/blobs/lifecycle-management-overview

Lifecycle management automatically moves or deletes blobs based on conditions such as age, last modification, or access time where supported.

A common pattern is:

```text
Hot → Cool → Cold → Archive → Delete
```

Reading a lifecycle policy:

```json
{ "rules": [ {
  "name": "logs-rule", "enabled": true, "type": "Lifecycle",
  "definition": {
    "filters": { "blobTypes": [ "blockBlob" ], "prefixMatch": [ "mycontainer/logs/" ] },
    "actions": {
      "baseBlob": {
        "tierToCool":    { "daysAfterModificationGreaterThan": 30 },
        "tierToArchive": { "daysAfterModificationGreaterThan": 90 },
        "delete":        { "daysAfterModificationGreaterThan": 365 } },
      "snapshot": { "delete": { "daysAfterCreationGreaterThan": 90 } },
      "version":  { "delete": { "daysAfterCreationGreaterThan": 90 } } } } } ] }
```

| Point | Detail |
| --- | --- |
| `prefixMatch` | **Starts with the container name.** `mycontainer/` matches every blob in that container; `mycontainer/logs/` matches blobs under its `logs/` virtual folder |
| Filters | `blobTypes` (blockBlob, appendBlob, with limited actions), `prefixMatch`, `blobIndexMatch` (blob index tags) |
| Conditions | `daysAfterModificationGreaterThan`, `daysAfterCreationGreaterThan`, `daysAfterLastAccessTimeGreaterThan` (needs **last access time tracking** enabled), `daysAfterLastTierChangeGreaterThan` |
| Targets | `baseBlob` (current version), `snapshot`, `version` |
| Several rules match | If a blob qualifies for more than one action, **delete wins**, then the cheapest tier |
| Timing | The policy runs **about once a day**. A new or changed policy can take **up to 24 hours** to start, and the first run on a big account can take longer |
| Append blobs | Support delete only, not tiering |

Do not assume lifecycle rules always reduce total cost. Include transaction, retrieval, early deletion, and rehydration costs in the decision.

> **EXAM TIP**
> Automatically move old blobs to a cheaper tier or delete them after a defined period → Blob lifecycle management.

## Blob Versioning, Soft Delete and Point-in-Time Restore
**Documentation:**
https://learn.microsoft.com/azure/storage/blobs/soft-delete-vs-versioning-options

These features protect against accidental changes, but they solve different problems.

| Feature | Main protection |
| --- | --- |
| Blob soft delete | Recover deleted blobs during retention |
| Container soft delete | Recover a deleted container and its contents during retention |
| Blob versioning | Keep previous blob versions after writes and deletes |
| Point-in-time restore | Restore block blob data to an earlier point in time |
| Both soft delete + versioning | Layered protection against accidental deletion and overwrites |

## Immutable Blob Storage
**Documentation:**
https://learn.microsoft.com/azure/storage/blobs/immutable-storage-overview

Immutable storage keeps blobs in a **WORM** state (write once, read many): nobody can change or delete them, **not even an account Owner**. It's the answer when a question says data "must not be modified or deleted by anyone for N days", for compliance such as SEC 17a-4(f).

| Policy | How it works | Can it be shortened or removed? |
| --- | --- | --- |
| **Time-based retention**, unlocked | Blobs are protected for N days after they're created. Use it for testing | Yes. You can change or delete the policy |
| **Time-based retention**, **locked** | Same protection, but the policy is now locked | **No.** It can only be **extended** (up to 5 times), never shortened or deleted |
| **Legal hold** | A tag-based hold with **no expiry**. Blobs are protected until every hold tag is cleared | Yes, by clearing the tags |

- Policies can be set at **container level**, or at **version level** (per blob version, which needs blob versioning).
- Retention can be 1 to 146,000 days.
- `allowProtectedAppendWrites` lets new data be appended to append blobs (for example, logs) while existing data stays protected.
- A container or storage account with protected blobs **can't be deleted** until the protection ends.
- Immutability protects the data. A **resource lock** protects only the storage account resource (management plane), and soft delete still allows deletion. Neither replaces immutability.

> **EXAM TIP**
> "No one, including administrators, may modify or delete audit files for one year" → time-based retention policy of 365 days, **locked**.
> "Keep these files until the court case ends" (no known date) → legal hold.

A **flat namespace** treats blob names as a flat object hierarchy. A **hierarchical namespace (HNS)** adds a directory structure and is used by Azure Data Lake Storage Gen2.

Blob versioning is not supported for accounts with HNS enabled.

### Blob Soft Delete
**Documentation:**
https://learn.microsoft.com/azure/storage/blobs/soft-delete-blob-overview

Blob soft delete protects deleted blobs for a configured retention period.

Use it when the requirement is recovery from accidental blob deletion.

For critical blob data, use blob soft delete together with versioning where supported.

### Container Soft Delete
**Documentation:**
https://learn.microsoft.com/azure/storage/blobs/soft-delete-container-overview

Container soft delete protects an entire container and its contents after accidental deletion.

During the retention period, the deleted container can be restored to its previous state. Container soft delete does not protect against deletion of the storage account.

### Point-in-Time Restore
**Documentation:**
https://learn.microsoft.com/azure/storage/blobs/point-in-time-restore-overview

Point-in-time restore can restore **block blobs** to an earlier point in time.

It is supported for **standard general-purpose v2 accounts** and only restores blobs in the hot and cool tiers. **Blob soft delete**, **change feed**, and **blob versioning** must all be enabled first. The restore retention period must be shorter than the soft delete retention period.

Point-in-time restore does not restore container-level operations such as deleting a container. It is also not supported for accounts with hierarchical namespace enabled.

> **EXAM TIP**
> Deleted blob → blob soft delete.
> Deleted container → container soft delete.
> Overwritten blob → versioning.
> Restore block blobs to an earlier timestamp → point-in-time restore.

## Azure Files
**Documentation:**
https://learn.microsoft.com/azure/storage/files/storage-files-introduction

Azure Files provides managed file shares accessible using SMB and, for supported configurations, NFS.

Use Azure Files when applications need a shared file system rather than object storage.

Typical scenarios include:

- Shared application configuration
- File shares used by multiple VMs
- Lift-and-shift applications that expect a file system
- User or departmental file shares

### Azure Files Performance
Choose the file share type and performance based on workload requirements.

- Standard file shares → general-purpose workloads
- Premium file shares → workloads with demanding IOPS and latency requirements

Do not choose premium simply because the workload is important. Check the actual performance requirement and cost.

### Azure Files Snapshots
**Documentation:**
https://learn.microsoft.com/azure/storage/files/storage-snapshots-files

Azure Files snapshots are read-only, point-in-time copies of a file share.

Use snapshots for recovery from accidental changes or deletion.

- Up to **200 snapshots per share**. They're incremental, so you pay only for changed data.
- Snapshots are taken at the **share** level. You can restore single files or the whole share.
- Windows clients see them as **Previous Versions**.
- **You can't delete a share that has snapshots** unless you delete the snapshots too. Azure Backup's share snapshots also count toward the 200.

Snapshots are not a complete backup strategy. Consider Azure Backup when the requirement is managed backup and longer-term recovery.

### Azure Files Soft Delete
**Documentation:**
https://learn.microsoft.com/azure/storage/files/storage-files-prevent-file-share-deletion

Soft delete protects an accidentally deleted file share for a configured retention period.

- **Soft delete** → recover a deleted file share
- **Snapshot** → recover files from a point-in-time copy of the share

Share soft delete is configured on the **storage account**. Retention is **1–365 days** (default 7), and it's enabled by default on new accounts. A soft-deleted share keeps its snapshots and can be undeleted within the retention period. Share soft delete doesn't protect individual files deleted inside a share that still exists. Use snapshots or Azure Backup for those.

### Azure Files Access and Tiers

| Point | Detail |
| --- | --- |
| SMB port | **TCP 445 outbound** must be open. Many ISPs and home networks block it, so use a P2S/S2S VPN, ExpressRoute, or Azure File Sync on a local server |
| Standard share tiers | **Transaction optimised**, **Hot**, **Cool** (on HDD). Change the tier on the share as access patterns change |
| Premium shares | SSD, in a **FileStorage** account, provisioned capacity/IOPS; SMB and NFS |
| NFS shares | Premium (FileStorage) only; Linux clients; **no identity-based authentication**, so access is controlled at the network level (private endpoint or service endpoint) |
| Large shares | Up to 100 TiB per share (large file shares enabled on standard accounts) |
| Mounting | `net use` / mapped drive on Windows using a script from the portal; `mount -t cifs` on Linux |

## Blob Storage vs Azure Files
| Requirement | Blob Storage | Azure Files |
| --- | --- | --- |
| Object storage | Yes | No |
| Shared file system | No | Yes |
| HTTP/HTTPS object access | Yes | Not the primary model |
| SMB file share | No | Yes |
| NFS | NFS 3.0 on eligible hierarchical-namespace accounts | Supported for eligible configurations |
| Large unstructured object data | Strong fit | Usually not the first choice |
| Existing application expects a file share | Poor fit | Strong fit |

The key distinction is **object access vs file-system access**.

If the application expects a shared file system, Azure Files is normally the better fit. If it stores objects such as images, documents, backups, or logs, Blob Storage is normally the better fit.

## Numbers Worth Knowing

| Item | Value |
| --- | --- |
| Minimum retention before early-deletion charge (GPv2) | Cool 30 days, Cold 90 days, Archive 180 days |
| Archive rehydration | Standard up to 15 hours; High under 1 hour for blobs < 10 GB |
| Lifecycle policy run | About once a day; new policy can take up to 24 hours |
| Blob soft delete / container soft delete retention | 1–365 days |
| Azure Files share soft delete retention | 1–365 days (default 7) |
| Snapshots per file share | 200 |
| Immutability retention | 1–146,000 days; a locked policy can be extended up to 5 times |
| Max standard file share size | 100 TiB |

## Common Pitfalls
- Choosing Azure Files simply because the data consists of files. The access pattern matters.
- Choosing Blob Storage when the application requires a shared SMB/NFS file system.
- Assuming archive tier provides immediate access.
- Assuming cool, cold, or archive automatically means lower total cost.
- Assuming blob versioning and soft delete provide exactly the same protection.
- Forgetting that blob versioning is not available for hierarchical namespace-enabled accounts.
- Assuming point-in-time restore can recover a deleted container.
- Setting a container's access level to Blob or Container and expecting anonymous access while `AllowBlobPublicAccess` is disabled on the account.
- Confusing blob soft delete with container soft delete.
- Assuming lifecycle management only applies to current blobs. It can also manage previous versions and snapshots where supported.
- Assuming an Azure Files snapshot is the same as a full backup.
- Confusing Azure Files soft delete with snapshots.
- Using a resource lock or soft delete when the requirement is that **no one** can change or delete data; use a locked immutability policy.
- Writing `prefixMatch` without the container name.
- Trying to mount an SMB share over the internet when outbound TCP 445 is blocked.
- Choosing premium Azure Files without a real performance requirement.

## Design Considerations
Start with the access model:

- Object storage → Blob Storage
- Shared file-system access → Azure Files

The main choice is whether the application needs **object access or file-system access**.
