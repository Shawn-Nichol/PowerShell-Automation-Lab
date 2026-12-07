# 🛡️ System Inventory Basics

![PowerShell](https://img.shields.io/badge/PowerShell-7%2B-blue?style=flat-square&logo=powershell&logoColor=white)
![Difficulty: Beginner](https://img.shields.io/badge/Difficulty-Beginner-2EA44F?style=flat-square)
![Category: Host Inventory](https://img.shields.io/badge/Category-Host%20Inventory-0969DA?style=flat-square)
![Security: Asset Discovery](https://img.shields.io/badge/Security-Asset%20Discovery-8250DF?style=flat-square)

---

## 📌 Executive Summary

**Core Technical Focus:**  
This project establishes a basic workstation inventory by collecting host information including the computer name, logged-on user, operating system, and PowerShell version. The information is consolidated into a structured PowerShell object that can be reviewed, reported on, or expanded in future inventory scripts.

**Defensive Impact:**  
A host inventory provides critical context before beginning an investigation. Identifying the workstation, operating system, user context, and tool versions helps analysts understand the environment they are investigating and establishes a baseline for future security assessments.

---

## 🎯 Objective & Challenge

*Collect key workstation identification information and organize it into a structured inventory object.*

---

## 🔐 Cybersecurity Context

System inventory is often one of the first steps performed during a workstation investigation.

Before examining processes, services, network activity, or event logs, analysts need to understand the system they are working with.

Key inventory information helps answer questions such as:

- Which workstation is being investigated?
- Who is using the workstation?
- What operating system is installed?
- What PowerShell environment is available?

This information provides important context and helps establish a baseline before deeper investigation begins.

---

## 🛠️ Implementation & Code

### Collect Computer Name

```powershell
$env:COMPUTERNAME
```

Output:

```text
COMPUTER1
```

<img width="384" height="35" alt="image" src="https://github.com/user-attachments/assets/965e20dc-3ae0-4e85-8720-8d5f51b04d0a" />


---

### Collect Logged-On User

```powershell
$env:USERNAME
```

Output:

<img width="311" height="33" alt="image" src="https://github.com/user-attachments/assets/2eaa0675-5ecc-4370-958d-9f42ed1fe996" />


---

### Collect PowerShell Version

```powershell
$PSVersionTable.PSVersion
```

Output:

<img width="412" height="91" alt="image" src="https://github.com/user-attachments/assets/905bd663-8e10-4db6-8368-6d74d2091948" />


---

### Collect Operating System Information

```powershell
Get-ComputerInfo |
    Select-Object OsName
```

Output:

<img width="275" height="57" alt="image" src="https://github.com/user-attachments/assets/e1adaf68-b429-4c99-974c-dd65c7c47201" />


---

### Create System Inventory Object

```powershell
[PSCustomObject]@{
    ComputerName = $env:COMPUTERNAME
    UserName     = $env:USERNAME
    PSVersion    = $PSVersionTable.PSVersion
}
```

Output:

<img width="374" height="151" alt="image" src="https://github.com/user-attachments/assets/eb500a54-4bc7-4220-b2c7-a4b7319f7963" />

---

## ✅ Key Takeaways

- **Host Identification:** Collected workstation information including computer name and logged-on user.
- **Environment Awareness:** Identified the PowerShell version and operating system in use.
- **Structured Reporting:** Organized inventory data into a PSCustomObject for easier reporting and reuse.
- **Investigation Baseline:** Established foundational information that can be expanded into a complete host assessment.

---

## 🧠 Lessons Learned

This project demonstrated how quickly useful inventory information can be gathered using built-in PowerShell variables and commands. Rather than collecting individual pieces of information separately, consolidating the data into a PSCustomObject creates a repeatable approach that can be easily expanded as additional inventory requirements are introduced. The resulting inventory provides a clear baseline that can support future workstation investigations and security assessments.

### New Concepts Integration

This lesson introduced the concept of system inventory and host baselining. Rather than focusing on a process, service, or file, the investigation begins by collecting identifying information about the workstation itself. Establishing a baseline of system information provides important context for all future host investigations and serves as the foundation for more comprehensive inventory and assessment tools later in the Host Inventory cycle.
