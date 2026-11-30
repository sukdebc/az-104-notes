# Azure Monitor and Alerts

Azure Monitor • Metrics • Logs • Log Analytics • Diagnostic Settings • Alerts • Action Groups • Insights • Application Insights

Azure Monitor brings together the telemetry used to understand Azure resources and applications. Keep **metrics, logs, activity data and alerts** separate: each answers a different question, and alerts turn selected conditions into an operational response.

---

## Azure Monitor
**Documentation:**
https://learn.microsoft.com/azure/azure-monitor/overview

Azure Monitor collects and analyses telemetry from Azure resources, applications, and infrastructure.

The main monitoring data types are:

| Data | Best for |
| --- | --- |
| Metrics | Numerical measurements and performance trends |
| Activity Log | Subscription-level management operations and events |
| Resource logs | Detailed service-specific operations |
| Application telemetry | Application performance and behaviour |

Azure Monitor is the overall monitoring platform, not a single place where all telemetry is stored.

```text
Azure resources
      ↓
Metrics / Activity Log / Resource Logs / Application telemetry
      ↓
Azure Monitor
      ↓
Metrics Explorer / Log Analytics / Insights / Alerts
```

## Metrics
**Documentation:**
https://learn.microsoft.com/azure/azure-monitor/essentials/metrics-getting-started

Metrics are numerical measurements collected at regular intervals.

Examples include:

- VM CPU percentage
- Storage account capacity
- Network traffic
- Request counts
- Availability measurements

Metrics are useful when the question is:

> "How is the resource performing over time?"

Use Metrics Explorer to examine trends, compare resources, and investigate performance.

Platform metrics are collected automatically for supported Azure resources. You do not normally need a diagnostic setting just to view a resource's platform metrics.

## Logs and Log Analytics
**Documentation:**
https://learn.microsoft.com/azure/azure-monitor/logs/log-analytics-overview

Logs provide detailed records that can be queried and analysed.

**Log Analytics** is the Azure Monitor tool used to query data stored in Azure Monitor Logs. It uses **Kusto Query Language (KQL)** for advanced log queries.

Use Log Analytics when the question is:

> "What happened, and can I find the specific events or records that explain it?"

For example:

```text
Metrics
→ CPU increased to 95%

Logs
→ Which process, request, or event caused the problem?
```

Metrics are usually better for trends and thresholds. Logs are better when you need detailed event information and filtering.

## Activity Log
**Documentation:**
https://learn.microsoft.com/azure/azure-monitor/platform/activity-log

The **Activity Log** records subscription-level management events such as resource creation, modification, and deletion.

Examples:

- A VM was started
- A storage account was deleted
- A resource configuration was changed
- A deployment failed

Activity Log data is collected automatically.

It is different from resource logs:

| Activity Log | Resource Logs |
| --- | --- |
| Subscription-level events | Resource-specific operations |
| Management-plane activity | Detailed service/resource activity |
| Collected automatically | Must be configured for collection |
| Useful for who changed what | Useful for what happened inside the service |

Activity Log entries are retained by Azure for 90 days by default. Use diagnostic settings to export them when longer retention or additional analysis is required.

## Diagnostic Settings
**Documentation:**
https://learn.microsoft.com/azure/azure-monitor/platform/diagnostic-settings

Diagnostic settings control which resource logs and supported metrics are sent to monitoring destinations.

Common destinations include:

- Log Analytics workspace
- Azure Storage account
- Azure Event Hubs

The important distinction is:

```text
Resource logs
     ↓
Diagnostic setting
     ↓
Destination
```

Resource logs are not collected by default. A diagnostic setting must be created to route them to a destination.

A diagnostic setting belongs to a specific resource. The available log categories depend on the resource type.

Use Log Analytics when the primary requirement is querying and analysing the logs. Use Storage when long-term storage/archive is the requirement. Use Event Hubs when logs need to be streamed to another system.

## Log Analytics Workspace
**Documentation:**
https://learn.microsoft.com/azure/azure-monitor/logs/log-analytics-workspace-overview

A Log Analytics workspace is a central location for Azure Monitor Logs.

Use a workspace when logs from multiple resources need to be queried together.

```text
VM logs ───────┐
Storage logs ──┼──→ Log Analytics workspace
App logs ──────┘             ↓
                            KQL
```

Workspace design involves a trade-off between centralisation and isolation.

A central workspace makes cross-resource queries and operational management easier. Separate workspaces can provide stronger boundaries for different environments, teams, regions, or retention requirements.

Do not create a separate workspace for every resource without a reason. Workspace design is an operational and governance decision.

Retention and access:

- Default **interactive (analytics) retention is 30 days**, adjustable up to 2 years per workspace or table. **Long-term retention** can keep data for up to **12 years** at lower cost. Data in long-term retention is queried with search jobs or restore, not ordinary queries.
- Access is controlled by **workspace-context** permissions (a role on the workspace) or **resource-context** permissions (a role on the resource, which shows only that resource's logs). The workspace **access control mode** decides which applies.
- Common roles: **Log Analytics Reader** (query) and **Log Analytics Contributor** (also configure). **Monitoring Reader** and **Monitoring Contributor** cover alerts, metrics and diagnostic settings.

## Azure Monitor Alerts
**Documentation:**
https://learn.microsoft.com/azure/azure-monitor/alerts/alerts-overview

An alert rule monitors a signal and fires when its condition is met.

Common alert types include:

- Metric alerts
- Log search alerts
- Activity log alerts

Examples:

```text
CPU > 80%
     ↓
Metric alert

Failed deployment
     ↓
Activity Log alert

More than 10 failed requests in 5 minutes
     ↓
Log alert
```

Parts of an alert rule:

| Part | Detail |
| --- | --- |
| Scope | The resources monitored. One metric alert rule can cover many VMs in a region and subscription |
| Condition | Signal + logic: **static** threshold, or **dynamic thresholds** that learn normal behaviour, including daily and weekly patterns |
| Aggregation and evaluation | for example, *Average over the last 5 minutes, checked every 1 minute* (metric). Log search alerts run a query on a schedule, for example, every 5 minutes |
| Severity | **0 Critical, 1 Error, 2 Warning, 3 Informational, 4 Verbose** |
| Actions | One or more **action groups** |
| State | Metric alerts are **stateful** by default (they resolve themselves when the condition clears). Log alerts can be stateful or fire each time |

Alert types and when to choose them:

| Signal | Alert type |
| --- | --- |
| CPU, disk, network, storage availability, latency | Metric alert |
| Text in event logs, a count of failed sign-ins, a missing heartbeat | Log search alert (KQL) |
| Someone deleted a VM or changed an NSG | Activity log alert (Administrative category) |
| An Azure outage or planned maintenance affecting your regions | **Service Health** alert (an Activity log alert type) |
| A resource becoming unavailable (Resource Health) | Resource Health alert |

Use a **metric alert** when the condition is naturally expressed as a numerical metric.

Use a **log alert** when the condition requires querying log data.

Use an **activity log alert** when the trigger is a management or service event recorded in the Activity Log.

## Action Groups
**Documentation:**
https://learn.microsoft.com/azure/azure-monitor/alerts/action-groups

An **action group** defines what should happen when an alert fires.

Actions can include notifications and automated responses.

Examples include:

- Email
- SMS
- Push notification
- Voice
- Webhook
- Logic App
- Azure Function
- Automation runbook

The relationship is:

```text
Alert Rule
    ↓
Action Group
    ↓
Notification / Automation
```

Separate the **condition** from the **response**.

The alert rule answers:

> "When should I raise an alert?"

The action group answers:

> "What should happen when it fires?"

The same action group can be reused by multiple alert rules.

- One action group can hold **several notifications and actions**: email, SMS, push, voice, webhook, Logic App, Function, Automation runbook, ITSM, Event Hubs.
- Use **"Email Azure Resource Manager role"** to notify everyone holding a role (for example, Owner) on the subscription, without listing addresses.
- Notifications are rate-limited (for example, SMS and voice to the same number). Use webhooks or automation for high-volume cases.

Alert processing rules can **add action groups** to alerts or **suppress** notifications. They apply to a scope (subscription, resource group or resource), can be filtered by severity, resource type or alert rule, and can run **always, once, or on a recurring schedule** (for example, every Saturday 01:00–05:00).

## Alert Processing Rules
**Documentation:**
https://learn.microsoft.com/azure/azure-monitor/alerts/alerts-processing-rules

Alert processing rules allow you to modify or suppress actions from alerts without changing the underlying alert rule.

For example, suppress notifications during a planned maintenance window.

```text
Alert fires
    ↓
Alert processing rule
    ↓
Suppress / modify actions
```

This is different from disabling the alert rule itself.

Use an alert processing rule when monitoring should continue but notifications or actions need to change temporarily.

## Azure Monitor Insights
**Documentation:**
https://learn.microsoft.com/azure/azure-monitor/visualize/insights-overview

Insights provide a more focused monitoring experience for supported Azure services.

Examples include:

- VM insights
- Storage insights
- Network insights

Insights use Azure Monitor data but present it in a service-specific way.

Use Insights when you want a ready-made monitoring view rather than building every query and dashboard yourself.

## VM Insights
**Documentation:**
https://learn.microsoft.com/azure/azure-monitor/vm/vminsights-overview

VM insights provides monitoring for virtual machines, including performance and dependency-related information.

It uses the **Azure Monitor Agent (AMA)** to collect supported guest operating system data.

The general model is:

```text
Virtual Machine
      ↓
Azure Monitor Agent
      ↓
Data Collection Rule
      ↓
Azure Monitor / Log Analytics
      ↓
VM Insights
```

A **Data Collection Rule (DCR)** defines what data should be collected and where it should go.

Do not confuse VM platform metrics with guest OS logs. Platform metrics are available from Azure; guest-level data may require an agent and appropriate collection configuration.

## Storage Monitoring
**Documentation:**
https://learn.microsoft.com/azure/storage/blobs/monitor-blob-storage

Storage accounts expose platform metrics that can help monitor capacity, availability, requests, latency, and errors.

Use metrics for questions such as:

- Is request latency increasing?
- Are requests failing?
- Is the account approaching a capacity limit?

Use diagnostic settings and resource logs when detailed operation-level information is required.

The right monitoring data depends on whether the question is about **performance trends or detailed activity**.

## Network Monitoring
**Documentation:**
https://learn.microsoft.com/azure/network-watcher/network-watcher-monitoring-overview

Azure Network Watcher provides tools for monitoring and troubleshooting Azure networking.

Useful capabilities include:

- Connection Monitor
- IP flow verification
- Next hop
- Network topology
- Packet capture

**Connection Monitor** checks connectivity between endpoints and can help determine whether a network path is working.

**Next hop** helps identify where Azure will send traffic from a VM or network interface.

**IP flow verify** helps determine whether a packet is allowed or denied by network security rules.

The full Network Watcher toolset:

| Question | Tool |
| --- | --- |
| Is this 5-tuple allowed or denied, and by which NSG rule? | **IP flow verify** |
| Where does traffic from this VM go: which next hop and which route table? | **Next hop** |
| Can VM1 reach VM2 (or a URL) now, with latency and the hop where it fails? | **Connection troubleshoot** |
| Continuous reachability, latency and packet loss over time, with alerts | **Connection Monitor** |
| Which NSG rules apply to this NIC overall? | **Effective security rules** / NSG diagnostics |
| Capture packets on a VM for analysis | **Packet capture** (needs the Network Watcher agent extension) |
| Why is this VPN gateway or connection failing? | **VPN troubleshoot** |
| Visualise resources and relationships in a VNet | **Topology** |
| Log traffic flows | **VNet flow logs** (+ Traffic Analytics) |

Network Watcher is **enabled automatically per region** when you create or update a VNet there. Connection Monitor and packet capture use the **Network Watcher agent** VM extension on Azure VMs. On-premises machines use the Azure Monitor Agent through Azure Arc.

These tools complement Azure Monitor. Network Watcher is particularly useful when the problem is about **network connectivity or routing**, rather than general resource telemetry.


### KQL quick pattern

A common Log Analytics query follows **table → filter → summarise → visualise**:

```kusto
Perf
| where TimeGenerated > ago(1h)
| where ObjectName == "Processor" and CounterName == "% Processor Time"
| summarize AvgCPU = avg(CounterValue) by bin(TimeGenerated, 5m), Computer
| render timechart
```

`where` filters rows, `summarize` aggregates values, `by` groups the results, and `bin()` creates time buckets. Check the table and column names in the question; not every data source uses the same schema.

KQL operators worth recognising:

| Operator | Purpose | Example |
| --- | --- | --- |
| `where` | Filter rows | `where Level == "Error"` |
| `project` | Choose or rename columns | `project TimeGenerated, Computer, EventID` |
| `extend` | Add a calculated column | `extend GB = Quantity / 1024` |
| `summarize … by` | Aggregate | `summarize count() by Computer` |
| `count` | Count rows | `Heartbeat \| count` |
| `top N by` | First N rows by a column | `top 10 by CounterValue desc` |
| `take` / `limit` | Any N rows (no order) | `take 50` |
| `sort by` / `order by` | Order rows | `sort by TimeGenerated desc` |
| `distinct` | Unique values | `distinct Computer` |
| `join kind=…` | Combine tables | `join kind=inner (Heartbeat) on Computer` |
| `ago()`, `now()` | Relative time | `where TimeGenerated > ago(24h)` |
| `has`, `contains`, `==`, `=~` | String matching (`has` is whole-term and faster; `=~` is case-insensitive) | `where RenderedDescription has "failed"` |
| `render` | Chart the result | `render timechart` |

Common tables: **Heartbeat** (agents reporting in), **Perf** (performance counters), **Event** (Windows event logs), **Syslog** (Linux), **AzureActivity** (Activity Log), **AzureDiagnostics** and resource-specific tables (resource logs), **InsightsMetrics** (VM insights), **Usage** (ingestion volume).

```kusto
// VMs that haven't sent a heartbeat for 15 minutes
Heartbeat
| summarize LastSeen = max(TimeGenerated) by Computer
| where LastSeen < ago(15m)

// Windows error events per computer, last day
Event
| where TimeGenerated > ago(1d) and EventLevelName == "Error"
| summarize Errors = count() by Computer
| top 5 by Errors desc
```

### Flow logs: use VNet flow logs for new deployments
**Documentation:**

https://learn.microsoft.com/azure/network-watcher/vnet-flow-logs-overview

NSG flow logs no longer support creation of new flow-log resources (since **30 June 2025**) and retire on **30 September 2027**. Use **VNet flow logs** for new traffic logging. They capture traffic at the virtual-network level and are the replacement for NSG flow logs. Traffic Analytics can analyse supported flow-log data.

### VM Insights Map retirement
**Documentation:**

https://learn.microsoft.com/azure/azure-monitor/vm/vminsights-maps-retirement

VM Insights Map and the Dependency Agent are deprecated and retire on **30 June 2028**. The Dependency Agent is required for the Map/dependency view; AMA plus a DCR alone does not provide that dependency map. New VMs can no longer be onboarded to Map from the portal (since 30 September 2025). Do not choose the Map feature for a new dependency-monitoring design.

## Numbers Worth Knowing

| Item | Value |
| --- | --- |
| Activity Log retention (built in) | 90 days |
| Log Analytics default interactive retention | 30 days (up to 2 years); long-term up to 12 years |
| Alert severities | 0 (Critical) to 4 (Verbose) |
| Diagnostic setting destinations | Log Analytics, Storage, Event Hubs, partner solutions |
| NSG flow logs retirement | 30 September 2027 (no new ones since 30 June 2025) |

## Common Pitfalls
- Using a metric alert for an event-log condition, or a log alert where a platform metric exists.
- Forgetting Service Health alerts for Azure outages or planned maintenance.
- Using IP flow verify for a routing problem (use Next hop) or Next hop for an NSG problem.
- Treating Azure Monitor as a single log repository; it covers metrics, logs, activity data, and application telemetry.
- Using metrics for detailed event investigation, or querying logs when a metric already answers the question.
- Assuming resource logs are collected automatically; configure diagnostic settings and select the required categories and destination.
- Confusing Activity Log management events with resource logs, or assuming Activity Log records every read operation.
- Forgetting the default 90-day Activity Log retention when longer retention is required; export the data.
- Confusing an alert rule with an action group: the rule detects a condition, while the action group defines notifications or automation.
- Disabling an alert to silence notifications temporarily; use an alert processing rule when monitoring should continue.
- Assuming VM Insights collects all guest data without an agent and appropriate DCR configuration.
- Using Azure Monitor alone to diagnose a network path issue; use Network Watcher tools such as Connection Monitor, Next hop, or IP flow verify.

## Quick Selection
- Performance trends and thresholds → **Metrics**
- Detailed event investigation → **Log Analytics** and KQL
- Resource creation, modification, or deletion → **Activity Log**
- Resource-specific operational events → **Diagnostic settings** and resource logs
- Condition detection → **Alert rule** (metric, log, or Activity Log)
- Notification or automated response → **Action group**
- Temporary suppression or modification of alert actions → **Alert processing rule**
- VM guest data and dependency views → **Azure Monitor Agent + DCR + VM Insights**
- Network path or security-rule troubleshooting → **Network Watcher**

For Log Analytics workspace design, balance cross-resource visibility against isolation, retention, and ownership boundaries. Avoid creating a workspace per resource without a clear reason.

Build alerts around meaningful failure, degradation, capacity, or operational signals rather than every available metric. Keep detection logic separate from the response so action groups can be reused and notification windows can be changed without disabling monitoring.
