<h1 align="center">Amine Youssfi</h1>
<h3 align="center">Systems & EDI Administrator · Automation & DevOps</h3>

<p align="center">
  I connect applications, automate workflows, and keep data exchanges reliable.<br>
  EDI platforms · Linux & Windows servers · Cloud · Automation · DevOps & DevSecOps
</p>

<p align="center">
  <a href="mailto:amine.youssfi10@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/am-you"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
</p>

---

## 👋 About Me

I work where systems meet: making sure orders, documents, and data move between partners and applications **correctly, on time, and with full visibility**. When something is done by hand more than twice, I script it, version it, and put it in a pipeline.

## 🔧 What I Do

| Area | Focus |
|------|-------|
| **EDI & Integration** | Administration of **IBM Sterling B2B Integrator** and **OpenText BizManager & Data Integrator**: partner onboarding, mapping, monitoring, troubleshooting, and keeping exchanges reliable |
| **Systems Administration** | Linux servers (**RHEL**, Ubuntu, Debian), Windows Server, Active Directory, Group Policy, Microsoft 365 |
| **Cloud** | AWS and Azure: hosting, identity, networking, and automation of cloud resources |
| **Automation** | PowerShell, Bash, and Python tooling that removes repetitive manual work |
| **DevOps & Security** | Git workflows, CI/CD pipelines (GitHub Actions, GitLab CI/CD), and security checks built into delivery |
| **Project & Planning Tools** | Microsoft Planner and Project automation |

## ⚙️ Scripting & Automation

| Language / Tool | What I use it for |
|-----------------|-------------------|
| **PowerShell** | AD user lifecycle (onboarding/offboarding), M365 admin via Microsoft Graph, bulk operations, reporting, scheduled maintenance |
| **Python** | File and data processing, EDI/XML/JSON parsing and transformation, REST API integrations, log analysis, alerting |
| **Bash / CLI** | Linux server administration, cron jobs, file transfer jobs, log handling, quick diagnostics |
| **REST APIs & Microsoft Graph** | Connecting M365, Planner, and third-party systems |
| **CI/CD** | GitHub Actions and GitLab CI/CD to lint, test, and deploy scripts |
| **Task Scheduler / cron** | Running scripts reliably on schedules, on Windows and Linux |
| **Regex · JSON · XML · CSV** | Parsing, validating, and reshaping data between formats |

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

**Scripting & DevOps**

![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![GitLab](https://img.shields.io/badge/GitLab-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![GitLab CI/CD](https://img.shields.io/badge/GitLab_CI%2FCD-FC6D26?style=flat-square&logo=gitlab&logoColor=white)

## 🔭 Currently Exploring

`Infrastructure as Code` · `DevSecOps` · `CI/CD pipelines` · `Secrets management` · `Monitoring & observability` · `EDI modernization` · `Power Platform`

---

<p align="center"><i>If a process is repeated often enough, it should be automated.</i></p>
