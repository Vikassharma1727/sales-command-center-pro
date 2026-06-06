# 📊 Sales Command Center Pro

> **Enterprise Sales Intelligence & Tele-Calling Web App** — Built on Google Apps Script

![Status](https://img.shields.io/badge/Status-Live-brightgreen)
![Platform](https://img.shields.io/badge/Platform-Google%20Apps%20Script-blue)
![Data](https://img.shields.io/badge/Dataset-72%2C000%2B%20Rows-red)
![Tabs](https://img.shields.io/badge/Modules-6%20Tabs-orange)
![Made by](https://img.shields.io/badge/Made%20by-Vikas%20Sharma-purple)

---

## 📌 Overview

A full-stack, role-based sales intelligence web application built entirely on **Google Apps Script + Google Sheets**. Processes 72,000+ rows of sales data entirely on the frontend (no server aggregation) — delivering real-time insights, live tele-calling scripts, gap analysis, inventory health tracking, and party retention status across 6 powerful modules.

---

## 🗂️ 6 Modules

### ☎️ 1. Tele-Calling Action Center
> The most powerful module — turns raw sales data into live phone call scripts

- All clients sorted by **risk level** (High / Warning / Stable)
- Click any client → **Live AI pitch script** auto-generated
- Script shows top 20 running items the client is missing
- **Live inventory stock** synced from stock sheet
- Highlights products never ordered + products out of stock for 30+ days

### 📊 2. Monthly & MoM Sales
- Full party-wise monthly sales table (Financial Year view)
- **Month-on-Month trend** — 💹 growth or 🔻 decline with % change
- Filter by Salesperson, Party, Month
- CSV export with one click

### 📈 3. Sales Analytics (Admin Only)
- Top 10 Parties bar chart
- Sales distribution pie chart by rep
- Monthly top performers — Parties, Products, Salespersons

### 🔍 4. Gap Analysis (Party-wise)
- Select any party + number of days
- See exactly which products they **BOUGHT** vs **NOT BOUGHT**
- Export gap report to CSV

### 👥 5. Retention Status
- Select salesperson + months to analyze
- See which parties are **Active** vs **Inactive / Dropped**
- Month-by-month breakdown per party

### 📦 6. Dead Stock Alerts (Admin Only)
- Products not sold within selected date range
- **🚨 Dead Stock** (90+ days) vs **⚠️ Slow Moving** classification
- Adjustable threshold input
- Export dead stock list to CSV

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🔐 **Role-Based Login** | Admin vs MR — each user sees only their data |
| ⚡ **Frontend Aggregation** | 72,000+ rows processed in JS — zero server load |
| 📅 **Per-Tab Date Filters** | Each module has independent date range + FY reset |
| 📞 **Live Pitch Scripts** | Auto-generated calling scripts with live stock data |
| 📊 **Chart.js Visualizations** | Bar, Doughnut charts with data labels |
| 📥 **CSV Export** | Every module has one-click Excel-ready export |
| 🏦 **Inventory Sync** | Live stock quantities pulled from stock sheet |
| ⚠️ **Risk Classification** | 🚨 High Risk / ⚠️ Warning / 🟢 Stable — auto-calculated |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | HTML5, CSS3, JavaScript (ES6) |
| **Charts** | Chart.js + ChartDataLabels plugin |
| **Backend** | Google Apps Script (V8 Engine) |
| **Database** | Google Sheets (72,000+ rows — Sheet1 + Stock Sheet) |
| **Auth** | Custom username/password login with role system |
| **Architecture** | Raw rows fetched once → all filtering in frontend JS |

---

## 🏗️ Architecture

```
Google Sheets (Sheet1 — Sales Data)
         ↓
Google Apps Script (doGet + checkLogin + getSalesData)
         ↓
Frontend JS — processData() filters by date range
         ↓
6 Tab Modules render independently with own date filters
```

**Smart Design Decision:** All aggregation happens in browser JS — server only sends raw rows once. This makes date-range changes instant without any new server calls.

---

## 📈 Business Impact

- ✅ **Sales team calls smarter** — live pitch scripts reduce cold call failures
- ✅ **Zero dead stock surprises** — inventory health visible at a glance
- ✅ **Party retention tracked** — managers see dropped clients before it's too late
- ✅ **MoM trends visible** — growth and decline caught instantly
- ✅ **Role isolation** — MRs see only their data, Admins see everything

---

## 👨‍💻 Developer

**Vikas Sharma** — MIS Executive & Data Automation Specialist

- 🌐 Portfolio: [17vikasprofile.netlify.app](https://17vikasprofile.netlify.app)
- 💼 LinkedIn: [linkedin.com/in/vikas-sharma-84a157197](https://linkedin.com/in/vikas-sharma-84a157197)
- 📧 Email: 17vikas2001@gmail.com

---

> *This repository contains project documentation only. Source code is proprietary.*
