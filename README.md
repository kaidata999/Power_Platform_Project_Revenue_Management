# End-to-End Power Platform Solution – Power Apps · SharePoint · Power Automate · Power BI
 
A hands-on project showing how the Microsoft Power Platform tools work together as **one business application**:
 
- a **Canvas App** for data entry and editing,
- **SharePoint Online Lists** as the backend,
- **Power Automate** for orchestration,
- **Power BI** for reporting, embedded back into the app.
 
> **Note:** This project was built as part of a Power Platform training program, using dummy data. The original app package and screenshots were not retained, so this repository documents the **solution design, architecture and key techniques**.
 
---
 
## Key Capabilities
 
- Multi-screen **Canvas App** design (Home, Registration, Edit)
- **Collections** used as a staging layer for user-entered data
- **Business logic** in Power Fx: validation and calculated fields
- **Dependent (cascading) dropdowns** and dynamic UI behavior
- **Role-based control** through admin authentication logic
- **SharePoint List** as the system of record
- **Power BI dataset** and measures built on the SharePoint data
- **Power BI dataset refresh triggered from the app** through Power Automate
 
---
 
## Technology Stack
 
| Layer | Technology |
|---|---|
| Frontend | Power Apps (Canvas App) |
| Backend | SharePoint Online Lists (created from Excel) |
| Authentication & security | Microsoft 365 – Office 365 Users connector, role-based UI logic |
| Data staging | Power Apps Collections |
| Automation | Power Automate |
| Analytics & reporting | Power BI (embedded with the Power BI tile control) |
 
---
 
## Architecture
 
The solution keeps **data entry, data storage, data processing and analytics** in separate layers, so data only moves in controlled steps and reports stay close to real time.
 
```
                    ┌──────────────────────────── Power Apps (Canvas) ────────────────────────────┐
                    │                                                                              │
   User ──▶  Registration Screen ──▶ Collection (staging) ──▶ validation + calculations           │
                    │                                              │                               │
                    │                                   Admin check passed?                       │
                    │                                              │ yes                           │
                    │                                              ▼                               │
                    │                                     Patch() ──────────────────────▶ SharePoint List
                    │                                                                     (system of record)
   User ──▶  Edit Screen ──▶ select record ──▶ update ──▶ Patch() ──────────────────────▶        │
                    │                                                                              │
   User ──▶  Home Screen ◀── Power BI tile ◀── Power BI dataset ◀───────────────────── SharePoint │
                    │              ▲                                                               │
                    │   "Refresh" button ──▶ Power Automate ──▶ Refresh a dataset                 │
                    └──────────────────────────────────────────────────────────────────────────────┘
```
 
### App screens
 
| Screen | Purpose |
|---|---|
| **Home** | Shows the Power BI dashboard (Power BI tile) built on the SharePoint data, plus a button to refresh the dataset |
| **Registration** | Captures new records into a **collection** first; after validation and the admin check, pushes them to SharePoint with `Patch()` |
| **Edit** | Lets users find and update existing records |
 
---
 
## Design Patterns
 
### 1. Staging pattern with Collections
User input goes into an **in-memory collection** first instead of being written straight to SharePoint. This makes it possible to:
- review, validate and calculate before anything is saved;
- submit several records in one controlled step;
- make sure **invalid or partial data never reaches SharePoint**.
 
### 2. Controlled writes with `Patch()`
`Patch()` writes to SharePoint only after validation and authorization pass. It inserts new records and updates existing ones while keeping full control over which fields are written.
 
### 3. Business logic at the application layer
- **Calculated fields** are computed in Power Fx and **disabled in the form**, so users cannot override business rules.
- **Type conversions** (text → number, text → date, etc.) happen **before persistence**, so SharePoint column types stay consistent.
- **Dependent dropdowns**: the options in one dropdown are filtered by the value selected in another.
 
### 4. Reporting refresh decoupled from the UI
Power BI cannot write back to SharePoint, and a scheduled refresh can lag behind new entries. A **Power Automate flow** started from a Power Apps button calls **Refresh a dataset**, so users see new data on demand. The app never needs to know how the refresh works.
 
---
 
## Security & Governance
 
| Area | Approach |
|---|---|
| **Access control** | End users can only enter data; admin users have SharePoint write access |
| **Admin authentication** | Admin password validation in the app gates write operations; user identity comes from the Office 365 Users connector |
| **No direct writes** | Users never write to SharePoint directly; all writes go through controlled `Patch()` operations |
| **Data integrity** | Calculated fields enforced in the app, type conversions before saving, and no partial or invalid records persisted |
 
> In this demo, admin checks are done in the app for simplicity. In production I would base admin rights on **Entra ID (Azure AD) security groups** or SharePoint permission levels, rather than a password in the app, and keep secrets out of Power Fx formulas.
 
---
 
## Power BI
 
- **Data source:** the SharePoint List.
- **Dataset:** a model with DAX **measures** for the KPIs shown on the dashboard.
- **Embedding:** the dashboard appears on the app's Home screen through the **Power BI tile** control.
- **Refresh:** started from the app through Power Automate, in addition to any scheduled refresh.
 
---
 
## Concepts Covered
 
| Question | Answer |
|---|---|
| Temporary in-memory store for user-entered data | Power Apps **Collection** |
| Insert or update records in an external data source | **`Patch()`** |
| Power Automate's role here | Triggering Power BI refresh, orchestrating workflows across services, scheduled / event-based automation |
| Why calculated fields are disabled in forms | To stop users from overriding business logic |
| Can Power BI write back to SharePoint? | **No.** Write-back goes through Power Apps or Power Automate |
| Power BI data sources used in Power Platform | SharePoint List, Dataverse, Azure SQL Database |
| Purpose of the Power BI tile control | Display Power BI dashboard visuals inside Power Apps |
| Store temporarily, then persist | **Staging pattern** |
| SharePoint as a data layer | Can be a system of record, supports column-level data types, integrates natively with Power Apps and Power BI |
 
---
 
## Future Enhancements
 
- Replace password-based admin logic with **Entra ID security groups** or SharePoint permission levels
- Move the backend to **Dataverse** for relational data, security roles and better delegation
- Add **error handling** to `Patch()` (`IfError`, `Notify`) and a Try / Catch scope in the refresh flow
- Package the app, flow and connection references into a **Solution** and promote it Dev → Test → Prod with environment variables
- Add **row-level security** to the Power BI dataset
 
---
 
## Tech Stack
 
`Power Apps (Canvas)` · `Power Fx` · `SharePoint Online` · `Power Automate` · `Power BI` · `Microsoft 365`
 
