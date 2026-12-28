<p align="center">
  <img src="https://img.shields.io/badge/Azure-Monitor-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Azure Monitor" />
  <img src="https://img.shields.io/badge/Linux-Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Ubuntu Linux" />
  <img src="https://img.shields.io/badge/Queries-KQL-0B7285?style=for-the-badge" alt="KQL" />
  <img src="https://img.shields.io/badge/Status-Telemetry%20verified%20%7C%20alert%20configured-F0AD4E?style=for-the-badge" alt="Telemetry verified; alert configured" />
</p>

# Linux VM Health Monitoring and Alerting

A hands-on Azure operations lab that collects Linux performance counters, investigates them with KQL, and configures a sustained CPU alert for an Ubuntu virtual machine.

[Standalone project repository](https://github.com/imsurbhi2003/azure-linux-vm-health-monitoring) · [Portfolio overview](../../README.md)

## 🎯 Project snapshot

| Area | Result |
|---|---|
| Region | Central India |
| Telemetry | CPU, available memory, and disk counters ingested to Log Analytics |
| Alert | Average CPU above 80% for 15 minutes; evaluated every 5 minutes; severity 2 |
| CPU query | 78.02% peak and 1.16% average across returned samples in a two-hour query |
| Validation boundary | The 60-second stress run did not validate a 15-minute alert or email delivery |

## 🏗️ Architecture

~~~mermaid
flowchart LR
    VM[Ubuntu Linux VM] --> AMA[Azure Monitor Agent]
    AMA --> DCR[Data Collection Rule]
    DCR --> LAW[Log Analytics workspace]
    LAW --> KQL[KQL investigation]
    VM --> ALERT[CPU metric alert]
    ALERT --> AG[Email action group]
~~~

## 🧩 Azure resources

| Resource | Configuration |
|---|---|
| Resource group | rg-linux-health-monitoring |
| Virtual machine | vm-linux-monitoring · Ubuntu Linux |
| Virtual network | vnet-centralindia-1 |
| Subnet | snet-centralindia-1 · 172.16.0.0/24 |
| Network security group | vm-linux-monitoring-nsg |
| Log Analytics workspace | law-linux-health-monitoring |
| Data Collection Rule | dcr-linux-health-monitoring · Linux counters at 60-second intervals |
| Monitor agent | AzureMonitorLinuxAgent · provisioning succeeded |
| CPU alert | alert-linux-high-cpu · average above 80% for 15 minutes |
| Action group | ag-linux-health-alerts · email recipient verified |

## 🔧 What I built

1. Created the resource group, Ubuntu VM, virtual network, subnet, NSG, and SSH key-based access.
2. Limited inbound SSH to the current client public IP using a /32 source rule.
3. Connected from Windows PowerShell and checked CPU, memory, and disk from the Linux VM.
4. Set up the Log Analytics workspace, Azure Monitor Agent, and a Data Collection Rule for CPU, memory, and disk counters.
5. Confirmed records in the Perf table and used KQL to inspect counter coverage and trends.
6. Configured the CPU metric alert and email action group.
7. Ran a short 60-second stress-ng workload and investigated a high CPU sample.

## 📈 Observed results

- **Ingestion:** CPU, memory, and disk records appeared in Log Analytics.
- **CPU samples:** A two-hour query returned a peak of **78.02%** and an average of **1.16%**.
- **Alert state:** The alert rule is enabled at **over 80% average CPU over 15 minutes**, checked every 5 minutes.
- **Stress-test scope:** A 60-second run was performed. The high sample was not independently matched to its exact run time, and the workload was shorter than the alert evaluation window.
- **Email scope:** The action group recipient was verified. Azure for Students rejected the notification test with “Free subscription not supported”; alert-triggered email delivery remains unverified.

## 🔍 KQL examples

### Confirm counters are arriving

~~~kusto
Perf
| where TimeGenerated > ago(30m)
| summarize Records=count() by CounterName
| order by Records desc
~~~

### Inspect CPU trend

~~~kusto
Perf
| where TimeGenerated > ago(2h)
| where CounterName == "% Processor Time"
| summarize MaxCPU=max(CounterValue), AvgCPU=avg(CounterValue)
    by bin(TimeGenerated, 1m)
| order by TimeGenerated asc
~~~

### Compare disk usage by mount

~~~kusto
Perf
| where TimeGenerated > ago(30m)
| where CounterName == "% Used Space"
| summarize AvgDiskUsage=avg(CounterValue) by InstanceName
| order by AvgDiskUsage desc
~~~

> **Interpretation note:** The CPU results aggregate returned counter instances. Inspect ObjectName and InstanceName before treating an aggregate as total machine CPU. The peak timestamp was not independently matched to the stress run.

## 🛠️ Troubleshooting highlights

| Symptom | Investigation and resolution |
|---|---|
| NSG deployment validation failed | Supplied an IP address source, corrected the service to SSH/TCP 22, and restricted the source to /32. |
| SSH key rejected on Windows | Corrected the key filename and file ACLs; SSH access then succeeded. |
| No monitoring data at first | Checked the VM association and agent provisioning; AMA succeeded and Perf records arrived afterward. |
| SSH became unreachable | The client public IP had changed; updated the NSG rule to the new /32. |
| CPU query returned no rows | Removed an unverified _Total instance filter and widened the query window. |
| Notification test failed | Azure for Students did not support the notification test, so delivery remains unverified. |

## 🔐 Security and cost notes

- SSH was limited to the current client IP instead of being opened to all sources.
- Private SSH keys and credentials must remain outside source control.
- VM, disks, public IP, Log Analytics ingestion, and alert resources can consume subscription credits or incur charges. Review the resource group and billing before leaving the lab running.

## ✅ Project status

**Core monitoring configured and telemetry ingestion verified.** The CPU alert is enabled, but alert firing and end-to-end notification delivery were not validated.
