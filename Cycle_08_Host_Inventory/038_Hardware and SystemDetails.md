# 🛡️ Hardware and System Details

![PowerShell 7+](https://img.shields.io/badge/PowerShell-7%2B-5391FE?logo=powershell&logoColor=white)
![Difficulty: Beginner](https://img.shields.io/badge/Difficulty-Beginner-2ea44f)
![Category: Host Inventory](https://img.shields.io/badge/Category-Host%20Inventory-0969da)
![Security: Asset Discovery](https://img.shields.io/badge/Security-Asset%20Discovery-8250df)

---

## 📌 Executive Summary

**Core Technical Focus:**  
This project expands the workstation inventory by collecting hardware details including manufacturer, model, memory, processor type, and CPU configuration using CIM classes and PowerShell objects.

**Defensive Impact:**  
Accurate hardware inventory provides analysts with important context about the host under investigation. Hardware baselines can help validate asset records, identify unexpected changes, explain performance issues, and support future security assessments.

---

## 🎯 Objective & Challenge

*Collect hardware information from the workstation and organize it into a structured inventory report.*

---

## 🔐 Cybersecurity Context

Understanding the operating system and uptime is only part of a workstation baseline. Investigators also need to understand the physical and logical resources available on the system.

Hardware information can help answer questions such as:

- Is this the expected workstation?
- Does the hardware match inventory records?
- Are performance issues related to resource limitations?
- Has the system undergone hardware changes?

During asset audits, workstation investigations, and hardware lifecycle reviews, this information provides valuable context that supports troubleshooting and system validation efforts.

---

## 🛠️ Implementation & Code

### Retrieve Manufacturer and Model

```powershell
Get-CimInstance Win32_ComputerSystem |
    Select-Object Manufacturer, Model
```

<img width="528" height="108" alt="image" src="https://github.com/user-attachments/assets/35a9e0cb-8d3a-4725-98d9-eeb0f299d1fb" />


---

### Retrieve Installed Memory

```powershell
(Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory
```

<img width="549" height="35" alt="image" src="https://github.com/user-attachments/assets/3ae032a9-a910-45e0-a30f-221abb8ae13c" />


---

### Retrieve Processor Information

```powershell
Get-CimInstance Win32_Processor |
    Select-Object Name
```

Output:

<img width="819" height="101" alt="image" src="https://github.com/user-attachments/assets/74e8fb58-04ed-406f-bb37-bb47ac4ef0a6" />


---

### Retrieve Processor Core Information

```powershell
Get-CimInstance Win32_Processor |
    Select-Object NumberOfCores, NumberOfLogicalProcessors
```

Output:

<img width="575" height="106" alt="image" src="https://github.com/user-attachments/assets/f21a58c7-841d-4257-95ac-af59d2310097" />

---

### Build Hardware Inventory Object

```powershell
$HardwareInventory = [PSCustomObject]@{
    ComputerName = $env:COMPUTERNAME
    Manufacturer = (Get-CimInstance Win32_ComputerSystem).Manufacturer
    Model        = (Get-CimInstance Win32_ComputerSystem).Model
    Processor    = (Get-CimInstance Win32_Processor).Name
}
```

<img width="802" height="300" alt="image" src="https://github.com/user-attachments/assets/bb479368-8715-498a-b6d0-65bdeb1ee195" />


---

## 🆕 New Command Introduced

### Win32_ComputerSystem

This project introduced the `Win32_ComputerSystem` CIM class to retrieve hardware inventory information from a workstation.

Example:

```powershell
Get-CimInstance Win32_ComputerSystem
```

### Why It Was Useful

`Win32_ComputerSystem` provides information that is useful when establishing a workstation baseline, including:

- Manufacturer
- Model
- Installed memory
- Computer Name
- Domain information

This information helps identify the hardware platform and provides context for future investigations.

### Comparison

| Source | Benefit | Limitation |
|-----------|-----------|-----------|
| Environment Variables | Quick access to basic host information | Limited hardware details |
| Win32_ComputerSystem | Detailed workstation inventory data | Requires familiarity with CIM classes |

---

## ✅ Key Takeaways

- **Hardware Identification:** Collected manufacturer and model information directly from the workstation.
- **Processor Inventory:** Identified processor type, physical cores, and logical processors.
- **System Resources:** Retrieved installed memory information for baseline documentation.
- **Structured Reporting:** Continued building host inventory data using PSCustomObjects and CIM data sources.

---

## 🧠 Lessons Learned

This project expanded the workstation inventory beyond operating system information and uptime by introducing hardware-specific data. Collecting manufacturer, model, processor, and memory information provides a more complete picture of the system being investigated and helps establish a stronger baseline for future assessments. As the inventory grows, combining these individual data points into structured reports makes it easier to compare systems, validate asset information, and document workstation configurations consistently.

### New Concepts Integration

The introduction of the `Win32_ComputerSystem` CIM class demonstrated how Windows exposes detailed hardware information through PowerShell. Unlike environment variables, which provide only basic system details, CIM classes expose a much larger set of inventory data. Learning how to retrieve and work with this information establishes an important foundation for future inventory, auditing, and assessment scripts that will rely heavily on CIM-based data collection.
