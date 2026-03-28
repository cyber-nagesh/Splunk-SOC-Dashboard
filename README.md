# 🔐 Splunk SOC Monitoring Dashboard

## 📌 Project Overview
Built a fully functional SOC Monitoring Dashboard using Splunk Enterprise 10.2 on Ubuntu Linux inside VirtualBox, analyzing real system logs and detecting security threats.

## 🛠️ Tools Used
- Splunk Enterprise 10.2
- Ubuntu Linux
- Oracle VirtualBox

## 📊 Dashboard Panels
- Authentication Activity Timeline
- Failed Login Attempts Detection
- Security Denied Events
- Events by Host Analysis

## 📈 Results
- 51,583 system log events analyzed
- 38,720 events detected in March 2026
- 26 failed login attempts identified
- 354 authentication events monitored

## 📸 Screenshots
![SPlunk Dashboard](https://github.com/user-attachments/assets/5666b1e4-2154-4caa-87dc-851d09908481)
![Syslog](https://github.com/user-attachments/assets/c9c36322-d126-472d-8513-5a684dbafb21)
![Auth log](https://github.com/user-attachments/assets/96bc0121-5dc9-4911-8f36-14ca8ef6f6ac)
![soc1](https://github.com/user-attachments/assets/5da94e2e-8591-4503-a0bf-23d6fc9d6e8b)


## 🔍 SPL Queries Used
```
index=main source="/var/log/syslog"
index=main source="/var/log/auth.log" failed
source="/var/log/auth.log" | timechart count span=1h
source="/var/log/syslog" DENIED | timechart count span=1h
```

## ⚡ Challenges & Fixes
- wget missing → Installed via apt
- Root access blocked → Added --run-as-root flag
- Zero log results → Configured auth.log as monitored source
- No visualizations → Switched from stats to timechart command
