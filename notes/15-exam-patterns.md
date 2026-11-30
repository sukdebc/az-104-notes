# Exam Patterns

Scenario Analysis • Configuration Details • Service Limits • Prerequisites • Common Exam Traps • Troubleshooting

AZ-104 scenarios often combine topics. Use the [Decision Trees](14-decision-trees.md) to narrow down the service, then check the relevant topic note for configuration details.

The study guide sets out the main exam areas, but questions can draw on related Azure features too. For each service, understand the settings it needs, its limits and what happens when a dependency fails.

---

## Common Exam Traps

- Creating a custom RBAC role when a built-in role already meets the requirement.
- Using a `deny` policy when the requirement is visibility only; `audit` reports without blocking.
- Assuming every App Service setting moves with a deployment slot swap.
- Confusing Activity Log management events with resource logs, or an alert rule with its action group.
- Treating a budget threshold as a spending cap; it alerts but does not stop charges by itself.
- Assuming Site Recovery replaces backup when long-term recovery points are required.
- Assuming a UDR alone makes an NVA operational; forwarding and the return path must also work.
- Checking configured NSG or route rules but not the effective rules and routes at the NIC.
- Treating a private endpoint as private access without checking DNS resolution and service network controls.
- Assuming an option will work just because it is technically possible; check its scope, prerequisites and limitations against the scenario.
- Confusing a security group (resource access) with a Microsoft 365 group (collaboration), or assigned membership with dynamic membership.
- Nesting a Microsoft 365 group, or nesting anything into a Microsoft 365 group or a role-assignable group. Only security-in-security nesting is supported.
- Assuming nested members get group-based licences or app assignments. They get Azure RBAC and Conditional Access, but not licences or app access.
- Trying to make an existing group role-assignable, or to give it dynamic membership.
- Deleting a licensed group without removing its licences, or deleting a synced user or group in the cloud.
- Putting a custom security attribute on a group (only users and service principals support them), or assuming Global Administrator can read them by default.
- Treating a Load Balancer health probe as proof that the application is reachable on every port; the probe checks only its configured protocol, port, and (for HTTP/HTTPS) path.
- Troubleshooting a Load Balancer backend without checking the `AzureLoadBalancer` health-probe source in both subnet- and NIC-level NSGs.
- Assuming a stopped VM has released its vCPU quota; check whether it is **Stopped (deallocated)** or merely **Stopped (allocated)**.
- Assuming VNet peering is transitive, or checking only the two VNets in isolation when an existing peering relationship may introduce an overlapping address space.

## What to Check in a Scenario

When a question describes a solution, check the details that could make it fail:

| Check | Examples |
| --- | --- |
| Behaviour | What happens if a dependency or connection fails? |
| Prerequisites | Required resource, identity, permissions, network path or DNS setup |
| Limits | SKU, region, VM size, protocol, feature or quota restrictions |
| Configuration | Which setting needs changing? Is a restart or deallocation needed? |
| Scope | Does the setting apply at tenant, management group, subscription, resource group or resource level? |
| Lifecycle | What happens when a resource is moved, stopped, restored, failed over or deleted? |
| Troubleshooting | Which effective rules, routes, logs, metrics or probes would show the problem? |
| Numbers | CIDR ranges, quotas, capacity, percentages, retention periods and resource counts |

You will not need every item for every question. Look for the ones that affect the answer.

## Questions That Combine Topics

A question may start with a familiar service but include another requirement that changes the answer. For example:

- A private endpoint also needs the correct private DNS setup and service network configuration.
- A VM deployment can fail because of regional quota, an unavailable VM size, policy, permissions or networking, even if the template is valid.
- A backup or diagnostic destination may have region or resource-type restrictions.
- A load balancer can have a working frontend but unhealthy backends because of the probe, NSGs, the guest firewall or the application response.
- VNet peering may look valid between two VNets but still fail because an existing peer has an overlapping address space.

## Numbers and Configuration

Be comfortable working out or interpreting:

- CIDR address ranges and whether prefixes overlap.
- Remaining regional vCPU quota, including the difference between allocated and deallocated VMs.
- Copy-loop indexes, parameter constraints and resource counts in ARM templates or Bicep.
- Storage redundancy, access tiers, retention and early-deletion implications.
- Percentage-based or priority-based routing behaviour.
- Resource limits and SKU compatibility when the question gives you the relevant values.

Do not learn a number without its context. Check which SKU or region it applies to, and whether it is a hard limit, a default or a setting you can change.

## Comparisons Worth Knowing

When two options look similar, be clear about what each one actually does:

- DNS response selection vs proxying or forwarding application traffic.
- Layer 4 vs Layer 7 load balancing.
- Checking connectivity vs diagnosing a network flow vs capturing packets.
- Backup recovery points vs replicated workloads for disaster recovery.
- Service endpoints vs private endpoints.
- Identity-based access vs keys or SAS vs network restrictions.
- A policy that audits configuration vs one that denies deployment vs a lock that protects an existing resource from deletion or modification.

Use the topic notes for the details. A keyword in the question is not enough if there are other constraints to consider.

## Before Choosing an Answer

```text
What is the question asking me to do?
        ↓
What constraints or dependencies are mentioned?
        ↓
Are there any scope, permission, SKU or lifecycle limits?
        ↓
What happens to existing resources or traffic?
        ↓
Which option meets all the requirements?
        ↓
Is there a simpler way to do it?
```

The best answer is usually the simplest Azure option that meets all the requirements. Extra features do not make an answer better if the scenario does not need them.

## Using Practice Questions

Use practice questions to find gaps in your understanding, rather than memorising the answers.

For a question you get wrong or are unsure about:

1. Work out which AZ-104 topic it relates to.
2. Identify the detail that decided the answer.
3. Check that detail in current Microsoft documentation.
4. Add it to the relevant topic note if it is worth remembering.
5. Add it here only if it is useful across more than one topic.

Third-party practice questions can be out of date or rely on a particular SKU, region or product version. Check the explanation against Microsoft documentation before treating it as correct.
