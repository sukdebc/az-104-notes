# Decision Trees

Governance • Identity • Storage • Compute • Networking • Monitoring • Backup • Service Selection

Use these decision trees as a quick way to narrow down the service or setting in a scenario. Start with the requirement, then check the constraints that could rule an option out.

---

## Governance Controls
```text
What control is required?
│
├── Who can perform the action?
│   └── Azure RBAC
│
├── What configurations are allowed?
│   └── Azure Policy
│
└── Prevent deletion / modification?
    └── Resource lock
```

## Entra Group Choice
**Documentation:**
https://learn.microsoft.com/entra/fundamentals/concept-learn-about-groups

```text
What is the group for?
│
├── Azure RBAC, Conditional Access, devices, or nesting other groups
│   └── Security group
│
├── Teams / SharePoint / shared mailbox / guest collaboration
│   └── Microsoft 365 group (users only, no nesting)
│
├── Email only
│   └── Distribution group (Exchange admin center)
│
├── Access + email
│   └── Mail-enabled security group (Exchange admin center)
│
├── Assign a Microsoft Entra role to the group
│   └── NEW role-assignable group (assigned membership, no nested groups, P1)
│
└── Membership from attributes
    └── Dynamic group (P1; user or device rule, not both)
```

```text
Will nested members get it?
│
├── Azure RBAC / Conditional Access / SSPR scope → Yes
│
└── Group-based licence / enterprise app assignment → No (direct members only)
```

```text
Can I delete it?
│
├── Group has licences assigned → remove the licences first
├── Synced from on-premises → delete in AD
└── Otherwise → yes; users, M365 groups, cloud security groups and
                role-assignable groups are restorable for 30 days
```

## Azure Scope
**Documentation:**
https://learn.microsoft.com/azure/azure-resource-manager/management/overview

```text
How broad is the requirement?
│
├── Organisation-wide governance
│   └── Management group
│
├── Billing / quota / subscription boundary
│   └── Subscription
│
├── Shared lifecycle / application grouping
│   └── Resource group
│
└── Individual resource
    └── Resource
```

Settings applied at a higher scope can be inherited by lower scopes.

## Compute
```text
What compute model is required?
│
├── Full OS / infrastructure control
│   └── Azure VM
│
├── Web application without managing the OS
│   └── App Service
│
├── Simple or short-lived container
│   └── Azure Container Instances
│
├── Container app needing managed ingress, scaling, or revisions
│   └── Azure Container Apps
│
└── Kubernetes orchestration
    └── AKS
```

## App Service Scaling
```text
Need more CPU / memory per instance?
│
└── Scale up

Need more instances?
│
└── Scale out
```

Do not confuse scaling the **App Service plan** with scaling an individual application.

## Storage
```text
What data are you storing?
│
├── Object data
│   └── Blob Storage
│
├── SMB/NFS file share
│   └── Azure Files
│
├── Queue messages
│   └── Queue Storage
│
└── Key-value / NoSQL table data
    └── Table Storage
```

## Storage Access
```text
How should an application authenticate?
│
├── Azure identity available
│   └── Microsoft Entra ID / RBAC
│
├── Temporary delegated access
│   └── SAS
│
└── Application requires account-level secret
    └── Access key
```

## Storage Redundancy
```text
What failure must the data survive?
│
├── Local hardware failure
│   └── LRS
│
├── Zone failure in the primary region
│   └── ZRS
│
├── Regional failure + secondary region copy
│   └── GRS / GZRS
│
└── Need readable secondary during normal operation
    └── RA-GRS / RA-GZRS
```

## Networking
```text
What network boundary is required?
│
├── Private Azure network
│   └── VNet
│
├── Segment the VNet
│   └── Subnet
│
├── Connect two Azure VNets
│   └── VNet peering
│
└── Connect Azure to on-premises
    └── VPN Gateway / ExpressRoute
```

## Routing
```text
Need to change where traffic goes?
│
├── Standard Azure route is sufficient
│   └── System route
│
└── Need custom next hop
    └── Route table / UDR
```

Then ask which route applies. Prefer the most specific matching prefix.

## Network Security
```text
Need to allow / deny network traffic?
│
└── NSG
```

```text
Need rules based on application roles rather than individual IPs?
│
└── ASG + NSG
```

```text
Need secure RDP / SSH without public IP on the VM?
│
└── Azure Bastion
```

## Load Balancing
```text
What protocol / routing decision is required?
│
├── TCP / UDP distribution
│   └── Azure Load Balancer
│
└── HTTP / HTTPS-aware routing
    └── Application Gateway
```

Then ask:

```text
Need web application protection?
│
└── Application Gateway with WAF
```

## Private PaaS Access
```text
How should a PaaS service be reached?
│
├── Restrict access to a VNet/subnet
│   └── Service endpoint
│
└── Service must have a private IP in the VNet
    └── Private endpoint
```

If using a private endpoint, check DNS as part of the design.

## Monitoring
**Documentation:**
https://learn.microsoft.com/azure/azure-monitor/overview

```text
What are you trying to find out?
│
├── Numerical performance trend
│   └── Metrics
│
├── Detailed events / records
│   └── Logs / Log Analytics
│
├── Who changed an Azure resource?
│   └── Activity Log
│
├── Resource-specific operational logs
│   └── Diagnostic settings
│
└── Network connectivity / routing
    └── Network Watcher
```

## Alerts
```text
What should trigger the alert?
│
├── Numerical threshold
│   └── Metric alert
│
├── Log query result
│   └── Log search alert
│
└── Management event
    └── Activity Log alert
```

Then:

```text
What happens when it fires?
│
└── Action group
```

If monitoring should continue but notifications need to be suppressed temporarily, consider an **alert processing rule**.

## Recovery
```text
What are you recovering?
│
├── Data / deleted / corrupted information
│   └── Azure Backup / service-specific protection
│
└── Running workload after a major outage
    └── Azure Site Recovery
```

## Deployment Choice
```text
How should resources be deployed?
│
├── One-off / interactive administration
│   └── Azure portal / CLI / PowerShell
│
├── Repeatable infrastructure definition
│   └── ARM template / Bicep
│
└── Need an existing declarative template adjusted
    └── Modify ARM / Bicep
```

## Cost and Governance
```text
Need to control spending?
│
├── Threshold notification only
│   └── Budget + cost alert
│
├── Analyse spend
│   └── Cost Management
│
├── Identify optimisation recommendations
│   └── Azure Advisor
│
└── Automated response to a threshold
    └── Budget alert + action group / automation
```

Budgets alert; they do not cap spending by themselves.
