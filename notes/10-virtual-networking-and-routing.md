# Virtual Networking and Routing

---

Virtual Networks • Subnets • IP Addresses • Peering • Route Tables • User-Defined Routes • Network Connectivity

Start with the traffic flow: which resources need to communicate, and what path should that traffic take? That will guide the address space, subnet layout, routing and connectivity choices.

## Virtual Networks and Subnets
**Documentation:**
https://learn.microsoft.com/azure/virtual-network/virtual-networks-overview

An Azure virtual network (VNet) provides private network connectivity for Azure resources.

A VNet has an address space, which is divided into one or more subnets.

```text
VNet: 10.0.0.0/16
│
├── Web subnet     10.0.1.0/24
├── App subnet     10.0.2.0/24
└── Data subnet    10.0.3.0/24
```

A subnet is a logical network segment within the VNet. Resources such as VMs and network interfaces are attached to subnets.

A VNet belongs to one Azure region. To connect networks in different regions, use global VNet peering.

Avoid overlapping address spaces when VNets need to communicate with each other or with on-premises networks.

## IP Addresses
**Documentation:**
https://learn.microsoft.com/azure/virtual-network/ip-services/public-ip-addresses

Azure resources use **private IP addresses** for communication within connected networks and **public IP addresses** when internet-facing connectivity is required.

### Private IP Addresses and Subnets
Private IP addresses are allocated from the subnet address space. Azure reserves **the first four and the last address in every IPv4 subnet** (five addresses total) for its own use, so they cannot be assigned to resources.

For example, in `10.0.1.0/24`, the reserved addresses are `10.0.1.0` through `10.0.1.3` and `10.0.1.255`. A `/29` subnet therefore has only three usable IPv4 addresses, not eight.

### Public IP Addresses
A public IP address is a separate Azure resource that can be associated with supported resources such as VM network interfaces, load balancers, and gateways.

| Decision | What to know |
| --- | --- |
| **SKU** | Use **Standard** for new designs. Basic public IPs were retired on **30 September 2025**. |
| **Allocation** | Standard public IPs use **static** allocation. A static address stays assigned until the public IP resource is deleted. |
| **Dynamic allocation** | Was available with Basic IPv4. The address could change after a VM was stopped/deallocated and started again. Do not plan new designs around Basic. |
| **Availability zones** | In regions with availability zones, Standard IPs are zone-redundant by default; zonal is an explicit choice that ties the IP to one zone. The zone setting cannot be changed after creation. |
| **Security** | Standard public IPs are secure by default: inbound traffic must be explicitly allowed, typically using NSG rules. A public IP alone does not open a port. |

Choose a static Standard public IP when a stable address is needed for DNS records, firewall allowlists, or partner integrations. Do not assign a public IP to a resource that only needs private connectivity inside the VNet.

> **EXAM TIP**
> Standard public IP → static allocation, secure by default.
> Basic public IP → retired; treat it as a legacy scenario.

Service tags, which replace hard-coded Azure IP ranges in NSG rules and UDRs, are covered with NSG rules in [Note 11](11-network-security-connectivity-and-load-balancing.md#default-nsg-rules-and-service-tags).

## Virtual Network Peering
**Documentation:**
https://learn.microsoft.com/azure/virtual-network/virtual-network-peering-overview

VNet peering connects two VNets so resources can communicate using private IP addresses over the Azure backbone.

Peering can be:

- **Regional** → VNets in the same Azure region
- **Global** → VNets in different Azure regions

```text
VNet A
  │
  └──── Peering ──── VNet B
```

Peering does not merge the two VNets. Each VNet keeps its own address space and configuration.

The address spaces must not overlap. Check more than the two VNets in the proposed peering: Azure can reject a peering when the new VNet's address space overlaps the address space of a VNet that the other side is already peered with. This is why checking only the two proposed VNets can miss a conflict in an existing topology. See [Troubleshoot overlapping address spaces in peered VNets](https://learn.microsoft.com/azure/virtual-network/virtual-network-troubleshoot-peering-issues#troubleshoot-overlapping-address-spaces-in-peered-virtual-networks).

### Peering Is Not Transitive
If:

```text
VNet A ←→ VNet B ←→ VNet C
```

VNet A cannot automatically communicate with VNet C through VNet B.

A separate peering connection is required, unless another routing architecture is introduced.

This is a common exam trap.


### Hub-and-spoke peering settings

Peering is not transitive by itself. To route spoke traffic through a hub, configure the relevant settings on both sides:

| Design | Required settings |
| --- | --- |
| Hub NVA | Add UDRs on the spokes to send the relevant traffic to the NVA. On the destination spoke peering, allow forwarded traffic from the hub so traffic forwarded by the NVA can enter the spoke. Enable IP forwarding on the NVA NIC and in its guest OS. |
| Hub VPN gateway | On the hub peering, enable **Allow gateway in the hub to forward traffic to the peered virtual network** (gateway transit). On each spoke peering, enable **Use the remote gateway**. A spoke using the remote gateway cannot also have its own gateway. |

`Use remote gateways` is enabled on the spoke peering and the spoke cannot have its own gateway when using the remote gateway. These peering options do not create UDRs or an NVA; configure routing separately.

Peering configuration requires the relevant network permissions on both VNets (for example, Network Contributor or the specific peering actions).

## Route Tables and User-Defined Routes
**Documentation:**
https://learn.microsoft.com/azure/virtual-network/virtual-networks-udr-overview

Azure automatically provides system routes for VNet traffic and other Azure networking paths.

A **route table** lets you define custom routes.

A custom route is commonly called a **user-defined route (UDR)**.

Example:

```text
Application subnet
       ↓
   UDR: 0.0.0.0/0
       ↓
Network Virtual Appliance
       ↓
    Internet
```

This can force traffic through a network virtual appliance (NVA) for inspection or other network functions.

A route table is associated with one or more subnets. It does not attach directly to an individual VM.

### Route Selection
**Documentation:**
https://learn.microsoft.com/azure/virtual-network/virtual-networks-udr-overview

Azure selects routes based primarily on the most specific matching address prefix.

For example:

```text
10.0.0.0/8
10.1.0.0/16
10.1.2.0/24
```

Traffic destined for `10.1.2.x` matches all three, but the `/24` route is the most specific.

When routes have the same address prefix, Azure prefers **UDR > BGP > system route**. Longest-prefix match is evaluated first. System routes for VNet, peering and service-endpoint traffic have special precedence over BGP routes, and a service-endpoint route cannot be overridden by a UDR.

The important exam habit is to look at the **destination prefix first**, then determine which route wins.


Common UDR next-hop types are **Virtual appliance**, **Virtual network gateway**, **Virtual network**, **Internet**, and **None** (`None` drops the traffic). Match the next hop to the scenario; `None` is useful when a route must blackhole a destination.

## Default Routes and Internet Traffic
A subnet normally has a system route for `0.0.0.0/0` that sends internet-bound traffic toward the Azure internet.

A UDR can override the default route when the design requires traffic to pass through another destination, such as an NVA.

For example:

```text
Without UDR:
VM → Internet

With 0.0.0.0/0 UDR:
VM → NVA → Internet
```

A forced-tunnelling design needs careful consideration of return traffic and connectivity to Azure platform services.

Do not assume adding a UDR automatically provides internet access through the NVA. The NVA itself must be configured to forward the traffic correctly.


For an NVA to forward traffic, enable **IP forwarding on the Azure network interface** and enable packet forwarding in the guest operating system. The Azure NIC setting is essential: without it, Azure drops packets whose destination IP is not assigned to that NIC.

## Service Endpoints and Private Endpoints
These are different ways to secure access to supported Azure PaaS services. Choose based on whether the service needs a private IP address in your VNet.

**Service endpoints documentation:**
https://learn.microsoft.com/azure/virtual-network/virtual-network-service-endpoints-overview

**Private Link documentation:**
https://learn.microsoft.com/azure/private-link/private-endpoint-overview

| Requirement | Service endpoint | Private endpoint |
| --- | --- | --- |
| Configure on a subnet | Yes | A private endpoint NIC is placed in a subnet |
| Give the service a private IP in your VNet | No | Yes |
| Restrict access to selected VNets/subnets | Yes, using the service's network rules | Yes, through private connectivity and service/network configuration |
| Normal service hostname resolves to private IP | No | Usually requires Private DNS configuration |
| Typical choice | Restrict supported PaaS access to selected subnets while retaining the service endpoint | Reach the service through a private IP and use Azure Private Link |

### Service Endpoints
A service endpoint enables a subnet to access a supported Azure service over the Azure backbone. Enable the endpoint on the subnet, then configure the target service's network rules to allow that subnet.

The service continues to use its **public endpoint**; it does **not** receive a private IP address in your VNet. A service endpoint also does not, by itself, turn off the service's public endpoint.

### Private Endpoints and Private DNS Zones
A private endpoint creates a network interface with a private IP address in your VNet and connects it to a supported Azure service through Private Link.

For clients to use the private endpoint transparently, the service's normal hostname must resolve to that private IP. Configure the appropriate **Private DNS zone** and link it to each VNet that needs to resolve names in that zone.

For example, Azure Blob Storage commonly uses the private DNS zone `privatelink.blob.core.windows.net`.

```text
Client in linked VNet
        ↓ DNS query
Private DNS zone
        ↓
Private endpoint IP
        ↓
Azure PaaS service
```

Key Private DNS zone decisions:

- **Virtual network link** — links a Private DNS zone to a VNet so resources using that VNet's DNS resolution can resolve records in the zone. Link every VNet whose clients need to resolve the private endpoint name.
- **Autoregistration** — when enabled on a supported VNet link, VM records are automatically registered in the zone. It is not required for Private Link endpoint records and should not be confused with the DNS zone group used to manage private endpoint records.
- **Private endpoint DNS zone group** — associates a private endpoint with its DNS zone configuration so records can be created and maintained for supported services.
- **Custom DNS** — if VMs use custom DNS servers, those servers must be configured to resolve or forward the relevant private zone correctly. Creating the private endpoint alone does not guarantee clients will resolve its private IP.

Private DNS zone limits that appear in questions:

- A VNet can be linked as a **registration** (auto-registration) VNet to **only one** private DNS zone. It can be linked for **resolution only** to many zones.
- A private DNS zone can have many registration VNets and many resolution VNets.
- Auto-registration creates **A records for VMs** (their private IPs) and removes them when the VM is deleted. Records for private endpoints come from the **DNS zone group**, not auto-registration.
- Private DNS zones are **global** resources: one zone can be linked to VNets in any region.
- On-premises clients can't query Azure-provided DNS (168.63.129.16) directly. Use **Azure DNS Private Resolver** (inbound endpoint) or a DNS forwarder VM in Azure, and conditional forwarders on-premises.

Without correct DNS configuration, a private endpoint can exist while clients continue to resolve the public service address. Network access, service firewall settings, and DNS must all align with the intended design.

For Storage-specific network controls, use this section as the main reference and see [Note 04](04-storage-accounts-and-access.md) for storage authentication and access decisions.

## DNS in Virtual Networks
**Documentation:**
https://learn.microsoft.com/azure/virtual-network/virtual-networks-name-resolution-for-vms-and-role-instances

Azure provides default name resolution for resources in a VNet. Configure custom DNS servers when the network needs its own DNS infrastructure, such as integration with on-premises DNS.

For general Azure DNS hosting, delegation, and public DNS records, see [Note 11](11-network-security-connectivity-and-load-balancing.md). This note focuses on VNet name resolution and Private DNS used with private endpoints.

### Azure VM DNS Resolution

**Documentation:**
https://learn.microsoft.com/azure/virtual-network/virtual-networks-name-resolution-for-vms-and-role-instances

Azure provides DNS name resolution for VMs in a virtual network.

By default, VMs use Azure-provided DNS to resolve names for resources in the VNet and supported public names.

You can configure custom DNS servers at VNet level when the workload needs its own DNS infrastructure.

Common scenarios:

| Requirement | DNS approach |
| --- | --- |
| Resolve Azure VM names in the VNet | Azure-provided DNS |
| Use an organisation's DNS servers | Custom DNS configuration |
| Resolve private endpoint names | Private DNS zone and correct VNet DNS configuration |
| Resolve on-premises names from Azure | Custom DNS and forwarding to on-premises DNS |
| Resolve Azure private names from on-premises | DNS forwarding through an appropriate hybrid DNS design |

Watch for:

- DNS configuration is separate from network connectivity.
- A VM can reach a destination IP but still fail to connect using its hostname if DNS resolution is incorrect.
- When changing VNet DNS server settings, VMs may need a DHCP lease refresh or restart before the new configuration is applied.
- Peered VNets do not automatically solve every private DNS resolution requirement. Check the Private DNS zone links and DNS forwarding design.

### DNS Troubleshooting

When a VM cannot resolve a hostname, check:

1. Which DNS servers the VM is configured to use.
2. Whether the DNS server is reachable.
3. Whether the required DNS record exists.
4. Whether the Private DNS zone is linked to the correct VNet.
5. Whether forwarding rules are configured for names hosted outside the VNet.

Do not troubleshoot a DNS problem by changing NSG rules unless there is evidence that DNS traffic is being blocked.

## Connecting VNets
**Documentation:**
https://learn.microsoft.com/azure/virtual-network/virtual-network-peering-overview

Use VNet peering when Azure VNets need direct private connectivity.

For hybrid connectivity to on-premises networks, Azure VPN Gateway or ExpressRoute provides the connectivity mechanism.

The choice is driven by where the networks are:

```text
Azure VNet ↔ Azure VNet
        → VNet Peering

Azure VNet ↔ On-premises
        → VPN Gateway / ExpressRoute
```

Peering is generally the simpler choice for direct VNet-to-VNet connectivity.

## Troubleshooting Connectivity
**Documentation:**
https://learn.microsoft.com/azure/network-watcher/network-watcher-monitoring-overview

When a resource cannot reach another resource, check the path rather than changing random network settings.

A useful sequence is:

```text
Source
  ↓
Subnet
  ↓
NSG / security rules
  ↓
Effective routes
  ↓
Next hop
  ↓
Destination
  ↓
Destination firewall / access rules
```

Azure Network Watcher provides tools for analysing connectivity and network behaviour.

**Effective routes** show the routes applied to a network interface.

**Effective security rules** show the combined NSG rules affecting a network interface.

Checking the effective routes and security rules is often more useful than looking only at the route table or NSG configuration.

## Numbers Worth Knowing

| Item | Value |
| --- | --- |
| Reserved IPs per subnet | 5 (first four and the last) |
| Usable IPs: /29, /28, /27, /26, /24 | 3, 11, 27, 59, 251 |
| Smallest subnet | /29 |
| Registration links per VNet | 1 private DNS zone |
| Azure-provided DNS / platform IP | 168.63.129.16 |

## Common Pitfalls
- Assuming a VNet spans regions; VNets are regional, and global peering connects VNets across regions.
- Assuming VNet peering is transitive or bypasses NSGs and routing constraints.
- Using overlapping address spaces when VNets need to communicate.
- Associating a route table with a VM instead of a subnet.
- Assuming a UDR alone makes an NVA forward traffic; forwarding and the return path must also work.
- Choosing a route by intuition instead of checking the most specific matching prefix and effective routes.
- Treating service endpoints and private endpoints as equivalent; only private endpoints provide a private IP in the VNet.
- Creating a private endpoint without validating DNS, service network rules, and effective security rules.

## Quick Selection
- **Azure network segmentation** → VNet and subnets; plan non-overlapping address spaces before deployment.
- **Azure VNet to Azure VNet** → VNet peering; use global peering across regions.
- **Azure VNet to on-premises** → VPN Gateway or ExpressRoute, based on connectivity requirements.
- **Traffic inspection or a custom next hop** → route table / UDR, plus a correctly configured NVA and return path.
- **Restrict supported PaaS access to selected subnets** → service endpoint and service-side network rules.
- **Private IP connectivity to supported PaaS** → private endpoint plus correct Private DNS resolution.
- **Connectivity troubleshooting** → inspect effective routes and effective security rules, not only configured resources.

For broader cross-service decision trees, see [Note 14](14-decision-trees.md).
