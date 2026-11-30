# Azure File Sync and Storage Recovery

Azure File Sync • Cloud Tiering • Storage Account Recovery • File Server Migration

Azure File Sync connects Windows file servers to an Azure file share. Storage account recovery is a separate task. First identify whether the scenario is about keeping files in sync, reducing local storage, moving a file server, or recovering a deleted storage account.


> **AZ-104 scope note:** Azure File Sync and cloud tiering are useful storage context, but they are not explicit AZ-104 skills-measured objectives. Prioritise the in-scope Azure Files shares, snapshots, soft delete and storage recovery topics elsewhere in this repository.

---

## Azure File Sync

**Documentation:**

https://learn.microsoft.com/azure/storage/file-sync/file-sync-introduction

Azure File Sync centralises file shares in Azure Files while keeping a local Windows Server cache.

Use it when users or applications still need a Windows file server, but the organisation wants Azure Files as the central storage layer.

```text
Windows Server
    ↕
Azure File Sync
    ↕
Azure Files share
```

A **Storage Sync Service** manages the sync relationship. A **sync group** connects an Azure file share to one or more server endpoints.

- **Cloud endpoint** → Azure file share
- **Server endpoint** → folder on a registered Windows Server

Changes made at one server can sync through Azure Files to the other registered servers.

### When to Use Azure File Sync

Use Azure File Sync when:

- Existing applications still require a Windows file server.
- Users need local file-server access.
- Multiple sites need access to a common file set.
- Local storage needs to be reduced.
- File-server migration to Azure needs to happen gradually.

Azure File Sync is not a replacement for Azure Files. It is the synchronisation and caching layer between Windows Server and an Azure file share.

### Cloud Tiering

**Documentation:**

https://learn.microsoft.com/azure/storage/file-sync/file-sync-cloud-tiering-overview

Cloud tiering keeps frequently accessed files locally and tiers less frequently accessed file content to the Azure file share.

The local server keeps the namespace visible, while file content can be recalled from Azure when required.

```text
Local server
├── Frequently accessed files → content cached locally
└── Less frequently accessed files → namespace locally + content in Azure
```

Cloud tiering helps when the local server has limited disk capacity but users still need the full file namespace.

Two policies determine when files are tiered:

- **Volume free space policy** → maintains a target amount of free space on the local volume.
- **Date policy** → tiers files that have not been accessed for a configured number of days.

The volume free space policy takes precedence when the two policies conflict.

#### Cloud Tiering Trade-off

Cloud tiering reduces local storage requirements but can introduce recall activity when users access files that are no longer fully cached locally.

Use it when local capacity is the constraint and occasional file recall is acceptable. A workload that frequently recalls tiered files may experience additional latency.

Do not treat tiered files as permanently offline. The namespace remains available and the file content can be recalled from Azure when accessed.

## File Server Migration

**Documentation:**

https://learn.microsoft.com/azure/storage/file-sync/file-sync-deployment-guide

Azure File Sync can support a gradual migration from an existing Windows file server to Azure Files.

A typical pattern is:

```text
Existing Windows file server
          ↓
      Azure File Sync
          ↓
      Azure Files
```

The existing server can continue serving users while data is synchronised to Azure. This avoids a disruptive move where everything must be transferred at once.

For multiple offices, additional Windows servers can use the same Azure file share through separate server endpoints.

## Storage Account Recovery

**Documentation:**

https://learn.microsoft.com/azure/storage/common/storage-account-recover

Azure can recover an accidentally deleted storage account when the supported recovery conditions are met.

Storage account recovery is different from recovering data inside the account:

- **Storage account recovery** → recover the deleted storage account, where supported.
- **Blob soft delete or versioning** → recover blob data after deletion or overwrite.
- **Azure Files soft delete** → recover a deleted file share.
- **File share snapshot** → recover files from a point-in-time copy.

The detailed configuration of Blob soft delete, versioning, Azure Files soft delete and snapshots is covered in [Blob Storage and Azure Files](05-blob-storage-and-azure-files.md).

Recovering a deleted storage account is different from restoring its data from backup. For managed backup and longer-term recovery, see [Backup and Recovery](13-backup-and-recovery.md).

## Common Pitfalls

- Treating Azure File Sync as another storage type. It synchronises and caches Azure Files data; it does not replace Azure Files.
- Assuming Azure File Sync requires every file to remain fully stored on the local server. Cloud tiering can keep less frequently accessed content in Azure.
- Assuming cloud tiering removes the local namespace. The namespace remains visible even when file content is tiered.
- Confusing the volume free space policy with the date policy. They control tiering in different ways.
- Assuming cloud tiering always improves application performance. Frequent recalls can introduce additional latency.
- Treating storage account recovery as the same as restoring blob or file data.
- Assuming Azure File Sync is a backup solution. Synchronisation and caching do not replace a managed backup strategy.

## Quick Selection

- Keep a Windows file server while centralising files in Azure → Azure File Sync.
- Reduce local disk usage while keeping the file namespace available → Cloud tiering.
- Migrate a file server gradually → Azure File Sync.
- Recover an accidentally deleted storage account → Storage account recovery, where supported.
- Recover deleted or overwritten blob data → See [Blob Storage and Azure Files](05-blob-storage-and-azure-files.md).
- Restore protected data or workloads from recovery points → See [Backup and Recovery](13-backup-and-recovery.md).
