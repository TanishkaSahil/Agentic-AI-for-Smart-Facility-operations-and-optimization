# 🏢 FacilityOps AI

> **Autonomous Intelligence for Modern Facility Operations**

An intelligent, multi-agent facility management platform designed to automate real-time monitoring, predictive maintenance, energy optimization, space utilization, and security workflows through autonomous AI agents.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Single Page Application](https://img.shields.io/badge/Architecture-SPA-0EA5E9?style=for-the-badge)](https://developer.mozilla.org/en-US/docs/Glossary/SPA)
[![Status](https://img.shields.io/badge/Status-Completed-10B981?style=for-the-badge)](#-project-status)

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Key Capabilities](#-key-capabilities)
- [AI Agent Ecosystem](#-ai-agent-ecosystem)
- [Platform Modules](#-platform-modules)
- [Authentication & Access](#-authentication--access)
- [Schedule Management](#-schedule-management)
- [Settings & Configuration](#-settings--configuration)
- [Design System](#-design-system)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Project Status & Roadmap](#-project-status--roadmap)
- [Development Milestones](#-development-milestones)
- [Demo Note](#-demo-note)

---

## 🔍 Overview

Modern commercial facilities generate immense volumes of telemetry data from HVAC systems, smart meters, occupancy sensors, and security cameras. Managing these systems manually leads to reactive maintenance delays, excessive energy consumption, and high operational overhead.

**FacilityOps AI** bridges this gap by introducing a multi-agent autonomous framework. The platform continuously monitors building telemetry, diagnoses anomalies before equipment failures occur, sheds energy peak loads dynamically, and streamlines work order scheduling—all inside a responsive, modern Single Page Application (SPA).

---

## ✨ Key Capabilities

| Capability | Description |
| :--- | :--- |
| **🤖 Autonomous AI Agents** | 4 specialized AI operators (Energy, Maintenance, Occupancy, Security) analyzing live telemetry. |
| **⚡ Real-Time Telemetry** | Interactive KPI metrics, 7-day/30-day SVG performance charts, and console logs. |
| **🛠️ Predictive Maintenance** | Automated Fault Detection & Diagnostics (FDD) with work order dispatch triggers. |
| **👥 Space & Energy Analytics** | Demand-controlled ventilation, zone density heatmaps, and carbon footprint tracking. |
| **📅 Operating Rotas & Schedules** | Interactive schedule manager with category filters, status workflows, and persistence. |
| **⚙️ Platform Configuration** | Workspace settings, theme mode preferences, notification rules, and agent toggles. |
| **🔐 Local Authentication** | Lightweight login/sign-up modal flow protecting console workspace access. |
| **🌙 Deep Slate Design System** | Dual Light/Dark mode, responsive grid, smooth animations, and IBM Maximo / Siemens inspired aesthetics. |

---

## 🤖 AI Agent Ecosystem

FacilityOps AI deploys four dedicated autonomous agents designed for targeted building automation:

```
                  ┌─────────────────────────────────────────┐
                  │          FacilityOps AI Brain           │
                  └────────────────────┬────────────────────┘
                                       │
        ┌──────────────────┬───────────┴───────────┬──────────────────┐
        ▼                  ▼                       ▼                  ▼
┌───────────────┐  ┌───────────────┐       ┌───────────────┐  ┌───────────────┐
│ ⚡ Energy     │  │ 🔧 Maintenance│       │ 👥 Occupancy  │  │ 🛡️ Security   │
│ Agent         │  │ Agent         │       │ Agent         │  │ Agent         │
└───────────────┘  └───────────────┘       └───────────────┘  └───────────────┘
```

### ⚡ Energy Agent
- **Function**: Autonomous HVAC setback tuning & chiller staging.
- **Impact**: Throttles non-critical loads during grid peak hours, reducing energy costs and CO₂ emissions.

### 🔧 Maintenance Agent
- **Function**: Predictive Fault Detection & Diagnostics (FDD).
- **Impact**: Flags abnormal vibration and temperature degradation early to auto-dispatch priority tickets.

### 👥 Occupancy Agent
- **Function**: Real-time zone density tracking & demand ventilation.
- **Impact**: Dynamically calculates room headcounts to adjust fresh air intake and reduce wasted HVAC airflow.

### 🛡 Security Agent
- **Function**: Surveillance inspection & access point monitoring.
- **Impact**: Detects tailgating at access turnstiles, tracks open doors, and logs security perimeter events.

---

## 🖥️ Platform Modules

The platform features 13 integrated functional views accessible via the sidebar navigation:

| Module | Icon | Primary Responsibility |
| :--- | :---: | :--- |
| **Overview** | 📊 | High-level facility metrics summary and quick action cards. |
| **Dashboard** | 📈 | Main operational command center with live interactive charts and agent console output. |
| **AI Agents** | 🤖 | Dedicated agent control views for Energy, Maintenance, Occupancy, and Security. |
| **Modules** | 🧩 | Central hub managing active platform feature extensions and integration status. |
| **Work Orders** | 📝 | Ticket management interface tracking maintenance dispatch, priority, and completion status. |
| **Assets** | 🏢 | Equipment inventory repository detailing asset health, location, and maintenance history. |
| **Monitoring** | 📡 | Live sensor stream telemetry for HVAC, electrical meters, and environmental channels. |
| **Analytics** | 📉 | Long-term performance trends, energy utility costs, and carbon reduction analytics. |
| **Reports** | 📄 | Automated audit logs, compliance summaries, and exportable operational reports. |
| **Alerts** | ⚠️ | Real-time security, maintenance, and energy spike alert management feed. |
| **Schedules** | 📅 | Interactive schedule manager for maintenance, inspections, cleaning, and security rotas. |
| **Integrations** | 🔌 | 3rd party BMS endpoints, IoT gateways, and smart meter connection configuration. |
| **Settings** | ⚙️ | Workspace parameters, appearance mode preferences, notification toggles, and user sessions. |

---

## 🔐 Authentication & Access

FacilityOps AI includes a lightweight frontend authentication system:

- **Login & Sign Up Modals**: Seamless overlay modals for user sign-in and new account registration.
- **Protected Workspace Flow**: Unauthenticated users trying to launch console tools receive sign-in prompts.
- **Session State**: Manages logged-in user profile attributes (Name, Email, Initials Avatar, Role) using `localStorage`.
- **Top Bar & Settings Integration**: Active user avatar displays dynamically in top navigation and the Settings panel with instant Log Out support.

---

## 📅 Schedule Management

The **Schedules** module provides a complete facility operations calendar interface:

- **Schedule Categories**: Maintenance, Inspection, Security, Energy Monitoring, Cleaning, System Checks.
- **Add / Edit Modal**: Interactive modal for creating and updating tasks with title, category, date, start/end times, location area, recurrence frequency, and status.
- **Status Workflow**: Tracks progress through *Scheduled*, *In Progress*, *Completed*, and *Cancelled* states with one-click status cycling.
- **Search & Filter**: Real-time filtering by category dropdown, status dropdown, and keyword search input.
- **Local Persistence**: Schedules automatically persist state across page refreshes via `localStorage`.

---

## ⚙️ Settings & Configuration

The **Settings** panel organizes facility parameters into 6 structured cards:

1. **General Settings**: Organization/workspace name, default location, system time zone, and instant save banner.
2. **Appearance & Theme**: Dual Light/Dark mode toggle synced with the main topbar button, high-contrast toggle, and compact density settings.
3. **Notifications & Alerts**: Preferences for email digests, maintenance alerts, energy spikes, security alerts, and system health notifications.
4. **AI Agent Preferences**: Individual autonomous control toggles for Energy, Maintenance, Occupancy, and Security agents.
5. **Workspace & Facility Preferences**: Occupancy monitoring, predictive maintenance modes, automatic alerts, and telemetry data sampling frequencies (5s, 15s, 60s).
6. **Account & Active Session**: Active user profile badge, local session status indicator, sign-in launcher, and logout session button.

---

## 🎨 Design System

Built from scratch with Vanilla CSS using CSS Custom Properties (`--color-primary`, `--color-accent`, etc.):

- **Palette**: Deep Navy (`#1B3D6F`) & Sky Blue (`#0EA5E9`) theme inspired by Honeywell Forge, Schneider Electric, and Siemens.
- **Typography**: Clean hierarchy utilizing Google Fonts (`Inter` for UI text, `JetBrains Mono` for telemetry logs).
- **Responsive Layout**: Fluid sidebar navigation that turns into an off-canvas drawer on mobile screens (<992px).
- **Micro-Animations**: Hover card elevation, pulsing status dots, and smooth view transitions.

---

## 🛠️ Tech Stack

| Technology | Purpose |
| :--- | :--- |
| **HTML5** | Semantic structure, accessibility markup, and SVG iconography. |
| **CSS3** | Vanilla CSS layout grid, custom properties, glassmorphism effects, dark mode styles. |
| **JavaScript (ES6+)** | Single Page Application view router, DOM manipulation, charts, and interactive state. |
| **localStorage API** | Lightweight client-side persistence for themes, user auth sessions, settings, and schedules. |
| **Node.js `http`** | Zero-dependency local development server script (`server.js`). |

---

## 📂 Project Structure

```
facilityops-ai-team-d-main/
│
├── index.html        # Public Landing Page & Get Started Gateway
├── dashboard.html    # Main FacilityOps AI Single Page Application Console
├── style.css        # Unified Design System & Responsive Stylesheet
├── script.js        # Core SPA Router, Agent State, Charts, & Module Logic
├── server.js        # Native Node.js Static File Server
└── README.md        # Comprehensive Project Documentation
```

---

## 🚀 Getting Started

### Option 1: Direct Browser Launch
Simply double-click `index.html` or open it directly in any modern web browser.

### Option 2: Local Node.js Server
If you prefer running via a local server:

```bash
# Launch native static server
node server.js
```
Then open `http://localhost:3000` in your web browser.

---

## 📊 Project Status & Roadmap

### 🟢 Current Status
- ✅ **Frontend Architecture**: Complete Single Page Application (SPA) with 13 functional view modules.
- ✅ **AI Agents**: Operational interfaces for Energy, Maintenance, Occupancy, and Security agents.
- ✅ **Authentication**: Local login/signup flow with user session state.
- ✅ **Settings & Schedules**: Completed settings configuration grid and interactive schedules manager.
- ✅ **Design System**: Fully responsive dual Light/Dark theme.

### 🔄 Roadmap & Future Phases
- 🔄 **Backend API Integration**: Connect REST/GraphQL endpoints for live agent telemetry.
- 🔄 **Database Connectivity**: Persist multi-tenant workspace data and historical audit logs.
- 🔄 **Live Sensor Telemetry**: WebSocket integration for real-time HVAC and smart meter IoT streams.
- 🔄 **Advanced AI Automation**: Machine learning model endpoints for anomaly scoring.

---

## 📄 Development Milestones

<details>
<summary><strong>View Milestone History</strong></summary>

<br>

### 📅 Week 4 Milestone
- Implemented Login & Sign Up modal authentication flow and workspace access protection.
- Built the 6-card Settings configuration section with theme sync and local storage persistence.
- Built the complete Schedule management module with CRUD actions, search filters, and status badges.
- Updated sidebar status area to display all 4 operational AI agents (Energy, Maintenance, Occupancy, Security).

### 📅 Week 3 Milestone
- Developed core module views: Work Orders, Assets, Monitoring, Analytics, Reports, and Alerts.
- Implemented interactive SVG performance charts and live console simulation logs.
- Polished responsive grid layouts, card elevations, and status indicators.

### 📅 Week 2 Milestone
- Established initial SPA navigation router and sidebar menu.
- Built Dashboard layout, AI Agent interfaces, and core design tokens.

</details>

---

## ⚠️ Demo Note

> **Note**: This application is a demonstration submission for the **FacilityOps AI Platform (Team D)** showcase. It features a complete, interactive frontend user experience powered by client-side state management and local storage.

---

<div align="center">

**Built with ⚡ by Team D**

*Agentic FacilityOps AI Technologies, Inc. • Demo Submission*

</div>
