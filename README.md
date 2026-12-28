<p align="center">
  <img src="https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Microsoft Azure" />
  <img src="https://img.shields.io/badge/Linux-Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Ubuntu Linux" />
  <img src="https://img.shields.io/badge/Operations-Monitoring_%26_Security-0B7285?style=for-the-badge" alt="Cloud operations" />
</p>

<h1 align="center">Azure Cloud Engineering Portfolio</h1>
<p align="center">Hands-on labs in secure infrastructure, observability, and Linux operations.</p>

---

## 🧭 Projects

| # | Project | Focus | Evidence |
|---|---|---|---|
| **01** | [Secure NGINX Web Server](projects/01-secure-nginx-web-server/README.md) | Secure Ubuntu VM, Azure networking, NSG rules, SSH keys, NGINX | Public website and SSH access checks completed |
| **02** | [Linux VM Health Monitoring](projects/02-linux-vm-health-monitoring/README.md) | Azure Monitor Agent, Data Collection Rules, Log Analytics, KQL, CPU alerting | Performance data confirmed; alert configured; email delivery not confirmed |

## 🔎 Featured project: Linux VM Health Monitoring

A practical monitoring lab for an Ubuntu VM in **Central India**. Azure Monitor Agent sends CPU, memory, and disk counters through a Data Collection Rule to Log Analytics, where they can be investigated with KQL.

**What the lab demonstrates**

- Collected and queried Linux performance counters in the Perf table.
- Configured a CPU metric alert at **over 80% average for 15 minutes**, evaluated every 5 minutes.
- Restricted SSH to a single client IP at a time and worked through key and connectivity issues.
- Recorded the limits of the validation: the 60-second stress run did not test a 15-minute alert window, and notification delivery was not confirmed.

[Open the project write-up](projects/02-linux-vm-health-monitoring/README.md) · [View the standalone repository](https://github.com/imsurbhi2003/azure-linux-vm-health-monitoring)

## 🏗️ Monitoring architecture

~~~mermaid
flowchart LR
    VM[Ubuntu Linux VM] --> AMA[Azure Monitor Agent]
    AMA --> DCR[Data Collection Rule]
    DCR --> LAW[Log Analytics workspace]
    LAW --> KQL[KQL investigation]
    VM --> Alert[CPU metric alert]
    Alert --> AG[Email action group]
~~~

## 🧰 Azure skills in practice

| Infrastructure | Observability | Linux operations |
|---|---|---|
| Virtual machines, VNets, subnets, NSGs, SSH access | Azure Monitor, AMA, DCRs, Log Analytics, KQL, metric alerts | Ubuntu, SSH troubleshooting, top, df, free, stress-ng |

## ✅ Validation notes

- **Telemetry:** CPU, memory, and disk records were confirmed in Log Analytics.
- **CPU sample:** The observed peak across returned samples was **78.02%**; the average was **1.16%**. The sample was not independently tied to the stress-test timestamp.
- **Alert:** The rule is enabled with an 80% average threshold over 15 minutes. A short workload is not proof that this alert fired.
- **Email:** The action group recipient was verified, but the notification test was blocked by the Azure for Students subscription. Actual alert-triggered email delivery remains unverified.

> Azure VM, disk, public IP, and Log Analytics resources can use subscription credits or incur charges. Review the resource group and current billing before leaving lab resources running.

---

<p align="center"><sub>Built to show the day-to-day work behind reliable Azure infrastructure: deploy, secure, observe, investigate, and document.</sub></p>
