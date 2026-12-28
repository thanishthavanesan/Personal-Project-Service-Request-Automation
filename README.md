# Service Request Intake & Routing Automation

An end-to-end IT & Equipment service request workflow built with **Microsoft Power Automate**, **Microsoft Forms**, **Excel Online**, and **Microsoft Teams**. The pipeline automatically captures incoming requests, evaluates urgency, logs structured records to a centralized database, and dispatches real-time alerts—eliminating manual triage.

---

## ⚙️ Tech Stack

![Power Automate](https://img.shields.io/badge/Power%20Automate-0066FF?style=for-the-badge&logo=powerautomate&logoColor=white)
![Microsoft Forms](https://img.shields.io/badge/Microsoft%20Forms-038387?style=for-the-badge&logo=microsoft&logoColor=white)
![Microsoft Excel](https://img.shields.io/badge/Excel%20Online-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Microsoft Teams](https://img.shields.io/badge/Microsoft%20Teams-6264A7?style=for-the-badge&logo=microsoftteams&logoColor=white)

---

## 🔄 Workflow Architecture

```text
[ Microsoft Form ] ──► [ Power Automate Trigger ]
                                │
                                ▼
                     [ Get Response Details ]
                                │
                                ▼
                   ┌─── Urgency == "High"? ───┐
                   │                          │
                 [Yes]                       [No]
                   │                          │
                   ▼                          ▼
     Log to Excel ("Escalated")   Log to Excel ("Pending")
                   │                          │
                   ▼                          ▼
     Teams Flow Bot Alert (High)  Teams Flow Bot Alert (Standard)
```

---

## ✨ Key Features

- **Automated Data Logging:** Dynamically maps Form response tokens (`Submission time`, `Requester Name`, `Requester Email`, `Category`, `Urgency`, `Description`) directly into a structured Excel table (`RequestsTable`).
- **Conditional Routing:** Evaluates the request's urgency level in real time to assign either an **`Escalated`** (`High`) or **`Pending`** (`Low`/`Medium`) status tag.
- **Instant Notifications:** Delivers formatted **Microsoft Teams Flow bot** alerts with dynamic request details to the appropriate chat, achieving **2–4 second** end-to-end runtimes.
- **Troubleshooting & Adaptation:** Initially configured with the `Mail (V3)` connector, which returned `Unauthorized` errors due to tenant-level security policies. Pivoted the notification layer to the **Microsoft Teams Flow bot**, resolving the restriction while keeping alerts real-time.

---

## 📸 Project Screenshots

### 1. Power Automate Flow Canvas
<!-- Drag and drop your flow diagram screenshot below this line -->


### 2. Centralized Excel Database (`Service Request Log.xlsx`)
<!-- Drag and drop your cleaned Excel table screenshot below this line -->


### 3. Microsoft Teams Flow Bot Alerts
<!-- Drag and drop your Teams chat alert screenshot below this line -->


### 4. Verified Run History
<!-- Drag and drop your Succeeded run history screenshot below this line -->


---

## 📦 How to Import & Reuse

1. Download the exported **`.zip`** flow package from this repository.
2. Open [Power Automate](https://make.powerautomate.com/) → **My flows** → **Import** → **Import Package (Legacy)**.
3. Upload the `.zip` file and set **Import Setup** to **Create as new**.
4. Re-link the connections (**Microsoft Forms**, **Excel Online (Business)**, and **Microsoft Teams**) to your own Microsoft 365 account and save.
