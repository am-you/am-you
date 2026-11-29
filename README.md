<h1 align="center">Amine Youssfi</h1>
<h3 align="center">Systems & EDI Administrator · Automation Engineer</h3>

<p align="center">
  I connect applications, automate workflows, and keep data exchanges reliable.<br>
  EDI platforms · Microsoft 365 · Infrastructure · Process automation
</p>

<p align="center">
  <a href="mailto:amine.youssfi10@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/am-you"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
</p>

---

## 👋 About Me

I work where systems meet: making sure orders, documents, and data move between partners and applications **correctly, on time, and with full visibility**. When something is done by hand more than twice, I script it.

## 🔧 What I Do

| Area | Focus |
|------|-------|
| **EDI & Integration** | Monitored, reliable data exchange between trading partners and internal systems |
| **Systems Administration** | Windows Server, Active Directory, Group Policy, Microsoft 365 |
| **Automation** | PowerShell and Python tooling that removes repetitive manual work |
| **Project & Planning Tools** | Microsoft Planner and Project automation |

## ⚙️ Scripting & Automation

| Language / Tool | What I use it for |
|-----------------|-------------------|
| **PowerShell** | AD user lifecycle (onboarding/offboarding), M365 admin via Microsoft Graph, bulk operations, reporting, scheduled maintenance |
| **Python** | File and data processing, EDI/XML/JSON parsing and transformation, REST API integrations, log analysis, alerting |
| **Bash / CLI** | Server-side tasks, file transfer jobs, quick diagnostics |
| **REST APIs & Microsoft Graph** | Connecting M365, Planner, and third-party systems |
| **Task Scheduler / CI** | Running scripts on schedules and validating them with GitHub Actions |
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

![Windows Server](https://img.shields.io/badge/Windows_Server-0078D6?style=flat-square&logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-003366?style=flat-square)
![Microsoft 365](https://img.shields.io/badge/Microsoft_365-D83B01?style=flat-square&logo=microsoft&logoColor=white)

**Scripting & Development**

![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**Integration & Data**

![EDI](https://img.shields.io/badge/EDI-00599C?style=flat-square)
![REST API](https://img.shields.io/badge/REST_API-25D366?style=flat-square)
![JSON](https://img.shields.io/badge/JSON-000000?style=flat-square&logo=json&logoColor=white)
![XML](https://img.shields.io/badge/XML-FF6600?style=flat-square)

## 📌 Featured Projects

> Replace these with your own repos (pin the best ones on your profile too).

- **[project-name](https://github.com/am-you/project-name)**: one line on what it automates and the result (e.g. "cut onboarding from 45 min to 5")
- **[project-name](https://github.com/am-you/project-name)**: PowerShell module for …
- **[project-name](https://github.com/am-you/project-name)**: Python tool that validates and routes EDI files …

## 🔭 Currently Exploring

`Infrastructure as Code` · `Power Platform` · `EDI modernization` · `Monitoring & observability` · `DevOps for IT operations`

## 📈 GitHub Stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=am-you&show_icons=true&theme=github_dark&hide_border=true" alt="Stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=am-you&layout=compact&theme=github_dark&hide_border=true" alt="Top Languages" />
</p>

---

<p align="center"><i>If a process is repeated often enough, it should be automated.</i></p>
