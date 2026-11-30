# Virtual Machines and Scale Sets

---

Virtual Machines • VM Sizes • Managed Disks • Encryption at Host • Availability Sets • Availability Zones • VM Scale Sets • VM Moves

Use Azure VMs when a workload needs control of the operating system or software stack. From there, work through VM size, disks, availability, scaling and how much platform management you want Azure to handle.

## Create and Configure Virtual Machines
**Documentation:**

https://learn.microsoft.com/azure/virtual-machines/overview

An Azure VM provides compute with control over the operating system and installed software.

A VM normally consists of:

```text
VM
├── OS disk
├── Data disk(s)
├── Network interface
└── Optional public IP
```

Use VMs when you need:

- Control over the operating system
- Custom software or agents
- Applications that are not suitable for PaaS
- Lift-and-shift of existing server workloads

The VM size determines CPU, memory, temporary storage, and network capabilities. Storage is charged separately from the VM compute cost.

## VM Sizes
**Documentation:**

https://learn.microsoft.com/azure/virtual-machines/sizes/overview

Choose a VM size that fits the workload; the largest size is not automatically the best choice.

Typical families include:

| Family | Typical focus |
| --- | --- |
| General purpose | Balanced CPU and memory |
| Compute optimised | Higher CPU relative to memory |
| Memory optimised | Higher memory relative to CPU |
| Storage optimised | High disk throughput and I/O |
| GPU | GPU-intensive workloads |

You can resize a VM if the target size is available in the region and supports the workload's requirements.

Check quotas and regional SKU availability when a required VM size cannot be deployed.

**Resizing:**

- If the new size is available on the VM's current hardware cluster, you can resize a **running** VM. It **restarts**.
- If the size isn't in the list, **stop (deallocate)** the VM first. Azure can then place it on any cluster, and every size in the region appears.
- A VM in an availability set: if the new size isn't on the set's cluster, **all VMs in the set** must be deallocated before resizing.
- Check that the new size supports the disks (for example, Premium SSD needs an "s" size), the NIC count, and the generation (Gen1/Gen2).
- **Quota:** regional vCPU quota and per-family quota both apply. A VM that is **Stopped (deallocated)** doesn't count towards quota; a VM that is only **Stopped** (from inside the OS) still does, and is still billed for compute.

### VM SLAs

| Deployment | VM connectivity SLA |
| --- | --- |
| Single VM with **Premium SSD, Premium SSD v2 or Ultra** for all disks | 99.9% |
| Single VM with Standard SSD | 99.5% |
| Single VM with Standard HDD | 95% |
| Two or more VMs in an **availability set** (or same dedicated host group) | 99.95% |
| Two or more VMs across **two or more availability zones** | 99.99% |

## Managed Disks

**Documentation:**

https://learn.microsoft.com/azure/virtual-machines/managed-disks-overview

Managed disks are Azure-managed block storage volumes for VMs.

Common disk types are:

- Standard HDD
- Standard SSD
- Premium SSD
- Premium SSD v2
- Ultra Disk

Choose the disk based on the workload's IOPS, throughput, latency, capacity, and cost requirements.

## When to Use Each Disk Type

| Disk type | When to use | Typical workload |
| --- | --- | --- |
| **Standard HDD** | Lowest-cost option for workloads that can tolerate higher latency and less consistent performance | Backup storage, infrequently accessed data, non-critical workloads |
| **Standard SSD** | Cost-effective SSD storage with more consistent performance than HDD | Development/test VMs, web servers, lightly used applications |
| **Premium SSD** | Production workloads that need low latency and high performance | Business-critical applications and production databases |
| **Premium SSD v2** | Performance-sensitive workloads that need configurable IOPS and throughput independently of disk size | Databases and workloads with changing I/O requirements |
| **Ultra Disk** | Extremely I/O-intensive workloads requiring very high IOPS and throughput with low latency | High-end databases and transaction-heavy workloads |

## Important Disk Selection Points

- **Standard SSD vs Premium SSD** → Standard SSD is the economical choice; Premium SSD is designed for demanding production workloads.
- **Premium SSD vs Premium SSD v2** → Premium SSD v2 provides more granular control over capacity, IOPS, and throughput.
- **Premium SSD v2 vs Ultra Disk** → Both offer high performance, but Ultra Disk targets the most demanding I/O workloads.
- **OS disk compatibility** → Premium SSD v2 and Ultra Disk cannot be used as OS disks. Use a supported disk type, such as Premium SSD.
- **VM compatibility** → Disk performance and availability also depend on VM size, region, and supported features.

Do not assume the VM size alone determines disk performance. Disk type, disk size, caching, and workload characteristics also matter.

The three main VM disk roles are:

- **OS disk** → operating system
- **Data disk** → application data
- **Temporary disk** → temporary data and cache

Do not store data that must survive VM redeployment or maintenance on the temporary disk.

**Disk operations:**

| Task | Rule |
| --- | --- |
| **Expand** a disk | Supported. Data disks can often be expanded live; OS disks and some cases need deallocation. Afterwards, extend the partition inside the OS |
| **Shrink** a disk | **Not supported.** Create a smaller disk and copy the data |
| **Change type** (Standard HDD ↔ Standard SSD ↔ Premium SSD) | Needs the VM restarted, normally by **deallocating** it (or detaching a data disk). Allowed **twice per day** per disk. Premium SSD v2 can't be the OS disk, and converting from it needs snapshots |
| Attach a data disk | Can be done while running. The number of data disks depends on the VM size |
| Disk caching | None / ReadOnly / ReadWrite. ReadOnly suits read-heavy data disks; changing caching on the OS disk restarts the VM |
| Snapshot | A point-in-time copy of one disk (full or incremental). Use it to create a new disk or move it between regions |
| Shared disks | Premium SSD, Premium SSD v2 and Ultra can be attached to several VMs (for clustered apps) |

Managed disks can also use availability zones. The disk's zone placement needs to be considered when designing zonal VMs.

## Encryption at Host
**Documentation:**

https://learn.microsoft.com/azure/virtual-machines/disks-enable-host-based-encryption-portal

Azure Storage encryption protects managed disks at rest. **Encryption at host** provides encryption for data stored on the VM host, including temporary disk and cached data.

Use encryption at host when the requirement specifically includes encryption of data processed or temporarily stored on the VM host.

Do not confuse:

- **Storage encryption** → protects data stored on managed disks
- **Encryption at host** → adds protection for data stored on the VM host, including temporary disks and caches


**Encryption at host prerequisites and limitations:**
- Register the `EncryptionAtHost` feature for the `Microsoft.Compute` provider in the subscription and wait until its state is **Registered**.
- VM size support varies by region and VM generation; check support before deployment.
- To enable or disable it on an existing VM, deallocate and reallocate the VM.
- It cannot be enabled on a VM or scale set that currently has, or has ever had, Azure Disk Encryption (ADE) enabled.
- For customer-managed keys, use a Disk Encryption Set (DES). The Key Vault must have soft delete and purge protection enabled. The **Disk Encryption Set, VM, managed disks and snapshots** must be in the same region and subscription. The Key Vault must be in the same region as the DES, but it can be in a different subscription; supported cross-tenant configurations also exist.
- Enabling encryption at host on a scale set protects VMs created after the setting is enabled; existing instances need separate handling.

**Configuring it:**

```bash
az feature register --namespace Microsoft.Compute --name EncryptionAtHost
az vm deallocate -g RG1 -n VM1
az vm update -g RG1 -n VM1 --set securityProfile.encryptionAtHost=true
az vm start -g RG1 -n VM1
```

| Encryption option | What it covers |
| --- | --- |
| Server-side encryption (SSE), platform-managed keys | Always on. Managed disks at rest in the storage cluster. **Not** temp disks or caches |
| SSE with customer-managed keys | The same, with your key in Key Vault via a **disk encryption set** |
| **Encryption at host** | SSE **plus** temp disk and caches encrypted, and data encrypted in transit to storage |
| Double encryption at rest | Platform key plus customer key on the disks |
| Azure Disk Encryption (ADE) | In-guest BitLocker/dm-crypt. **Retiring 15 September 2028** |

**ADE is different:** Azure Disk Encryption uses BitLocker (Windows) or dm-crypt (Linux) inside the guest OS and integrates with Key Vault. Encryption at host is a host-level platform feature. They cannot be enabled together on the same VM. ADE is scheduled for retirement on **15 September 2028**; in-place conversion is not supported, so use encryption at host for new designs where supported.

ADE prerequisites still appear in older questions: the **Key Vault must be in the same region and subscription as the VM**, with **"Azure Disk Encryption for volume encryption"** enabled in its access configuration. Windows can encrypt the OS disk alone or all disks, but not data disks alone.

**ADE migration documentation:** https://learn.microsoft.com/azure/virtual-machines/disk-encryption-migrate

## Availability Sets
**Documentation:**

https://learn.microsoft.com/azure/virtual-machines/availability-set-overview

An availability set is a logical grouping of VMs that spreads them across **fault domains** and **update domains**.

- **Fault domain** → separates VMs across different physical hardware/infrastructure failure boundaries.
- **Update domain** → groups VMs that can be restarted together during planned maintenance.

Availability sets are useful when availability zones are not available or when the workload needs the lower VM-to-VM latency of an availability set.

An availability set does not protect against every datacentre-level failure.

| Setting | Value |
| --- | --- |
| Fault domains | Up to **3** (2 in some regions). The default is 2 in the portal |
| Update domains | Up to **20**. The default is **5** |
| Placement | VMs are spread round-robin across domains, so 10 VMs with 5 update domains give 2 per domain |
| Planned maintenance | **One update domain at a time** is rebooted |
| Cost | No charge for the availability set itself |

Example: 10 VMs, 2 fault domains, 5 update domains → at most **2 VMs** are unavailable during planned maintenance, and at most **5** during a single rack (fault domain) failure.

- An availability set can't span zones, and a VM can't be in both an availability set and a zone.
- **VMs must be in the set when they are created.**

For new highly available VM workloads, Microsoft recommends considering VM Scale Sets with Flexible orchestration and availability zones where appropriate.


An existing VM cannot simply be added to an availability set after creation. To place it in an availability set, plan the set before VM creation; moving an existing VM generally requires recreating the VM and attaching its disks.

## Availability Zones
**Documentation:**

https://learn.microsoft.com/azure/reliability/reliability-virtual-machines

Availability zones are physically separate locations within an Azure region with independent power, cooling, and networking.

Use zones when the workload needs protection from a datacentre-level failure within a region.

```text
Region
├── Zone 1 → VM
├── Zone 2 → VM
└── Zone 3 → VM
```

A single zonal VM does not provide high availability by itself. The application needs multiple instances distributed across zones.

Availability zones are stronger isolation than availability sets, but they can involve higher latency between instances and require zone support for the selected VM size and related resources.

## VM Scale Sets
**Documentation:**

https://learn.microsoft.com/azure/virtual-machine-scale-sets/overview

Virtual Machine Scale Sets (VMSS) manage a group of VMs as a single scalable resource.

Use VMSS when the application needs:

- Multiple VM instances
- Consistent VM configuration
- Horizontal scaling
- Automatic scaling based on demand
- Load-balanced application instances

The basic model is:

```text
                Load Balancer
                      ↓
          ┌───────────┼───────────┐
          ↓           ↓           ↓
         VM          VM          VM
```

VMSS can automatically increase or decrease the number of instances based on demand or a defined schedule.

### Flexible Orchestration
**Documentation:**

https://learn.microsoft.com/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-orchestration-modes

Flexible orchestration provides a more flexible VMSS model and is recommended by Microsoft for high availability with a broad range of VM capabilities.

It is useful for workloads that need:

- Large-scale VM management
- Fault-domain or zone distribution
- Different VM configurations
- Stateful or quorum-based workloads
- A combination of Spot and regular VMs

The orchestration mode is chosen when the scale set is created and cannot later be changed.


### VM Scale Set upgrade policy
**Documentation:**

https://learn.microsoft.com/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-upgrade-policy

For VM Scale Sets using **Uniform orchestration**, the upgrade policy controls how model changes reach existing instances:

| Mode | Behaviour |
| --- | --- |
| Automatic | Azure applies model changes automatically; instance update order and simultaneous downtime aren't guaranteed. |
| Manual | Existing instances stay on the old model until you explicitly upgrade them. New instances use the latest model. |
| Rolling | Azure updates instances in batches to preserve availability; configure health monitoring and batch settings. |

Rolling upgrades require health monitoring: use the **Application Health extension** with Flexible orchestration; with Uniform orchestration, use a health probe or the Application Health extension.

## VMSS Availability and Scaling
**Documentation:**

https://learn.microsoft.com/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-use-availability-zones

A VMSS can distribute instances across availability zones.

For high availability, a zone-spanning scale set can spread instances across multiple zones.

A scale set without explicit zones is regional/nonzonal. It does not provide the same guarantee of zone-level fault isolation.

Autoscale can add or remove instances based on metrics such as CPU utilisation or a schedule.

How an autoscale setting is built:

| Part | Meaning |
| --- | --- |
| **Minimum / Maximum / Default** instances | Autoscale never goes below min or above max. **Default** is used when metrics can't be read |
| **Scale-out rule** | for example, *average CPU > 70% over 10 minutes → increase count by 2* |
| **Scale-in rule** | for example, *average CPU < 30% over 10 minutes → decrease count by 1*. Always pair it with a scale-out rule, and leave a gap between thresholds to avoid flapping |
| **Cooldown** | Time to wait after a scale action before acting again (default 5 minutes) |
| **Schedule / profiles** | Different limits or rules for, say, business hours; a fixed instance count for a date range |
| **Scale-in policy** | Which instance is removed: **Default** (balance across zones and fault domains, then highest ID), **NewestVM**, or **OldestVM**. Instance protection can exempt specific VMs |

Autoscale scales out if **any** scale-out rule is met, and scales in only when **all** scale-in rules are met.

Do not confuse **availability** with **autoscale**:

- Availability → keep enough healthy instances across failure boundaries
- Autoscale → change capacity as demand changes

You often use both together.


## VM Extensions and Run Command

| Need | Tool |
| --- | --- |
| Run a script (from a storage account or URL) during or after deployment, for example, install IIS | **Custom Script Extension** |
| Run a one-off command on a running VM from the portal or CLI, for example, troubleshooting | **Run Command** |
| Configure Linux at first boot | **cloud-init** (custom data) |
| Collect guest metrics and logs | Azure Monitor Agent extension |
| Reset a forgotten local admin password or RDP configuration | **VMAccess extension** / *Reset password* in the portal |
| Can't RDP/SSH at all | **Serial console** (needs boot diagnostics) or redeploy |

**Redeploy** moves the VM to a new host in the same region. The temporary disk is lost, and so is a dynamic public IP.

## Move a Virtual Machine
**Documentation:**

https://learn.microsoft.com/azure/azure-resource-manager/management/move-resource-group-and-subscription
https://learn.microsoft.com/azure/resource-mover/tutorial-move-region-virtual-machines

A VM can be moved to another resource group, subscription, or region when the resource type and dependencies support the move.

Moving a VM is not simply changing its location property.

Check all dependent resources before a move, including:

- Network interfaces
- Disks
- Public IPs
- Availability configuration
- Related networking resources

A regional move generally involves creating resources in the destination region rather than physically moving the existing VM hardware.

Not every Azure resource supports every type of move.

## VM vs VM Scale Set
| Requirement | VM | VM Scale Set |
| --- | --- | --- |
| Single server workload | Strong fit | Usually unnecessary |
| Multiple consistent VM instances | Possible but manual | Strong fit |
| Automatic horizontal scaling | No built-in VM-level scaling | Yes |
| Centralised management of many instances | Limited | Strong |
| Load-balanced application tier | Possible | Strong fit |
| Fault-domain/zone distribution at scale | Manual | Built in to scale-set model |

If there is only one VM and no requirement for automatic scaling or instance-level redundancy, a VM is usually simpler.

## Numbers Worth Knowing

| Item | Value |
| --- | --- |
| Availability set fault domains | Up to 3 |
| Availability set update domains | Up to 20 (default 5) |
| SLA: single VM (all Premium/Ultra disks) / availability set / zones | 99.9% / 99.95% / 99.99% |
| Disk type changes per disk per day | 2 |
| Autoscale cooldown default | 5 minutes |
| ADE retirement | 15 September 2028 |

## Common Pitfalls
- Storing persistent application data on the temporary disk.
- Trying to shrink a managed disk.
- Resizing to a size that isn't listed without deallocating first.
- Counting a VM stopped from inside the OS as deallocated; it still uses quota and is billed.
- Assuming a single VM in an availability zone is highly available; zone placement alone does not provide redundancy.
- Assuming a VM Scale Set automatically provides high availability. Instances must be distributed across suitable failure boundaries.
- Confusing autoscale with high availability. Autoscale changes capacity; it does not by itself provide fault isolation.
- Assuming every VM size is available in every region or availability zone.
- Treating a regional VM move as a simple location change; supported move paths and dependent resources must be checked.
- Confusing encryption at host with managed-disk encryption.
- Choosing an availability set by default without considering availability zones or Flexible VM Scale Sets.

## Design Considerations
Start with the workload requirement:

- OS-level control → Azure VM
- Balanced CPU and memory → general-purpose VM size
- CPU-heavy workload → compute-optimised size
- Memory-heavy workload → memory-optimised size
- High disk I/O → appropriate storage-optimised VM/disk combination
- Multiple identical instances → VM Scale Set
- Demand-based horizontal scaling → VM Scale Set + autoscale
- Datacentre-level resilience → availability zones
- Regions without availability zones → availability set

For disks, choose based on **latency, IOPS, throughput, capacity, and cost**, not just disk size.

For availability, decide what failure must be tolerated. Availability sets isolate VM instances from some hardware and maintenance failures. Availability zones provide stronger datacentre-level isolation within a region.

For a stateless application tier, VM Scale Sets with multiple instances and autoscale are usually a better fit than manually managing individual VMs.

