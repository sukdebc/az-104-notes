# Containers and App Service

Azure Container Registry • Container Instances • Container Apps • App Service • Scaling • Deployment Slots • Networking • TLS

The main choice is how much of the hosting environment you want to manage. Containers give you control over the application package and runtime, while App Service provides a managed platform for web apps and APIs.

---

## Azure Container Registry
**Documentation:**
https://learn.microsoft.com/azure/container-registry/container-registry-intro

Azure Container Registry (ACR) is a private registry for storing and managing container images and related artifacts.

Use ACR when container images need a private Azure-hosted registry.

```text
Build
  ↓
Azure Container Registry
  ↓
ACI / Container Apps / App Service
```

### SKU and Authentication Decisions
| Requirement | Decision |
| --- | --- |
| Development, evaluation, or low usage | **Basic** |
| Typical production use with more storage and throughput | **Standard** |
| Geo-replication, private endpoints, or highest throughput/limits | **Premium** |

Geo-replication is a Premium feature. It lets deployments in multiple regions pull images from a nearby replica while you manage one registry.

For authentication, prefer Microsoft Entra ID and least-privilege role assignments over shared credentials:

- **Managed identity + `AcrPull`** → preferred when an Azure-hosted workload only needs to pull images from a registry. Use `AcrPush` when it must also push images.
- **Microsoft Entra user or service principal** → use for developers or automation that need registry access; assign only the required permissions.
- **Admin user** → disabled by default and grants broad registry-wide push/pull access. Enable it only when a scenario specifically requires it, such as certain portal-based deployments, not as the default for applications.

ACR stores the images; it does not run them. ACI, Container Apps and App Service provide the compute that runs the application.

## Azure Container Instances
**Documentation:**
https://learn.microsoft.com/azure/container-instances/

Azure Container Instances (ACI) runs containers directly without requiring you to manage virtual machines or a container orchestrator.

Use ACI for:

- Short-lived workloads
- Simple container deployments
- Batch or data-processing jobs
- Development or testing
- Workloads that do not need orchestration

ACI supports **container groups**, allowing related containers to run together and share resources such as networking.

ACI is useful when the requirement is **run a container without managing the underlying infrastructure**, but it is not a full container orchestration platform.

### Restart Policies
ACI supports restart policies such as:

- **Always** → restart containers when they terminate
- **OnFailure** → restart when the container exits unsuccessfully
- **Never** → run the container and leave it stopped after completion

Choose the policy from the workload behaviour rather than assuming every container should restart.

### ACI Container Groups

**Documentation:**
https://learn.microsoft.com/azure/container-instances/container-instances-container-groups

A container group is the top-level resource in Azure Container Instances.

It can contain one or more containers that share:

- One IP address and port space.
- Storage volumes mounted by the containers.
- A lifecycle managed as one group.

A multi-container group is useful when closely related containers must run together.

Example:

```text
Container Group
│
├── Application container
│
├── Logging container
│
└── Supporting container
```

Containers in the same group can communicate using `localhost` and share mounted volumes.

Use a multi-container group when containers are tightly coupled and need to be deployed and managed together.

Multi-container groups support Linux containers only. Windows containers run as a single container instance. Multi-container groups are normally deployed with an ARM template or YAML file.

Do not use ACI as a replacement for Kubernetes when the workload needs orchestration across many containers or hosts.

### ACI Deployment and Lifecycle

An ACI container group can be created through the Azure portal, Azure CLI, ARM templates, or Bicep.

Example Azure CLI command:

```bash
az container create \
  --resource-group myResourceGroup \
  --name myContainerGroup \
  --image mcr.microsoft.com/azuredocs/aci-helloworld \
  --dns-name-label my-aci-app \
  --ports 80
```

When a configuration change cannot be applied to an existing container group, redeploy the group with the required configuration.

## Azure Container Apps
**Documentation:**
https://learn.microsoft.com/azure/container-apps/overview

Azure Container Apps is a serverless platform for running containerised applications without managing the underlying infrastructure or Kubernetes orchestration.

Use Container Apps for:

- APIs
- Microservices
- Background processing
- Event-driven applications
- Container workloads that need automatic scaling

Container Apps can scale based on HTTP traffic, CPU/memory, events, and KEDA-supported scalers.

Most applications can scale to zero, although applications using CPU or memory scaling cannot scale to zero.

Container Apps also support revisions and traffic splitting, which can be useful for controlled application releases.


### Container Apps scaling defaults
**Documentation:**

https://learn.microsoft.com/azure/container-apps/scale-app

If no custom scale rule is defined, the default HTTP rule uses **min replicas 0** and **max replicas 10** (maximum configurable replicas can be higher, up to 1,000).

For custom KEDA rules, the default polling interval is **30 seconds** and cooldown period is **300 seconds**. The cooldown applies when scaling from the final replica to zero.

**Exam trap:** If ingress is disabled and there is no custom scale rule or `minReplicas` setting, the app can scale to zero and has no trigger to start again. Set `minReplicas` to 1 or define a suitable non-HTTP scale rule when the app must remain active or be activated by an event.

## ACI vs Container Apps
| Requirement | ACI | Container Apps |
| --- | --- | --- |
| Run a container quickly | Strong fit | Yes |
| No infrastructure management | Yes | Yes |
| Orchestration | No | Managed by platform |
| Application autoscaling | Limited | Strong |
| Scale to zero | Not the main model | Yes for supported scaling |
| Microservices | Basic scenarios | Strong fit |
| Event-driven scaling | Limited | Strong fit |
| Revisions / traffic splitting | No | Yes |

Use ACI for a container that just needs to run; choose Container Apps when the workload needs managed ingress, scaling, revisions, or event-driven behaviour.

## App Service
**Documentation:**
https://learn.microsoft.com/azure/app-service/overview

Azure App Service is a managed platform for web applications, mobile back ends, and REST APIs.

It supports common application stacks including:

- .NET
- Java
- Node.js
- Python
- PHP

It can also run custom containers.

Use App Service when the workload is primarily a web application or API and you want Azure to manage the underlying infrastructure.

You manage the application and configuration rather than the operating system and VM infrastructure.

## App Service Plan
**Documentation:**
https://learn.microsoft.com/azure/app-service/overview-hosting-plans

An App Service app runs inside an **App Service plan**.

The plan defines the underlying compute characteristics, including:

- Operating system
- Region
- VM instances
- VM size
- Pricing tier

Multiple apps can share the same App Service plan.

This is important for scaling and cost:

> Apps in the same App Service plan share the same VM instances and scale together.

If one application needs to scale independently from another, separate App Service plans may be appropriate.

The pricing tier also determines which App Service features are available.

## App Service Plan Tiers

The pricing tier determines the available compute capacity and features.

| Tier | Key features | Typical use |
|---|---|---|
| **Free (F1)** | Shared infrastructure, limited resources | Learning and experimentation |
| **Shared (D1)** | Shared infrastructure, custom domains, limited resources | Basic development and testing |
| **Basic (B1–B3)** | Dedicated compute, manual scaling, no deployment slots | Small production workloads |
| **Standard (S1–S3)** | Dedicated compute, autoscale, deployment slots (up to 5) | Production applications |
| **Premium (P*)** | Higher performance, more compute and memory, autoscale, more deployment slots (up to 20) | High-performance production workloads |
| **Isolated (I*)** | Runs in an App Service Environment (ASE), isolated and dedicated environment | Applications requiring network isolation |

*Exact capabilities and limits depend on the App Service generation, OS and region.*

### Quick tier selection

| Requirement | Tier |
|---|---|
| Free hosting for experimentation | Free |
| Shared infrastructure | Shared |
| Dedicated compute without deployment slots | Basic |
| Autoscaling or deployment slots | Standard or higher |
| Higher performance and more deployment slots | Premium |
| App Service Environment / isolated hosting | Isolated |

**Exam tip:** Remember the key distinction: Basic provides dedicated compute; Standard adds autoscale and deployment slots; Premium provides greater performance; Isolated provides an isolated hosting environment.


## App Service Scaling
**Documentation:**
https://learn.microsoft.com/azure/app-service/manage-scale-up

There are two different scaling directions:

- **Scale up** → change the App Service plan to a different pricing/compute tier
- **Scale out** → increase the number of instances

For automatic scaling, App Service supports autoscale and, on supported tiers, automatic scaling.

Do not confuse scaling the app with scaling the plan. Because apps in the same plan share compute resources, scaling the plan affects all apps in that plan.

## App Service Configuration
**Documentation:**
https://learn.microsoft.com/azure/app-service/configure-common

App Service application settings are exposed to application code as environment variables.

Use app settings for configuration that should vary between environments without changing the application code.

Connection strings can also be configured in App Service and are encrypted when stored.

For secrets and Azure service access, prefer managed identities or Key Vault references where appropriate rather than embedding credentials in application configuration.

## Deployment Slots
**Documentation:**
https://learn.microsoft.com/azure/app-service/deploy-staging-slots

Deployment slots provide separate environments for an App Service app.

A common pattern is:

```text
Production
    ↑
  Swap
    ↑
Staging
```

Deploy and test the new version in a staging slot, then swap it with production.

Use slots for:

- Testing a release before production
- Blue/green deployment
- Reducing deployment downtime
- Quick rollback by swapping slots

Some configuration settings can be made **slot-specific** so that they do not move during a swap.

Do not assume every setting swaps in the same way. Check whether the setting is configured as a deployment slot setting.

| Swaps with the content | Stays with the slot |
| --- | --- |
| App settings and connection strings **not** marked as slot settings | App settings and connection strings **marked "Deployment slot setting"** |
| General settings (framework version, 32/64-bit, web sockets) | Publishing endpoints, custom domain names, TLS bindings, scale settings |
| Handler mappings, public certificates | Managed identity, IP restrictions, Always On, VNet integration, WebJobs schedulers |

- A swap first applies the target slot's settings to the source and warms it up, then swaps. **Swap with preview** pauses after warm-up so you can validate.
- **Auto swap** swaps staging into production automatically after each deployment (Windows apps).
- Slots share the plan's instances. Standard gives 5 slots, Premium 20 (including production).
- To move a share of traffic to a slot, set the **traffic %** on the slot (testing in production).

## Custom Domains and TLS
**Documentation:**
https://learn.microsoft.com/azure/app-service/configure-ssl-bindings

An App Service app can use a custom DNS name instead of its default Azure hostname.

TLS certificates can be bound to the custom hostname to provide HTTPS.

The general flow is:

```text
Custom domain
      ↓
DNS mapping
      ↓
App Service
      ↓
TLS certificate
      ↓
HTTPS
```

A DNS record maps the custom hostname to the App Service endpoint. The certificate provides TLS for the hostname.

Do not confuse DNS mapping with certificate configuration. Both are required for a normal custom HTTPS endpoint.


**Custom domain DNS pattern:**

| Hostname | Typical DNS records |
| --- | --- |
| Root/apex domain (`contoso.com`) | A record to the App Service IP plus a TXT `asuid` verification record |
| Subdomain (`www.contoso.com`) | CNAME to the App Service default hostname plus TXT `asuid` verification |

Do not use a CNAME at the zone apex. App Service custom domains require a paid App Service plan (not Free F1). App Service Managed Certificates require Basic or higher; IP-based SSL requires Standard or higher. Confirm current certificate and domain feature requirements for the selected plan and hostname.

## App Service Networking
**Documentation:**
https://learn.microsoft.com/azure/app-service/networking-features

App Service provides several networking capabilities, including access restrictions, VNet integration, and private endpoints.

The direction matters:

- **VNet integration** → allows the App Service app to make outbound connections into a VNet.
- **Private endpoint** → provides private inbound access to the App Service app through a private IP.

This distinction is a common exam trap.

For example:

```text
App Service → VNet
       ↓
  VNet Integration
```

versus:

```text
Client in VNet
       ↓
 Private Endpoint
       ↓
 App Service
```

## App Service Backup
**Documentation:**
https://learn.microsoft.com/azure/app-service/manage-backup

App Service supports backups for supported apps and configurations.

Backup configuration includes the storage location and backup schedule/retention settings.

Backups are useful for application recovery, but they should not be confused with the broader Azure Backup service used for other Azure resources.

The availability of backup features depends on the App Service pricing tier and configuration.


### App Service backup: automatic vs custom

Backups are supported on **Basic, Standard, Premium and Isolated** tiers. Basic supports backup/restore only for the production slot.

| Feature | Automatic backup | Custom backup |
| --- | --- | --- |
| Configuration | No schedule configuration required | Configure storage account and schedule |
| Maximum backup size | 30 GB | 10 GB (up to 4 GB linked database) |
| Linked database | Not included | Supported for eligible linked databases |
| Storage account | Not required | Required |
| Frequency | Hourly, fixed | Configurable; minimum every 2 hours |
| Retention | Fixed 30 days | Configurable, 0–30 days or indefinite |
| Backup over VNet | Not supported | Supported |

Automatic backups do not include linked databases. Custom backup support for linked databases has a published retirement date of 31 March 2028; check the current Learn page before relying on it.

## Moving App Service Resources
**Documentation:**
https://learn.microsoft.com/azure/azure-resource-manager/management/move-limitations/app-service-move-limitations

App Service resources can be moved between resource groups or subscriptions, subject to specific restrictions.

For a cross-subscription move:

- Source and destination subscriptions must belong to the same Microsoft Entra tenant.
- All App Service resources in the original resource group must be moved together.
- The destination resource group must not already contain App Service resources.
- Resources must be moved from the resource group in which they were originally created.
- App Service Environments cannot be moved to another resource group or subscription.

Additional considerations:

- Apps with private endpoints cannot be moved until those endpoints are removed and recreated afterwards.
- VNet integration must be removed before the move and configured again afterwards.
- Uploaded or imported TLS/SSL certificates need to be handled separately.

> **EXAM TIP**
> Move to another resource group or subscription → the app's region stays the same.
> Move to another region → separate relocation process.

## Common Pitfalls
- ACI runs containers but does not provide orchestration like Kubernetes.
- Planning a multi-container ACI group for Windows containers; multi-container groups are Linux only.
- CPU- or memory-based Container Apps scaling cannot scale to zero.
- Apps in the same App Service plan share compute; scaling the plan affects all of them.
- Slot-specific settings stay with their slot during a swap.
- Deployment slots are not available on every App Service pricing tier.
- VNet integration supports outbound access from App Service; a private endpoint provides private inbound access.
- Custom DNS mapping and TLS certificate binding solve different parts of HTTPS setup.

## Quick Selection
- Private container image storage → Azure Container Registry
- Simple container execution or short-lived job → Azure Container Instances
- Containerised API/microservices needing managed scaling or event-driven behaviour → Azure Container Apps
- Managed web app or API → App Service
- Workload requiring OS-level control → Azure VM

For broader cross-service decision trees, see [Note 14](14-decision-trees.md).
