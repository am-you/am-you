<h1 align="center">Amine Youssfi</h1>
<h3 align="center">Systems & EDI Administrator · Automation · DevOps</h3>

<p align="center">
  I connect applications, automate workflows, and keep data exchanges reliable.<br>
  EDI platforms · Linux & Windows servers · Databases · Cloud · Monitoring · DevOps & DevSecOps
</p>

<p align="center">
  <a href="mailto:amine.youssfi10@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/am-you"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
</p>

---

## 👋 About Me

I work where systems meet: making sure orders, documents, and data move between partners and applications **correctly, on time, and with full visibility**. My background in EDI and enterprise infrastructure shapes how I approach DevOps: pipelines, containers, and Infrastructure as Code applied to systems where reliability is not optional.

When something is done by hand more than twice, I script it, version it, monitor it, and put it in a pipeline.

## 🔧 What I Do

| Area | Focus |
|------|-------|
| **EDI & Integration** | Administration of **IBM Sterling B2B Integrator** and **OpenText BizManager & Data Integrator**: partner onboarding, mapping, monitoring, troubleshooting, and keeping exchanges reliable |
| **Systems Administration** | Linux servers (**RHEL**, Ubuntu, Debian), Windows Server, Active Directory, Group Policy, Microsoft 365 |
| **Databases** | **Oracle Database** and **MongoDB**: querying, data investigation, backend support for integration platforms, and scripted reporting with **Oracle SQL Developer** |
| **Cloud** | AWS and Azure: hosting, identity, networking, and automation of cloud resources |
| **DevOps & DevSecOps** | CI/CD pipelines (GitLab CI/CD, GitHub Actions), containers (Docker, Kubernetes), Infrastructure as Code (Terraform, Ansible), and security checks built into delivery |
| **Monitoring & Observability** | **Centreon** and **Nagios** for infrastructure and service monitoring, **Grafana** and **Prometheus** for metrics, **ELK** for centralized logging |
| **Automation** | PowerShell, Bash, and Python tooling that removes repetitive manual work |
| **Project & Planning Tools** | Microsoft Planner and Project automation |

## ⚙️ Scripting & Automation

| Language / Tool | What I use it for |
|-----------------|-------------------|
| **PowerShell** | AD user lifecycle (onboarding/offboarding), M365 admin via Microsoft Graph, bulk operations, reporting, scheduled maintenance |
| **Python** | File and data processing, EDI/XML/JSON parsing and transformation, REST API integrations, database queries (Oracle, MongoDB), log analysis, alerting, custom monitoring checks |
| **Bash / CLI** | Linux server administration, cron jobs, file transfer jobs, log handling, quick diagnostics |
| **SQL / PL-SQL** | Oracle queries, data checks, reconciliation reports, and troubleshooting integration data |
| **REST APIs & Microsoft Graph** | Connecting M365, Planner, and third-party systems |
| **CI/CD** | GitLab CI/CD and GitHub Actions to lint, test, build, and deploy |
| **Terraform & Ansible** | Provisioning and configuration management as code |
| **Task Scheduler / cron** | Running scripts reliably on schedules, on Windows and Linux |
| **Regex · JSON · XML · CSV** | Parsing, validating, and reshaping data between formats |

## 📊 Monitoring & Observability

| Tool | What I use it for |
|------|-------------------|
| **Centreon** | Host and service monitoring, custom checks, notifications, and availability reporting |
| **Nagios** | Plugin-based checks for servers, services, and processes, with alerting |
| **Grafana** | Dashboards for infrastructure, integration flows, and business-facing KPIs |
| **Prometheus** | Metrics collection and alert rules for servers and applications |
| **ELK Stack** | Centralized logging and search for infrastructure and integration logs |
| **Custom checks** | Python / Bash / PowerShell scripts exposing EDI queue depth, failed transmissions, and file age as metrics |

<details>
<summary><b>A taste of my style</b></summary>

```powershell
# Find stale AD accounts and export them for review
$cutoff = (Get-Date).AddDays(-90)

Get-ADUser -Filter 'Enabled -eq $true' -Properties LastLogonDate |
    Where-Object { $_.LastLogonDate -lt $cutoff } |
    Select-Object Name, SamAccountName, LastLogonDate |
    Export-Csv -Path .\stale-accounts.csv -NoTypeInformation
```

</details>

## 🛠️ Tech Stack

**Systems & Cloud**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![RHEL](https://img.shields.io/badge/RHEL-EE0000?style=flat-square&logo=redhat&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-A81D33?style=flat-square&logo=debian&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows_Server-0078D6?style=flat-square&logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-003366?style=flat-square)
![Microsoft 365](https://img.shields.io/badge/Microsoft_365-D83B01?style=flat-square&logo=microsoft&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square)

**EDI & Integration**

![IBM Sterling B2B Integrator](https://img.shields.io/badge/IBM_Sterling_B2B_Integrator-052FAD?style=flat-square&logo=ibm&logoColor=white)
![OpenText BizManager](https://img.shields.io/badge/OpenText_BizManager-198754?style=flat-square)
![OpenText Data Integrator](https://img.shields.io/badge/OpenText_Data_Integrator-198754?style=flat-square)
![EDI](https://img.shields.io/badge/EDI-00599C?style=flat-square)
![REST API](https://img.shields.io/badge/REST_API-25D366?style=flat-square)
![JSON](https://img.shields.io/badge/JSON-000000?style=flat-square&logo=json&logoColor=white)
![XML](https://img.shields.io/badge/XML-FF6600?style=flat-square)

**Databases**

![Oracle Database](https://img.shields.io/badge/Oracle_Database-F80000?style=flat-square&logo=oracle&logoColor=white)
![Oracle SQL Developer](https://img.shields.io/badge/Oracle_SQL_Developer-C74634?style=flat-square)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square)

**DevOps & Infrastructure as Code**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitLab](https://img.shields.io/badge/GitLab-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![GitLab CI/CD](https://img.shields.io/badge/GitLab_CI%2FCD-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)

**Monitoring & Observability**

![Centreon](https://img.shields.io/badge/Centreon-00A1DE?style=flat-square)
![Nagios](https://img.shields.io/badge/Nagios-1B1B1B?style=flat-square)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![ELK Stack](https://img.shields.io/badge/ELK_Stack-005571?style=flat-square&logo=elastic&logoColor=white)

**Scripting**

![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

## 🔭 Currently Exploring

`DevSecOps pipelines` · `Kubernetes in production` · `Observability at scale` · `Secrets management` · `EDI modernization` · `Power Platform`

---

<p align="center"><i>If a process is repeated often enough, it should be automated.</i></p>
