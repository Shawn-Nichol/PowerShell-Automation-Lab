# 🛡️ System Uptime and Boot Information

![PowerShell 7+](https://img.shields.io/badge/PowerShell-7%2B-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Difficulty: Beginner](https://img.shields.io/badge/Difficulty-Beginner-2EA44F?style=flat-square)
![Category: Host Inventory](https://img.shields.io/badge/Category-Host%20Inventory-0969DA?style=flat-square)
![Security: Asset Discovery](https://img.shields.io/badge/Security-Asset%20Discovery-8250DF?style=flat-square)
---

## 📌 Executive Summary

**Core Technical Focus:**  
This project collects system boot and uptime information using CIM data and PowerShell date calculations. The information is organized into a structured inventory object to establish a timeline-based view of the workstation.

**Defensive Impact:**  
Understanding when a system was last restarted provides valuable context during investigations. Boot times and uptime data help analysts correlate system events, identify recent reboots, and establish timelines during workstation triage.

---

## 🎯 Objective & Challenge

*Collect boot information, calculate system uptime, and incorporate the results into a structured host inventory report.*

---

## 🔐 Cybersecurity Context

One of the first questions during a security investigation is understanding the timeline of the system being examined.

Investigators often need to determine:

- When the system was last rebooted.
- How long the system has been running.
- Whether a restart occurred near the time of a reported issue.
- Whether updates, maintenance, or user activity may have affected the system.

Uptime information helps provide context before reviewing event logs, processes, services, or security alerts.

For example, a recently rebooted system may have lost volatile evidence, while a system with an unusually long uptime may indicate delayed maintenance or missed patch cycles.

---

## 🛠️ Implementation & Code

### Retrieve Last Boot Time

```powershell
(Get-CimInstance Win32_OperatingSystem).LastBootUpTime
```

Output:

<img width="652" height="60" alt="image" src="https://github.com/user-attachments/assets/6d252304-14b3-4d7e-b858-8046151a68a0" />


---

### Calculate System Uptime

```powershell
(Get-Date) - (Get-CimInstance Win32_OperatingSystem).LastBootUpTime
```

Output:

<img width="792" height="221" alt="image" src="https://github.com/user-attachments/assets/a7766203-67dc-4fcd-b8d1-303ba45f85b1" />


---

### Store Uptime in a Variable

```powershell
$Uptime = (Get-Date) - (Get-CimInstance Win32_OperatingSystem).LastBootUpTime

$Uptime.Days

$Uptime.TotalDays
```

Output:

<img width="863" height="84" alt="image" src="https://github.com/user-attachments/assets/e2d824d8-cba6-45fa-8789-1f6e36c5857f" />


---

### Create Host Inventory Object

```powershell
$HostInventory = [PSCustomObject]@{
    ComputerName = $env:COMPUTERNAME
    LastBootTime = (Get-CimInstance Win32_OperatingSystem).LastBootUpTime
    UptimeHours = [math]::Round(
        ((Get-Date) - (Get-CimInstance Win32_OperatingSystem).LastBootUpTime).TotalHours,
        2
    )
}
```

Output:

<img width="962" height="170" alt="image" src="https://github.com/user-attachments/assets/36c596bf-5c7d-451b-99bb-eab352a11081" />


---

### Inventory Results

| Property | Value |
|-----------|-----------|
| Computer Name | CRC-CE-50623 |
| Last Boot Time | Dec 4, 2026 8:38:16 AM |
| Uptime Hours | 80.05 |

---

## 🆕 New Command Introduced

### Get-CimInstance

This project introduced the `Get-CimInstance` cmdlet to retrieve detailed operating system information directly from Windows management data.

Example:

```powershell
Get-CimInstance Win32_OperatingSystem
```

### Why It Was Useful

`Get-CimInstance` provides access to system information that is not available through standard environment variables.

For this project it was used to retrieve:

- Last boot time
- Operating system details
- System configuration information

A useful discovery during this exercise was that PowerShell does not display every property by default. While `LastBootUpTime` exists within the object, it is not shown in the default view and must be selected explicitly.

### Comparison

| Approach | Benefit | Limitation |
|-----------|-----------|-----------|
| Environment Variables | Simple and fast | Limited system information |
| Get-CimInstance | Detailed operating system and hardware information | Requires knowledge of CIM classes and properties |

---

## ✅ Key Takeaways

- **System Timeline Awareness:** Collected the workstation's last boot time to establish investigation context.
- **Uptime Calculation:** Used PowerShell date calculations to determine exactly how long the system had been running.
- **Host Inventory Expansion:** Added boot and uptime information to a structured inventory report.
- **CIM Data Collection:** Introduced a new method for gathering detailed operating system information directly from Windows.

---

## 🧠 Lessons Learned

This project demonstrated how timeline information can become an important part of a host inventory. Previous inventory exercises focused on identifying the system, user, and operating environment, while this exercise introduced the concept ofhe system last started and how long it has been running. By incorporating uptime calculations into the inventory object, the resulting data provides additional context that can help establish timelines and improve future workstation investigations.

### New Concepts Integration

The introduction of `Get-CimInstance` provided access to a much larger set of system information than environment variables alone. It also demonstrated that PowerShell objects often contain significantly more information than is displayed by default. Understanding how to retrieve specific properties such as `LastBootUpTime` is an important skill because many future inventory, auditing, and investigation tasks will rely on CIM classes to obtain operating system and hardware information.
