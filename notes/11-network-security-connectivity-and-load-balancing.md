# Network Security, Connectivity and Load Balancing

---

NSGs • ASGs • Azure Bastion • Azure Load Balancer • Application Gateway • Azure DNS • VPN Gateway • ExpressRoute • Network Security Decisions

Break the scenario into three questions: **who can connect, how they connect, and how traffic is distributed**. NSGs filter network traffic, Bastion provides secure administrative access, and load-balancing services distribute application traffic.

## Network Security Groups
**Documentation:**

https://learn.microsoft.com/azure/virtual-network/network-security-groups-overview

A **Network Security Group (NSG)** contains inbound and outbound security rules that allow or deny network traffic.

An NSG can be associated with:

- A subnet
- A network interface (NIC)

Rules can filter traffic using values such as:

- Source
- Destination
- Port
- Protocol
- Direction
- Priority
- Access

Lower priority numbers are evaluated first.

For example:

```text
Priority 100 → Allow HTTPS
Priority 200 → Deny Internet
```

The allow rule is evaluated before the broader deny rule.

NSGs are stateful. If an outbound connection is allowed, the return traffic is automatically allowed for that established flow.

### NSG Association
Applying an NSG to a subnet provides a broad policy for resources in that subnet.

Applying an NSG to a NIC allows more specific control for an individual VM network interface.

Both subnet-level and NIC-level NSGs can affect traffic.

Do not assume that adding an allow rule to one NSG is enough. The effective rules are the result of the applicable security configuration.

**Evaluation order when both a subnet NSG and a NIC NSG apply:**

```text
Inbound:   Internet → [subnet NSG] → [NIC NSG] → VM
Outbound:  VM → [NIC NSG] → [subnet NSG] → destination
```

- **Both** NSGs must allow the flow. A deny, or the default `DenyAllInBound`, in either one blocks it.
- Inside one NSG, rules are processed by **priority (100–4096, lowest first)**, and processing **stops at the first match**.
- Example: the subnet NSG allows RDP from the Internet, but the NIC NSG has only default rules → RDP is **blocked** by the NIC NSG's `DenyAllInBound`.
- Traffic **between VMs in the same subnet** still passes through the NSGs (the default `AllowVNetInBound` normally allows it).
- An NSG must be in the **same region and subscription** as the VNet/NIC it's associated with. A subnet or NIC can have **one** NSG. One NSG can be associated with many subnets and NICs.
- Changes apply to new connections. Existing flows can carry on until they end.

### Default NSG Rules and Service Tags
**Documentation:**

https://learn.microsoft.com/azure/virtual-network/network-security-groups-overview

Every NSG includes default rules that cannot be deleted. Custom rules with priorities from 100 to 4096 can take precedence because lower priority numbers are evaluated first.

| Rule | Priority | Direction | Effect |
| --- | ---: | --- | --- |
| `AllowVNetInBound` | 65000 | Inbound | Allows traffic from the `VirtualNetwork` service tag |
| `AllowAzureLoadBalancerInBound` | 65001 | Inbound | Allows traffic from the `AzureLoadBalancer` service tag, including platform load-balancer probes |
| `DenyAllInBound` | 65500 | Inbound | Denies all other inbound traffic |
| `AllowVnetOutBound` | 65000 | Outbound | Allows traffic to the `VirtualNetwork` service tag |
| `AllowInternetOutBound` | 65001 | Outbound | Allows traffic to the `Internet` service tag |
| `DenyAllOutBound` | 65500 | Outbound | Denies all other outbound traffic |

The default inbound rules do **not** allow unsolicited inbound internet traffic. Add a more specific allow rule when a workload must accept traffic, and ensure any subnet-level and NIC-level NSGs both allow it.

**Service tags documentation:**
https://learn.microsoft.com/azure/virtual-network/service-tags-overview

A **service tag** is a Microsoft-maintained group of IP address prefixes for an Azure service or traffic category. Use service tags in NSG rules, and in UDRs where supported, instead of maintaining changing IP ranges manually.

Common examples:

- `VirtualNetwork` — prefixes Azure considers part of the virtual network, including connected networks as defined by Azure.
- `AzureLoadBalancer` — Azure platform load-balancer health probes.
- `Internet` — public internet address space.
- `Storage` or a regional tag such as `Storage.WestEurope` — Azure Storage address prefixes, optionally narrowed to a region.

Service tags simplify network rules; they are not identities and do not replace application authentication.

## Application Security Groups
**Documentation:**

https://learn.microsoft.com/azure/virtual-network/application-security-groups

**Application Security Groups (ASGs)** let you group network interfaces according to application roles rather than managing individual IP addresses in NSG rules.

For example:

```text
ASG-Web
  ↓
ASG-App
  ↓
ASG-DB
```

An NSG rule can then express:

```text
ASG-Web → ASG-App : TCP 443
ASG-App → ASG-DB  : TCP 1433
```

This makes the rule easier to understand and maintain when VM IP addresses change.

ASGs do not provide security by themselves. They are used as source or destination references in NSG rules.

ASG constraints:

- All NICs in an ASG must be in the **same virtual network**. A rule that uses ASGs as both source and destination needs them in the same VNet.
- A NIC can belong to several ASGs. ASGs can't be used in UDRs or as service endpoints.
- ASGs are regional resources in a resource group, and are assigned on the NIC's IP configuration.

## Effective Security Rules
**Documentation:**

https://learn.microsoft.com/azure/virtual-network/diagnose-network-traffic-filter-problem

When troubleshooting access, inspect the **effective security rules** for the network interface.

This shows the rules actually applied to the NIC, including rules from relevant NSGs.

A useful sequence is:

```text
Configured NSGs
      ↓
Subnet + NIC associations
      ↓
Effective security rules
      ↓
Allowed / denied traffic
```

If a connection is unexpectedly blocked, check both inbound and outbound directions.

## Azure Bastion
**Documentation:**

https://learn.microsoft.com/azure/bastion/bastion-overview

Azure Bastion provides secure RDP and SSH access to VMs through the Azure portal without requiring a public IP on the target VM.

Typical flow:

```text
Administrator
     ↓
Azure Portal
     ↓
Azure Bastion
     ↓
Private IP of VM
```

Bastion is deployed into the VNet and connects to target VMs over their private IP addresses.

For Bastion deployments other than the Developer offering, create a dedicated subnet named exactly **`AzureBastionSubnet`**. It must be **`/26` or larger** and must not contain other resources. A subnet with a different name or a `/27` prefix can cause deployment to fail.

This removes the need to expose RDP (`3389`) or SSH (`22`) directly to the internet.

Bastion is an access service, not a replacement for NSGs. The VM and network still need appropriate security controls.


### Bastion SKU selection
**Documentation:**

https://learn.microsoft.com/azure/bastion/bastion-sku-comparison

| Feature | Developer | Basic | Standard | Premium |
| --- | --- | --- | --- | --- |
| Dedicated Bastion deployment / AzureBastionSubnet | No | Yes | Yes | Yes |
| Connect to VMs in peered VNets | No | Yes | Yes | Yes |
| RDP to Linux / SSH to Windows | No | No | Yes | Yes |
| Native client / IP-based connection / shareable links / custom ports | No | No | Yes | Yes |
| Session recording | No | No | No | Yes |
| Private-only deployment | No | No | No | Yes |

Developer is a free, lightweight option without a dedicated Bastion deployment and has limited connectivity. SKU upgrades are supported; downgrading requires deleting and recreating the Bastion deployment. Check the current SKU comparison for the full feature matrix.

## Azure Load Balancer
**Documentation:**

https://learn.microsoft.com/azure/load-balancer/load-balancer-overview

Azure Load Balancer provides **Layer 4** load balancing for TCP and UDP traffic.

It can provide:

- Public load balancing
- Internal load balancing
- Health probes
- Distribution of traffic across backend instances

The basic model is:

```text
Clients
   ↓
Load Balancer
   ↓
Backend pool
├── VM
├── VM
└── VM
```

Building blocks:

| Component | Purpose |
| --- | --- |
| **Frontend IP** | Public IP (public LB) or private IP from a subnet (internal LB) |
| **Backend pool** | NICs or IP addresses, **all in a single VNet** (VMs or scale sets) |
| **Health probe** | TCP, HTTP or HTTPS (Standard), on a port and, for HTTP(S), a path. A probe needs a 200 response |
| **Load-balancing rule** | Frontend IP and port → backend pool and port, plus the probe to use |
| **Inbound NAT rule** | Frontend port → **one specific backend VM** and port, for example, port 50001 → VM1:3389. An inbound NAT rule can also map a port range across a scale set |
| **Outbound rule** | Explicit SNAT for backend instances to reach the internet (public Standard LB only) |

A **health probe** determines whether a backend instance is available to receive traffic.

If a backend fails its probe, Load Balancer stops sending new traffic to that instance.

Use Load Balancer when the requirement is primarily TCP/UDP distribution rather than HTTP-aware routing.

### Load Balancer troubleshooting

**Documentation:**
https://learn.microsoft.com/azure/load-balancer/load-balancer-manage-health-status

When clients cannot reach a backend, check the traffic path in this order:

1. **Frontend and rule** — confirm the frontend IP, protocol, frontend port, backend port, and backend pool are correct.
2. **Backend pool** — confirm the expected NICs or IP addresses are actually members and the VMs are running.
3. **Health probe** — confirm the protocol, port, and (for HTTP/HTTPS) request path match what the application is serving.
4. **NSG and guest firewall** — allow health-probe traffic. The probe source is `168.63.129.16`; the `AzureLoadBalancer` service tag can be used in an inbound NSG rule. Check both subnet- and NIC-level NSGs and the OS firewall.
5. **Application listener** — confirm the application is running and listening on the expected interface and port. An HTTP probe must receive a successful response from its configured path.
6. **Routing and return path** — check effective routes and any NVA or firewall that could block or redirect traffic.

A backend shown as **Unhealthy/Down** usually points first to a probe, NSG, firewall, or application-listener problem. If the probe is healthy but clients still cannot connect, inspect the load-balancing rule, frontend, NSG rules for client traffic, and routing separately. A healthy probe does not prove that every application port is reachable.

### SKU, Session Persistence, and HA Ports
**Documentation:**

https://learn.microsoft.com/azure/load-balancer/load-balancer-standard-overview

Use **Standard Load Balancer** for new designs. Basic Load Balancer was retired on 30 September 2025. Standard is secure by default, so NSGs must explicitly allow the required traffic.

By default, distribution uses a hash of the connection's five-tuple (source IP/port, destination IP/port, and protocol). Configure **session persistence** when clients need successive connections to be directed to the same backend based on source IP; persistence reduces distribution flexibility and is not the same as application session storage.

**HA ports** are available on an internal Standard Load Balancer. Setting frontend and backend ports to `0` with protocol `All` distributes all TCP and UDP flows across backend instances. This is useful for network virtual appliances such as firewalls, not the usual choice for a web app with specific ports.

### Outbound Connectivity, SNAT, and NAT Gateway
**Documentation:**

https://learn.microsoft.com/azure/load-balancer/load-balancer-outbound-connections
https://learn.microsoft.com/azure/virtual-network/nat-gateway/nat-overview

A public Load Balancer can provide outbound connectivity for backend instances. An **outbound rule** explicitly configures source network address translation (**SNAT**) so instances use the Load Balancer's public frontend IP when connecting out. Insufficient SNAT ports can cause intermittent outbound connection failures.

**NAT Gateway** is a subnet-level option for predictable, scalable outbound internet connectivity. It does not provide inbound connectivity. Choose NAT Gateway when the requirement is dedicated outbound SNAT rather than inbound load balancing.

For new VNets created with API versions released after **31 March 2026**, subnets default to private (`defaultOutboundAccess=false`). Existing VNets are unchanged. A VM in a private subnet needs an explicit outbound method such as NAT Gateway, Load Balancer outbound rules, or an instance-level public IP. The portal already defaults to private subnets; older API versions can retain the earlier behaviour.

## Application Gateway
**Documentation:**

https://learn.microsoft.com/azure/application-gateway/overview

Azure Application Gateway is a **Layer 7** web traffic load balancer.

It can make routing decisions based on HTTP request information such as:

- Host name
- URL path

For example:

```text
example.com/api/*
        ↓
     Backend API

example.com/images/*
        ↓
   Image backend
```

Application Gateway can also provide TLS termination and supports Web Application Firewall (WAF) capabilities on supported tiers.

Use it when the application needs HTTP-aware routing or web application protection.

## Load Balancer vs Application Gateway
| Requirement | Load Balancer | Application Gateway |
| --- | --- | --- |
| OSI layer | Layer 4 | Layer 7 |
| TCP | Yes | Limited to supported scenarios |
| UDP | Yes | No |
| HTTP/HTTPS routing | Basic transport distribution | Yes |
| URL path routing | No | Yes |
| Host-based routing | No | Yes |
| Web Application Firewall | No | Yes |
| Internal load balancing | Yes | Yes |
| Public load balancing | Yes | Yes |

The key question is:

> **Does the routing decision need to understand the HTTP request?**

If no, Load Balancer may be the simpler choice.

If yes, Application Gateway is the natural fit.

## Azure DNS
**Documentation:**

https://learn.microsoft.com/azure/dns/dns-overview

Azure DNS hosts DNS domains and provides DNS name resolution using Azure's DNS infrastructure.

An Azure DNS zone contains DNS records for a domain.

Common record types include:

- **A** → IPv4 address
- **AAAA** → IPv6 address
- **CNAME** → alias to another hostname
- **MX** → mail server
- **TXT** → text information

For example:

```text
www.example.com
       ↓
      A record
       ↓
    Public IP
```

**Alias record sets** point a record at an **Azure resource** instead of a fixed value: a public IP address, a Traffic Manager profile, an Azure Front Door or CDN endpoint, or another record set in the same zone. The record follows the resource. If the IP changes the record updates, and if the resource is deleted the record returns nothing rather than a stale address. Alias records are the supported way to point the **zone apex** (`contoso.com`) at an Azure resource, because a normal CNAME isn't allowed at the apex. They support A, AAAA and CNAME types.

Other record points:

- Each record set has a **TTL**, and changes are visible after cached entries expire.
- An Azure DNS zone has **four name servers** (`ns1-0x.azure-dns.com/.net/.org/.info`). Use all four at the registrar.
- **Child zone delegation:** to delegate `dev.contoso.com`, create that zone and add an **NS record set** named `dev` in the parent zone `contoso.com`, pointing to the child zone's name servers.
- Azure DNS doesn't register domains. Buy them from a registrar or through App Service Domains.
- Protect important zones with a CanNotDelete lock, and grant **DNS Zone Contributor** to people who manage records only.

Azure DNS is authoritative DNS hosting. It does not automatically make an application reachable from the internet; the application still needs the appropriate public endpoint and network configuration.

## DNS Delegation
**Documentation:**

https://learn.microsoft.com/azure/dns/dns-domain-delegation

Creating an Azure DNS zone does not automatically make it authoritative for the public domain.

The domain's registrar must delegate the domain to the Azure DNS name servers.

The basic relationship is:

```text
Domain registrar
       ↓
Azure DNS name servers
       ↓
DNS zone
       ↓
Records
```

If delegation is missing, the records in the Azure DNS zone may not be used for public name resolution.

## Hybrid Connectivity

### VPN Gateway

**Documentation:**

https://learn.microsoft.com/azure/vpn-gateway/vpn-gateway-about-vpngateways

**SKU reference:** https://learn.microsoft.com/azure/vpn-gateway/about-gateway-skus

Azure VPN Gateway provides encrypted connectivity between Azure virtual networks and other networks over the internet.

Common VPN scenarios:

| Scenario | Connectivity |
| --- | --- |
| Azure VNet to on-premises network | Site-to-site VPN |
| Individual remote device to Azure | Point-to-site VPN |
| One Azure VNet to another through VPN gateways | VNet-to-VNet VPN |

A VPN gateway is deployed into a dedicated subnet named exactly **`GatewaySubnet`**. Use `/27` or larger and do not associate an NSG with it. Without a subnet of that name, gateway creation fails.

Configuration points:

- VPN Gateway uses a public IP address for internet-based VPN connectivity.
- Route-based VPN is the recommended choice for most modern VPN scenarios.
- Gateway SKU determines supported throughput, connections, and capabilities. For new deployments, prefer a current AZ-capable SKU where available; Microsoft is consolidating non-AZ SKUs. Basic is limited (no BGP, RADIUS or IPv6, and it must be configured through PowerShell or CLI); it is not recommended for production.
- Active-active configuration can provide additional gateway availability.
- BGP can be used for dynamic route exchange where supported.


**Site-to-site VPN resources and sequence:**

1. Create `GatewaySubnet` in the VNet.
2. Create the **Virtual network gateway** (VPN type).
3. Create a **Local network gateway** to represent the on-premises VPN device: its public IP address and on-premises address prefixes (or BGP settings).
4. Create a **Connection** resource linking the virtual network gateway to the local network gateway; configure the shared key on both sides.

The local network gateway represents the remote/on-premises network. It is not the VPN gateway deployed in Azure.

### VPN Gateway vs ExpressRoute

| Requirement | VPN Gateway | ExpressRoute |
| --- | --- | --- |
| Connectivity over public internet | Yes, encrypted tunnel | No |
| Private dedicated connectivity | No | Yes |
| Site-to-site connectivity | Yes | Yes |
| Point-to-site remote access | Yes | No |
| Typical use | Hybrid connectivity over the internet | Private enterprise connectivity |

Use VPN Gateway when encrypted connectivity over the internet meets the requirement.

Use ExpressRoute when the requirement is private connectivity through a connectivity provider, with predictable performance and without traversing the public internet.

For the peering vs hybrid connectivity choice, see [Connecting VNets](10-virtual-networking-and-routing.md#connecting-vnets). If a design uses a hub VNet, gateway transit and the relevant peering settings must be configured where required.

## Numbers Worth Knowing

| Item | Value |
| --- | --- |
| NSG custom rule priority | 100–4096 (lower = first) |
| Default rule priorities | 65000, 65001, 65500 |
| NSGs per subnet / per NIC | 1 |
| `AzureBastionSubnet` minimum | /26 |
| `GatewaySubnet` recommended | /27 or larger |
| Load balancer health probe source | 168.63.129.16 (`AzureLoadBalancer` tag) |
| Azure DNS name servers per zone | 4 |

## Common Pitfalls
- Getting the NSG order wrong: inbound is subnet then NIC; outbound is NIC then subnet. Both must allow.
- Placing NICs from different VNets in one ASG.
- Using a load-balancing rule when only one VM should receive the traffic; use an inbound NAT rule.
- Using a CNAME at the zone apex instead of an alias record.
- Treating `AllowVNetInBound` as permission for internet traffic; unmatched inbound traffic is denied by `DenyAllInBound`.
- Forgetting that both subnet- and NIC-level NSGs can affect the effective rules, or troubleshooting only the configured rules instead of **effective security rules**.
- Treating ASGs as security controls on their own; they are grouping references used by NSG rules.
- Deploying Bastion with the wrong subnet name or size. Use `AzureBastionSubnet` with `/26` or larger, except for the Developer offering.
- Deploying a VPN gateway without a subnet named exactly `GatewaySubnet`, or associating an NSG with that subnet.
- Choosing Basic Load Balancer for a new deployment; use Standard.
- Assuming a public Load Balancer automatically provides reliable outbound connectivity; configure an explicit outbound method and account for SNAT.
- Choosing Load Balancer for URL-path/host-based routing, or Application Gateway when simple TCP/UDP distribution is all that is required.
- Assuming a running backend VM is automatically eligible for traffic; health probes determine backend health.
- Confusing Azure DNS hosting with domain registration, or assuming a DNS record alone makes an application reachable.

## Quick Selection
- Filter traffic by source, destination, port, and protocol → **NSG**
- Reference workload roles instead of fixed IPs in NSG rules → **ASG**
- Provide RDP/SSH access without exposing VM management ports publicly → **Azure Bastion**
- Distribute TCP/UDP traffic → **Standard Load Balancer**
- Route HTTP(S) by host or URL path, or apply WAF → **Application Gateway**
- Host authoritative DNS records → **Azure DNS**

For DNS-related issues, distinguish name resolution from reachability: DNS resolves a name to an endpoint; network rules, routes, gateways, and application controls determine whether the endpoint can be reached.

When troubleshooting load balancing, follow the request from the frontend to the backend. Checking only the VM can miss a problem with the probe, rule, or frontend configuration:

```text
Client
  ↓
Frontend IP / listener
  ↓
Load-balancing rule
  ↓
Health probe
  ↓
Backend pool
  ↓
NSG / application firewall
  ↓
Application
```
