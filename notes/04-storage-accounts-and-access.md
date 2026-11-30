# Storage Accounts and Access

---

Storage Accounts • Performance • Redundancy • Encryption • Access Keys • SAS • Stored Access Policies • Identity-Based Access • Network Access • Storage Tools

Choose the storage account configuration around the workload. The decisions usually come down to performance, redundancy, security, network access and cost.

## Storage Accounts
**Documentation:**
https://learn.microsoft.com/azure/storage/common/storage-account-overview

A storage account provides a namespace and management boundary for Azure Storage data.

The most common choice is **Standard general-purpose v2 (`StorageV2`)**. It supports Blob Storage, Azure Files, Queue Storage, and Table Storage.

| Account type                | Typical use                                                 |
| --------------------------- | ----------------------------------------------------------- |
| Standard general-purpose v2 | General-purpose blobs, files, queues, and tables            |
| Premium block blobs         | High transaction rates and low-latency block blob workloads |
| Premium file shares         | High-performance Azure Files                                |
| Premium page blobs          | Page blob workloads                                         |

Use a premium account type only when the workload has a specific performance requirement.

- Premium accounts (block blob, file shares, page blobs) support only **LRS or ZRS**, with no geo-redundancy.
- **Premium SMB/NFS file shares need a FileStorage account.** A Standard GPv2 account can't host premium shares.
- Storage account names are 3–24 characters, lowercase letters and numbers only, and globally unique.

## Storage Redundancy
**Documentation:**
https://learn.microsoft.com/azure/storage/common/storage-redundancy

Redundancy determines how Azure maintains copies of storage data and which failures the data can tolerate.

| Option | Protection |
| --- | --- |
| LRS | Three synchronous copies within a single physical location in the primary region |
| ZRS | Synchronously replicates data across availability zones in the primary region |
| GRS | Replicates data to a secondary region |
| GZRS | ZRS in the primary region plus geo-replication to a secondary region |
| RA-GRS | GRS with read access to the secondary region |
| RA-GZRS | GZRS with read access to the secondary region |

Choose redundancy from the failure scenario:

- Zone failure → ZRS
- Regional failure → GRS/GZRS
- Need secondary-region reads → RA-GRS/RA-GZRS

Geo-replication does not make the secondary region immediately writable. Account failover is required to restore write availability after a regional failure.

The redundancy setting applies to the storage services in the account. Use separate storage accounts when workloads need materially different redundancy requirements.

**Changing redundancy:** switching between LRS, GRS and RA-GRS (and between ZRS, GZRS and RA-GZRS) is a simple setting change. Adding or removing **zone** redundancy (for example, LRS → ZRS) is a **conversion** that Azure carries out over time, so plan for it. The Archive tier isn't available on ZRS, GZRS or RA-GZRS accounts.

**Customer-managed account failover:** with GRS/GZRS you can start a failover yourself. The secondary becomes the primary, the account becomes **LRS** in the new region, and data not yet replicated can be lost (check **Last Sync Time**).

## Object Replication
**Documentation:**
https://learn.microsoft.com/azure/storage/blobs/object-replication-overview

Object replication copies block blobs asynchronously from a source storage account to a destination account.

Use it when selected blob data needs to be replicated between storage accounts.

| Requirement | Use |
| --- | --- |
| Storage-account-level geo-redundancy | GRS/GZRS |
| Replicate selected block blobs between accounts | Object replication |
| Read replicated data from a geo-redundant secondary | RA-GRS/RA-GZRS |

Object replication is asynchronous, so the destination can lag behind the source.


### Object replication prerequisites

Before creating an object replication policy:

- Enable **blob versioning** on both source and destination accounts.
- Enable **change feed** on the source account.
- Both accounts must be **general-purpose v2** or **premium block blob** accounts.
- Replication supports **block blobs** only; it does not support append blobs or page blobs.
- Hierarchical namespace (Data Lake Storage) accounts aren't supported.

These prerequisites are easy exam distractors. Enabling versioning and change feed can add storage costs.

## Storage Account Encryption
**Documentation:**
https://learn.microsoft.com/azure/storage/common/storage-service-encryption

Azure Storage encrypts data at rest by default.

Microsoft-managed keys are the default. Customer-managed keys can be used when greater control over key management is required.

Encryption at rest does not replace access control or network restrictions.


### Customer-managed key prerequisites

For Azure Storage customer-managed keys, the Key Vault or Managed HSM must have:
- Soft delete enabled.
- Purge protection enabled.
- An RSA or RSA-HSM key with a 2048-, 3072- or 4096-bit key size.

The Key Vault can be in a different region or subscription from the storage account within the same tenant; supported cross-tenant configurations are also available. When configuring CMK as part of creating a storage account, use a **user-assigned managed identity** because a system-assigned identity does not exist until the account is created. For an existing account, either a system-assigned or user-assigned identity can be used, depending on the configuration.

Keep the encryption key, identity permissions and key rotation configuration in mind; CMK does not replace RBAC or network access controls.

## Access Keys
**Documentation:**
https://learn.microsoft.com/azure/storage/common/storage-account-keys-manage

Storage account keys provide broad access to the account.

Avoid distributing account keys when a narrower identity-based permission or SAS is sufficient.

Regenerating a key affects clients still using that key, so plan key rotation carefully.

Zero-downtime rotation:

```text
Apps use key1 → switch apps to key2 → regenerate key1 → (next time) switch to key1 → regenerate key2
```

- Listing keys is a management-plane POST (`listKeys`). A **ReadOnly lock** on the account blocks it, and any role with `listKeys` effectively has full data access.
- Better options: store keys in **Key Vault** with a rotation reminder or policy, or set **Allow storage account key access = Disabled** so only Microsoft Entra ID (and user delegation SAS) works.
- Regenerating a key **invalidates every account SAS and service SAS signed with it**.

## Shared Access Signatures
**Documentation:**
https://learn.microsoft.com/azure/storage/common/storage-sas-overview

A Shared Access Signature (SAS) provides delegated, time-limited access to storage resources.

A SAS can restrict:

- Resource
- Permissions
- Start and expiry time
- Protocol
- IP address, where supported

Use SAS when a client needs limited access without receiving the storage account key.

Keep the permissions and lifetime as narrow as possible. Treat a SAS like a credential.


### SAS types at a glance

| SAS type | Signed with | Scope | Stored access policy |
| --- | --- | --- | --- |
| User delegation SAS | User delegation key obtained with Microsoft Entra credentials | Blob, Data Lake Storage, Queue, Table and Azure Files | No |
| Service SAS | Storage account key | A resource in one storage service | **Yes** |
| Account SAS | Storage account key | Services and service-level operations allowed by the SAS | No |

A stored access policy can centrally change or revoke the constraints of an associated **service SAS**. User delegation SAS and account SAS are ad hoc only.

A user delegation SAS is generally the preferred option for Blob Storage when Entra-based delegation is suitable. It avoids signing the SAS directly with the storage account key.

An ad hoc SAS signed with an account key has no stored policy to revoke. To invalidate it, rotate the signing account key (which also affects other clients using that key). A user delegation SAS can be revoked by revoking the user delegation keys, subject to the service's revocation behaviour.

### Reading a SAS Token

Questions often show a token and ask what it allows:

```text
?sv=2024-11-04&ss=b&srt=co&sp=rl&st=2026-12-01T00:00:00Z&se=2026-12-31T00:00:00Z&spr=https&sip=203.0.113.0-203.0.113.255&sig=...
```

| Parameter | Meaning | Example values |
| --- | --- | --- |
| `sv` | Service version | Date |
| `ss` | **Services** (account SAS only) | `b` blob, `f` file, `q` queue, `t` table |
| `srt` | **Resource types** (account SAS only) | `s` service, `c` container, `o` object |
| `sr` | Resource (service SAS) | `b` blob, `c` container, `f` file, `s` share, `d` directory |
| `sp` | **Permissions** | `r` read, `w` write, `d` delete, `l` list, `a` add, `c` create, `u` update, `p` process |
| `st` / `se` | Start / **expiry** (UTC) | ISO timestamps |
| `sip` | Allowed client IP or range | `203.0.113.0-203.0.113.255` |
| `spr` | Protocol | `https` or `https,http` |
| `si` | Stored access policy identifier (service SAS) | Policy name |
| `skoid`, `sktid`… | Present only on a **user delegation SAS** | Entra key details |
| `sig` | Signature | — |

The token above is an account SAS for the Blob service: read and list on containers and objects, HTTPS only, from 203.0.113.x only, during December. It can't upload (no `w`, `c` or `a`), and it doesn't work from any other IP.

### Stored Access Policies
**Documentation:**
https://learn.microsoft.com/rest/api/storageservices/define-stored-access-policy

A stored access policy can be used with a service SAS to define permissions and validity centrally at the container or share level, where supported.

- Up to **5 stored access policies** per container, file share, queue or table.
- A SAS that references a policy (`si=`) gets its permissions and times from the policy. To revoke it, **delete the policy or change its expiry**. Removing all policies doesn't affect SAS tokens that don't reference one.
- Changes can take up to 30 seconds to take effect.

> **EXAM TIP**
> Temporary delegated access → SAS.
> Centralised control of service SAS permissions and revocation → stored access policy, where supported.
> Revoke one SAS without rotating keys → service SAS with a stored access policy, then delete or edit the policy.

## Identity-Based Access
**Documentation:**
[Azure Files identity-based authentication](https://learn.microsoft.com/azure/storage/files/storage-files-active-directory-overview) · [Share and file permissions](https://learn.microsoft.com/azure/storage/files/secure-files)

For Blob Storage, identity-based access is Microsoft Entra ID plus data roles such as `Storage Blob Data Reader`. See [Note 02](02-identity-and-access.md#resource-management-and-data-access).

For Azure Files over SMB, pick **one identity source per storage account**:

| Identity source | Fit |
| --- | --- |
| On-premises AD DS | Existing AD DS; clients can reach domain controllers; identities synced to Entra ID |
| Microsoft Entra Domain Services | Managed domain in Azure; clients joined to it |
| Microsoft Entra Kerberos | Entra-joined or hybrid-joined clients without domain-controller connectivity |

For SMB access, both share-level and file/directory-level permissions apply:

- **Share level** → Azure RBAC determines whether the identity can access the share.
- **File/directory level** → Windows ACLs determine access within the share.

Common share-level data roles:

| Role | Permission |
| --- | --- |
| Storage File Data SMB Share Reader | Read files and directories |
| Storage File Data SMB Share Contributor | Read, write, and delete |
| Storage File Data SMB Share Elevated Contributor | Read, write, delete, and modify ACLs |

Use the least privileged role that meets the requirement. A share-level role does not override a restrictive file ACL, and a permissive ACL does not grant share access by itself.

Identity-based authentication does not apply to NFS shares. Network access must also be configured separately.

For Blob versioning, soft delete, point-in-time restore, and Azure Files snapshots, see [Blob Storage and Azure Files](05-blob-storage-and-azure-files.md#blob-versioning-soft-delete-and-point-in-time-restore). For the workload-to-vault mapping, see [Backup and Recovery](13-backup-and-recovery.md#which-vault-for-which-workload).

## Storage Network Access
**Documentation:**
https://learn.microsoft.com/azure/storage/common/storage-network-security

Storage accounts can restrict network access using public network controls, IP rules, virtual network rules, and private endpoints.

Network rules decide which clients can reach the storage endpoint. They do not replace authentication or authorisation.

Storage firewall details that decide questions:

| Setting | Detail |
| --- | --- |
| Public network access | Enabled from all networks / **Enabled from selected networks** / Disabled (private endpoints only) |
| **Virtual network rules** | Allow a subnet. Needs the **Microsoft.Storage service endpoint** on that subnet (the portal can enable it for you) |
| **IP network rules** | Public IPv4 addresses or ranges only. **Private (RFC 1918) ranges aren't allowed**, so on-premises traffic arriving over a private path needs a private endpoint |
| **Resource instance rules** | Allow a specific Azure resource instance (for example, one Synapse workspace) through its managed identity |
| **Trusted Microsoft services** exception | Lets listed Azure services (for example, Azure Backup, Event Grid, Azure Monitor) reach the account despite the firewall |
| Private endpoint traffic | **Not affected by the firewall rules.** It is always allowed through the private endpoint |

The firewall controls network reachability only. The caller still needs valid authorisation (Entra role, SAS or key).

For the service endpoint vs private endpoint decision, public IP/subnet rules, and Private DNS zone configuration, see [Note 10 — Virtual Networking and Routing](10-virtual-networking-and-routing.md). This note focuses on Storage-specific network restrictions and access control.

## Storage Explorer and AzCopy
### Azure Storage Explorer
**Documentation:**
https://learn.microsoft.com/azure/storage/storage-explorer/vs-azure-tools-storage-manage-with-storage-explorer

Storage Explorer is a graphical tool for browsing and managing Azure Storage data.

- It connects with a Microsoft Entra sign-in, an account name and key, a **SAS**, or a connection string.
- With Entra sign-in, browsing data needs a **data role** (for example, Storage Blob Data Reader). With only Reader, it falls back to account keys, if it's allowed to list them.
- It uses AzCopy internally for transfers, and can manage blobs, files, queues, tables, snapshots and soft-deleted items.

### AzCopy
**Documentation:**
https://learn.microsoft.com/azure/storage/common/storage-use-azcopy-v10

AzCopy is a command-line utility for copying data to and from Azure Storage.

Use it for scripted or high-volume data transfer.

```bash
# Upload a folder recursively
azcopy copy "C:\data" "https://st1.blob.core.windows.net/data?<SAS>" --recursive

# Account-to-account (server-to-server: data doesn't pass through your machine)
azcopy copy "https://st1.blob.core.windows.net/images?<SAS>" "https://st2.blob.core.windows.net/archive?<SAS>" --recursive

# Make the destination match the source (only copies changes; can delete extras)
azcopy sync "C:\data" "https://st1.blob.core.windows.net/data?<SAS>" --delete-destination=true

# Sign in with Entra ID instead of a SAS
azcopy login
```

| Point | Detail |
| --- | --- |
| Authentication | **Microsoft Entra ID** (`azcopy login`, needs a data role such as Storage Blob Data Contributor) or a **SAS** appended to the URL. Azure Files supports both, using a data role for Entra access |
| `copy` vs `sync` | `copy` transfers everything you name. `sync` compares the two sides and transfers only differences, and can delete extras |
| Server-to-server | Used automatically when both source and destination are storage URLs |
| Supported directions | Local ↔ Blob/Files, Blob ↔ Blob, Files ↔ Files, Blob ↔ Files, and from Amazon S3 / Google Cloud Storage to Blob |
| Recovery | Jobs log to a plan file, so `azcopy jobs resume` continues a failed job |

## Numbers Worth Knowing

| Item | Value |
| --- | --- |
| Copies kept by LRS | 3, in one datacentre |
| Stored access policies per container/share/queue/table | 5 |
| Access keys per account | 2 |
| Storage account name | 3–24 lowercase letters and numbers, globally unique |
| Premium account redundancy | LRS or ZRS only |
| Archive tier | Only on LRS, GRS and RA-GRS |

## Common Pitfalls
- Choosing redundancy without identifying the failure scenario.
- Adding an on-premises private IP range to the storage firewall; IP rules accept only public addresses.
- Expecting firewall rules to block traffic arriving through a private endpoint.
- Assuming GRS/GZRS makes the secondary region immediately writable.
- Treating object replication as the same as GRS/GZRS.
- Giving applications storage account keys when a narrower SAS or identity-based permission is sufficient.
- Treating a SAS as harmless because it is time-limited.
- Assuming stored access policies apply to every SAS type and service.
- Assigning a share-level RBAC role for Azure Files and forgetting the file/directory ACLs, or the reverse.
- Assuming firewall rules replace authentication and authorisation.
- Assuming a service endpoint gives storage a private IP in the VNet. Private endpoints do that.
- Treating encryption at rest as a replacement for access control.
- Assuming all storage account types support the same services, performance, and redundancy options.

## Design Considerations

Use separate storage accounts when workloads have materially different redundancy, performance, security, or network requirements.
