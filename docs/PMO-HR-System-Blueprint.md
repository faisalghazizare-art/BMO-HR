# HR PMO Tracking System — System Design & Implementation Blueprint

**Version:** 1.0
**Prepared for:** HR PMO Development Team
**Scope:** Centralized PMO portfolio & execution tracking platform for HR projects
**Business areas in scope:** HR Operations · Employees Governance & Compliance · Government Relations

---

## Table of Contents

1. [Recommended System Architecture](#1-recommended-system-architecture)
2. [Recommended Technology Stack](#2-recommended-technology-stack)
3. [Proposed Modules and Navigation](#3-proposed-modules-and-navigation)
4. [Detailed Screen-by-Screen Design](#4-detailed-screen-by-screen-design)
5. [Detailed Database Schema](#5-detailed-database-schema)
6. [Workflow and Automation Logic](#6-workflow-and-automation-logic)
7. [Dashboard Design](#7-dashboard-design)
8. [User Roles and Permissions](#8-user-roles-and-permissions)
9. [Reporting Design](#9-reporting-design)
10. [UI/UX Recommendations](#10-uiux-recommendations)
11. [Implementation Roadmap in Phases](#11-implementation-roadmap-in-phases)
12. [Risks, Assumptions, and Recommendations](#12-risks-assumptions-and-recommendations)

---

## 1. Recommended System Architecture

### 1.1 Architectural Style

A **3-tier web application** with clear separation of concerns — deliberately a modular monolith, not microservices. The domain is bounded (single HR PMO, three functions, tens of users), so a well-structured monolith is cheaper to build, deploy and operate, and can be split later.

```
TIER 1 — PRESENTATION (Browser, internal network)
  SPA (React): Dashboard · Master Tracker · Gantt · Forms
        |  HTTPS / REST (JSON) + JWT
TIER 2 — APPLICATION / API (Node.js + Express or .NET)
  Auth&RBAC | Projects | Tasks&Workplan | Risks&Issues | KPI/Reporting
  Business rules · Roll-up engine · RAG engine · Notifications
        |  SQL (parametrised) / ORM
TIER 3 — DATA (PostgreSQL)
  Relational core · Reference tables · Audit log · Views
  + File store (attachments) · + Scheduler (cron jobs)
```

### 1.2 Front-End Structure
- **SPA** built with React + TypeScript.
- Feature-based folders: `dashboard/`, `projects/`, `tasks/`, `risks/`, `reports/`, `admin/`, `shared/`.
- **State:** React Query (server cache) + light local state (Zustand/Context). No heavy Redux.
- **Routing:** client-side with route guards tied to RBAC.
- Charts via Recharts/ECharts; Gantt via a dedicated component.

### 1.3 Back-End Structure
- **Layered API:** Controllers → Services (business logic) → Repositories → DB.
- Modules align to functional domains, each owning its REST endpoints and rules.
- **Cross-cutting services:** auth/RBAC, audit logging, completion roll-up engine, RAG auto-status engine, scheduler for overdue detection & notifications.
- **API:** RESTful JSON, versioned (`/api/v1/...`), stateless, JWT bearer tokens.

### 1.4 Database Design Approach
- **Relational, normalised to 3NF** (Projects → Tasks → Risks, many lookups, roll-ups). PostgreSQL.
- **Reference/lookup tables** for all enumerations — admin-configurable, referential integrity.
- **Surrogate keys** + human-readable business codes (e.g. `HRO-2026-014`).
- **Association table** for many-to-many team membership.
- **SQL views** for dashboard/reports; **append-only audit table**.

### 1.5 Hosting / Deployment
- Internal corporate network / private cloud (Azure App Service, AWS ECS, or on-prem Nginx + Node).
- Nginx reverse proxy → app server(s) → managed PostgreSQL.
- Dockerised; `docker-compose` for dev, orchestrated for prod.
- Behind corporate SSO (SAML/OIDC via Entra ID); VPN/intranet-restricted.
- Daily DB backups + PITR; DEV → UAT → PROD promotion via CI/CD.

### 1.6 Scalability Considerations
| Concern | Approach |
|---|---|
| More functions/departments | Function is a reference row — add rows, no schema change |
| More users / concurrency | Stateless API → horizontal scale; DB read replicas |
| Reporting load | Materialised views + scheduled refresh; read replica |
| New modules (budget, procurement) | Extract module into service when needed |
| Integrations (SSO, email, Teams) | Adapter/service layer isolates external calls |
| Data growth | Partition audit tables by year; archive closed projects |
| Localisation | i18n framework; reference labels per-locale |

---

## 2. Recommended Technology Stack

| Layer | Recommended | Rationale / Alternative |
|---|---|---|
| Front-end | React 18 + TypeScript | Mature, large talent pool. Alt: Angular |
| UI components | MUI or Ant Design | Rich tables, forms, date pickers |
| Charts | Recharts or Apache ECharts | ECharts stronger for dense dashboards |
| Gantt | frappe-gantt / dhtmlx-gantt / svar-gantt | Purpose-built timeline |
| Data grid | AG Grid (Community) or MUI DataGrid | Sorting/filtering/grouping/virtual scroll |
| State/data | React Query + Zustand | Server cache + minimal local state |
| Back-end | Node.js + Express + TypeScript | One language across stack. Alt: .NET 8 / FastAPI |
| ORM | Prisma (Node) or EF Core (.NET) | Type-safe access, migrations |
| Database | PostgreSQL 15+ | Best-in-class relational, views, JSON |
| Auth | OIDC/SAML via Entra ID + JWT | SSO; fallback local auth (bcrypt) |
| File storage | Azure Blob / S3 / local volume | Attachments |
| Scheduler | node-cron / Hangfire / Quartz | Overdue + notification jobs |
| Notifications | SMTP email (+ optional Teams webhook) | Teams as future phase |
| Reporting/export | ExcelJS + PDF lib (Puppeteer/PDFKit) | Excel & PDF exports |
| CI/CD | GitHub Actions / Azure DevOps | Automated build/test/deploy |
| Containerisation | Docker | Consistent environments |

> **Recommendation:** React + TypeScript SPA, Node/Express (TypeScript) API, PostgreSQL, Docker on corporate private cloud behind SSO.

---

## 3. Proposed Modules and Navigation

### 3.1 Modules
1. Dashboard (portfolio KPIs & visuals)
2. Master Projects Tracker (portfolio grid + Gantt)
3. Project Detail (single project 360° view)
4. Tasks / Workplan (per-project tasks, milestones, deliverables)
5. Risks / Issues / Action Log
6. Reports (operational & executive)
7. Administration (users, roles, reference tables)

### 3.2 Global Navigation (left sidebar)
```
HR PMO
  Dashboard
  Projects (Tracker)
  My Tasks
  Risks & Issues
  Reports
  ---
  Administration  (Admin only)
  ---
  Function filter: [HR Ops][Gov&Comp][Gov Rel]
Top bar: Global search · Function filter · Notifications · User menu
```

### 3.3 Navigation Flow
```
Login (SSO)
  -> Dashboard --click KPI/widget--> filtered Master Tracker
  -> Master Tracker (grid + Gantt toggle) --click project--> Project Detail
       tabs: Overview | Workplan/Tasks | Risks & Issues | Timeline (Gantt) | Team & History
  Reports -> select report -> parameter panel -> results -> export (Excel/PDF)
  Administration -> Users | Roles | Reference Tables
```

### 3.4 Primary User Journeys
- **PMO Owner — weekly review:** Dashboard → filter "Delayed + Red" → open each → check slippage → escalate risk → export Delayed Projects Report.
- **Project Owner — status update:** My Tasks → update task % and status → system rolls up completion → add risk → save (Last Update auto-set).
- **Executive — read-only:** Dashboard → drill into "Projects by Function" → open a project overview.
- **Admin — onboarding:** Administration → add user → assign role & function scope → add reference value.

---

## 4. Detailed Screen-by-Screen Design

Legend: **R** = Required, **O** = Optional, **Calc** = system-calculated (read-only), **Ref** = dropdown from reference table.

### 4.1 Login / SSO
- **Purpose:** authenticate via corporate SSO; fallback local login.
- **Fields:** SSO button; (fallback) Username **R**, Password **R**.
- **Actions:** `Sign in with Corporate ID`, `Sign in`.

### 4.2 Dashboard
Covered in Section 7. Actions: date/function filters, drill-through, `Export dashboard (PDF)`.

### 4.3 Master Projects Tracker (portfolio grid)
- **Purpose:** one consolidated, filterable, sortable view of every project; toggle to Gantt.
- **Layout:** Toolbar (search, filters, view toggle, +New) → virtualised data grid → optional Gantt panel.

| Column | Type | Notes |
|---|---|---|
| Project Code | text (Calc) | e.g. `HRO-2026-014` |
| Project Name | text | link → Project Detail |
| Function | Ref | HR Ops / Gov&Comp / Gov Rel |
| Owner | Ref (user) | |
| Team Lead | Ref (user) | |
| Sponsor | Ref (user) | |
| Start Date | date | |
| Target End Date | date | |
| Duration | Calc | days/weeks between dates |
| Status | status chip (Ref) | |
| RAG | RAG chip (Ref) | colour-coded |
| Phase | Ref | current lifecycle phase |
| Completion % | Calc | progress bar, rolled up from tasks |
| Next Milestone | text/Calc | next incomplete milestone + date |
| Open Risks | Calc | count badge |
| Last Update | date (Calc) | |

- **Filters:** Function, Status, RAG (multi), Owner, Team Lead, Phase, Date range, "Overdue only", "Due this month", free-text search.
- **Actions:** `+ New Project`, `Open`, `Export to Excel`, `Toggle Gantt`, column show/hide, save filter as view, bulk `Change Status` (Admin/PMO).
- **Grouping:** group-by Function / Owner / Status.

### 4.4 Project Detail (tabbed)

**Tab 1 — Overview** (Create/Edit project form)

| Field | Type | Req | Notes |
|---|---|---|---|
| Project Code | text (Calc) | — | auto-generated on save |
| Project Name | text | R | |
| Function / Category | Ref dropdown | R | drives the code prefix |
| Business Objective / Description | textarea | R | |
| Project Sponsor | user dropdown | R | |
| Project Owner | user dropdown | R | |
| Team Lead | user dropdown | R | |
| Team Members | multi-select (users) | O | |
| Start Date | date | R | |
| Target End Date | date | R | must be ≥ Start Date |
| Project Duration | Calc | — | derived |
| Project Status | status (Ref) | R | default Not Started |
| RAG Status | RAG (Ref) | Calc/override | auto by rule, manual override w/ reason |
| Current Phase | Ref | O | Initiation…Closure |
| Completion % | Calc | — | rolled up from tasks |
| Next Milestone | Calc | — | earliest incomplete milestone |
| Key Deliverable / Current Focus | text | O | |
| Key Risks / Issues | Calc summary | — | top open risks |
| Last Update Date | date (Calc) | — | set on any save |
| Comments / Remarks | textarea | O | |

- **Actions:** `Save`, `Save & Close`, `Cancel`, `Change Status`, `Put On Hold`, `Complete Project`, `Delete` (Admin), `Add Task`, `Add Risk`.
- **Validation:** End ≥ Start; cannot set Completed while tasks remain incomplete (warn/confirm); required fields enforced.

**Tab 2 — Workplan / Tasks** → see 4.5
**Tab 3 — Risks & Issues** → see 4.6
**Tab 4 — Timeline (Gantt)** → project + task bars, dependencies, milestones as diamonds, today line.
**Tab 5 — Team & History** → team roster, audit trail (field, old→new, user, timestamp), comments feed.

### 4.5 Tasks / Workplan (per project)
- **Purpose:** manage tasks, milestones, deliverables under a project; drives roll-up.
- **Layout:** hierarchical grid grouped by Milestone/Workstream; inline add/edit; "+ Task" and "+ Milestone".

| Field | Type | Req | Notes |
|---|---|---|---|
| Task ID | text (Calc) | — | e.g. `T-00231` |
| Project | Calc/link | — | inherited |
| Parent Milestone / Workstream | Ref/self-link | O | groups tasks |
| Task / Deliverable Name | text | R | |
| Task Description | textarea | O | |
| Task Owner | user dropdown | R | |
| Supporting Team / Dept | text/Ref | O | |
| Start Date | date | R | |
| End Date | date | R | ≥ Start |
| Status | status (Ref) | R | default Not Started |
| Completion % | number 0–100 | R | drives roll-up |
| Dependency / linked task | task dropdown | O | predecessor |
| Priority | Ref | O | Low/Med/High/Critical |
| Issue / Blocker flag | boolean | O | flags project attention |
| Weight | number | O | default 1, for weighted roll-up |
| Comments / Remarks | textarea | O | |

- **Actions:** `Add Task`, `Add Milestone`, `Edit`, `Delete`, `Mark Complete`, `Convert to Milestone`, bulk `Set Status`, `Import from Excel template`.
- **Validation:** Status Completed auto-sets %=100; %=100 suggests status Completed; blocker=true surfaces on project & dashboard; dependency cannot be self or circular.

### 4.6 Risks / Issues / Action Log
- **Purpose:** track risks, issues and corrective actions per project.

| Field | Type | Req | Notes |
|---|---|---|---|
| Risk/Issue ID | text (Calc) | — | e.g. `R-0087` |
| Type | Ref | R | Risk / Issue / Action |
| Project | Calc/link | — | inherited |
| Function | Calc | — | from project |
| Description | textarea | R | |
| Impact / Severity | Ref | R | Low/Medium/High/Critical |
| Likelihood | Ref | O | (risks) Low/Med/High |
| Assigned Owner | user dropdown | R | |
| Mitigation / Corrective Action | textarea | R | |
| Due Date | date | R | |
| Current Status | status (Ref) | R | Open/In Progress/Mitigated/Closed/Escalated |
| Escalation Required | boolean (Yes/No) | R | default No |
| Closure Date | date | Calc/O | set when Closed |
| Remarks | textarea | O | |

- **Actions:** `+ New Risk/Issue`, `Edit`, `Escalate`, `Close`, `Reopen`, `Export`.
- **Validation:** Closing requires Closure Date (auto = today); Escalation=Yes or Severity=Critical → flagged on dashboard & notifies PMO; overdue (Due < today & not Closed) highlighted red.

### 4.7 Reports Screen
Parameter panel (function, date range, status, owner) → run → tabular/chart result → `Export Excel`, `Export PDF`, `Schedule email` (PMO/Admin). Full list in Section 9.

### 4.8 Administration
- **Users:** name, email, role, function scope, active flag. Actions: add/edit/deactivate, reset access.
- **Roles & Permissions:** matrix editor (see Section 8).
- **Reference Tables:** manage values for Function, Project/Task/Risk Status, RAG, Phase, Priority, Severity — add/rename/reorder/activate; colour assignment for chips.
- **System settings:** RAG thresholds, code format, notification toggles, working calendar.

---

## 5. Detailed Database Schema

### 5.1 Entity-Relationship (text)
```
FUNCTION 1 ----< PROJECT >---- * TASK
                    |  |  \---- * RISK_ISSUE
                    |  +--< PROJECT_TEAM_MEMBER >-- USER  (many-to-many)
                    USER (sponsor, owner, team_lead) - FKs on PROJECT
TASK 1 --< TASK (dependency self-ref, predecessor_id)
TASK 1 --< TASK (parent_milestone_id) [milestone modelled via is_milestone]
Reference: ref_project_status, ref_task_status, ref_risk_status, ref_rag,
           ref_phase, ref_priority, ref_severity, ref_likelihood
AUDIT_LOG *----- every entity (polymorphic)
ATTACHMENT *---- PROJECT / TASK / RISK
```
**Cardinalities:** one Function → many Projects; one Project → many Tasks; one Project → many Risks; one Project → many Team Members (M:N); one Task → one Project.

### 5.2 Core Tables

**`functions`**
| Column | Type | Key/Notes |
|---|---|---|
| function_id | SERIAL | **PK** |
| name | VARCHAR(80) | HR Operations / Employees Governance & Compliance / Government Relations |
| code_prefix | VARCHAR(10) | HRO / EGC / GR |
| is_active | BOOLEAN | default true |
| sort_order | INT | |

**`users`**
| Column | Type | Key/Notes |
|---|---|---|
| user_id | SERIAL | **PK** |
| full_name | VARCHAR(120) | |
| email | VARCHAR(160) | UNIQUE |
| role_id | INT | **FK → roles** |
| default_function_id | INT | **FK → functions** (nullable) |
| is_active | BOOLEAN | |
| created_at | TIMESTAMP | |

**`roles`**
| Column | Type | Key/Notes |
|---|---|---|
| role_id | SERIAL | **PK** |
| name | VARCHAR(60) | Admin / PMO Owner / Project Owner / Read-only |
| permissions_json | JSONB | serialized permission matrix |

**`projects`**
| Column | Type | Key/Notes |
|---|---|---|
| project_id | SERIAL | **PK** |
| project_code | VARCHAR(20) | UNIQUE, `HRO-2026-014` (generated) |
| project_name | VARCHAR(200) | NOT NULL |
| function_id | INT | **FK → functions**, NOT NULL |
| description | TEXT | business objective |
| sponsor_id | INT | **FK → users** |
| owner_id | INT | **FK → users**, NOT NULL |
| team_lead_id | INT | **FK → users** |
| start_date | DATE | NOT NULL |
| target_end_date | DATE | NOT NULL (≥ start_date) |
| status_id | INT | **FK → ref_project_status** |
| rag_id | INT | **FK → ref_rag** |
| rag_override | BOOLEAN | manual override flag |
| rag_override_reason | VARCHAR(255) | |
| phase_id | INT | **FK → ref_phase** |
| completion_pct | NUMERIC(5,2) | Calc, 0–100 |
| key_focus | VARCHAR(255) | current deliverable/focus |
| remarks | TEXT | |
| last_update_date | TIMESTAMP | auto |
| created_by / created_at | INT / TIMESTAMP | |

*Derived (view):* `duration_days = target_end_date − start_date`; `next_milestone`.

**`tasks`**
| Column | Type | Key/Notes |
|---|---|---|
| task_id | SERIAL | **PK** |
| task_code | VARCHAR(20) | UNIQUE (`T-00231`) |
| project_id | INT | **FK → projects**, NOT NULL, ON DELETE CASCADE |
| parent_milestone_id | INT | **FK → tasks** (self, nullable) |
| is_milestone | BOOLEAN | default false |
| task_name | VARCHAR(200) | NOT NULL |
| description | TEXT | |
| owner_id | INT | **FK → users** |
| supporting_team | VARCHAR(120) | |
| start_date | DATE | |
| end_date | DATE | ≥ start_date |
| status_id | INT | **FK → ref_task_status** |
| completion_pct | NUMERIC(5,2) | 0–100 |
| weight | NUMERIC(6,2) | default 1 |
| predecessor_id | INT | **FK → tasks** (self, nullable) |
| priority_id | INT | **FK → ref_priority** |
| is_blocked | BOOLEAN | default false |
| remarks | TEXT | |
| created_at / updated_at | TIMESTAMP | |

**`risks_issues`**
| Column | Type | Key/Notes |
|---|---|---|
| risk_id | SERIAL | **PK** |
| risk_code | VARCHAR(20) | UNIQUE (`R-0087`) |
| project_id | INT | **FK → projects**, NOT NULL, ON DELETE CASCADE |
| record_type | VARCHAR(10) | Risk / Issue / Action |
| description | TEXT | NOT NULL |
| severity_id | INT | **FK → ref_severity** |
| likelihood_id | INT | **FK → ref_likelihood** (nullable) |
| owner_id | INT | **FK → users** |
| mitigation | TEXT | corrective action |
| due_date | DATE | |
| status_id | INT | **FK → ref_risk_status** |
| escalation_required | BOOLEAN | default false |
| closure_date | DATE | nullable |
| remarks | TEXT | |
| created_at / updated_at | TIMESTAMP | |

**`project_team_members`** (M:N association)
| Column | Type | Key/Notes |
|---|---|---|
| project_id | INT | **PK, FK → projects** |
| user_id | INT | **PK, FK → users** |
| role_on_project | VARCHAR(60) | optional label |

**Reference tables** (common shape) — `ref_project_status`, `ref_task_status`, `ref_risk_status`, `ref_rag`, `ref_phase`, `ref_priority`, `ref_severity`, `ref_likelihood`:
| Column | Type | Notes |
|---|---|---|
| id | SERIAL | **PK** |
| name | VARCHAR(60) | |
| colour_hex | VARCHAR(7) | for chips |
| sort_order | INT | |
| is_active | BOOLEAN | |
| is_terminal | BOOLEAN | (Completed/Closed/Cancelled) |

**`audit_log`**
| Column | Type | Notes |
|---|---|---|
| audit_id | BIGSERIAL | **PK** |
| entity_type | VARCHAR(30) | project/task/risk/user |
| entity_id | INT | |
| field_name | VARCHAR(60) | |
| old_value / new_value | TEXT | |
| changed_by | INT | **FK → users** |
| changed_at | TIMESTAMP | |

**`attachments`** — attachment_id (PK), entity_type/entity_id (polymorphic), file_name/file_path/mime/size, uploaded_by/uploaded_at.

### 5.3 Seed Reference Data
- **Function:** HR Operations (HRO), Employees Governance & Compliance (EGC), Government Relations (GR).
- **Project Status:** Not Started, In Progress, Delayed, On Hold, Completed.
- **Task Status:** Not Started, In Progress, Completed, Delayed, On Hold, Cancelled.
- **Risk Status:** Open, In Progress, Mitigated, Closed, Escalated.
- **RAG:** Green (#2e7d32), Amber (#f9a825), Red (#c62828).
- **Phase:** Initiation, Planning, Execution, Monitoring, Closure.
- **Priority/Severity:** Low, Medium, High, Critical.

### 5.4 Key Views
- `vw_project_portfolio` — project + function + owner + duration + open-risk count + rolled completion + derived RAG.
- `vw_overdue_tasks` — tasks where end_date < today AND status not terminal.
- `vw_open_risks` — risks where status not in (Closed, Mitigated).
- `vw_upcoming_milestones` — milestones due in next N days.

---

## 6. Workflow and Automation Logic

### 6.1 Create a New Project
```
Owner/PMO +New -> fill Overview (required) -> Save
  -> generate project_code = {function.code_prefix}-{YYYY}-{seq}
  -> status 'Not Started', completion 0%, RAG computed
  -> audit entry, Last Update = now
  -> redirect to Workplan tab to add tasks
```

### 6.2 Assign Tasks
```
Project -> Workplan -> +Task -> set owner, dates, weight, priority -> Save
  -> task_code generated
  -> optional: notify Task Owner by email
  -> project completion recomputed (roll-up)
```

### 6.3 Update Progress & Completion Roll-up (core rule)
```
When a task's completion_pct or status changes:
  project.completion_pct = ROUND( SUM(task.completion_pct * task.weight)
                                   / SUM(task.weight) , 0 )   -- weighted average
  (milestones with weight 0 excluded; if no tasks -> completion = 0)
Then re-evaluate project status & RAG (6.4/6.5) and set Last Update = now.
```
- Task Completed forces %=100. %=100 prompts status→Completed.
- All tasks terminal and complete → suggest project Completed.

### 6.4 Auto Status Transitions (project)
```
IF completion = 0 and no task started            -> Not Started
IF any task started and not all complete          -> In Progress
IF target_end_date < today and completion < 100   -> Delayed (flag)
On Hold / Completed set manually (Completed confirms if tasks open)
```

### 6.5 RAG Auto-Engine (default rule; admin-configurable thresholds)
```
schedule_variance = expected_pct - actual_pct
  where expected_pct = elapsed_days / total_duration_days * 100
RED   if Delayed, OR schedule_variance >= 20, OR any open Critical/Escalated risk
AMBER if schedule_variance 10..20, OR any open High risk, OR due within 7 days & <90%
GREEN otherwise
```
Manual override allowed (records `rag_override_reason`).

### 6.6 Escalate Delayed Projects
```
Nightly job + on-save check:
  IF project Delayed OR RAG Red for > X days -> raise escalation flag
  -> notify Owner + PMO + Sponsor (email)
  -> appears in Dashboard "Delayed / Escalated" widget
Manual: PMO 'Escalate' a risk -> escalation_required=true, status=Escalated.
```

### 6.7 Update Risks / Issues
```
+New Risk -> severity, owner, mitigation, due date -> Open
  IF severity=Critical OR escalation_required -> flag + notify PMO
  Overdue (due<today, not closed) -> red highlight + dashboard count
  Close -> status Closed + closure_date=today (mitigation required)
```

### 6.8 Close Project
```
PMO/Owner clicks Complete Project
  -> validation: warn if open tasks or open risks remain
  -> set status Completed, completion 100% (or record exception), phase Closure
  -> lock editing (read-only) except PMO/Admin; keep in portfolio history
  -> audit entry
```

### 6.9 Notifications (scheduler, nightly + event-driven)
- Task due tomorrow / overdue → Task Owner.
- Risk due / overdue / escalated → Risk Owner + PMO.
- Project entered Delayed/Red → Owner + Sponsor + PMO.
- Weekly portfolio digest → PMO & management.

---

## 7. Dashboard Design

### 7.1 Layout (top to bottom)
```
Filters:  [Function v]  [Date range v]  [Owner v]     [Export PDF v]
KPI CARDS:
  [Total] [Active] [Completed] [Delayed] [On Hold] [Critical/Red]
  [Overall Completion %] [Due This Month] [Open Risks] [Overdue Tasks]
Projects by Function (donut)   |  Projects by Status (bar)
Projects by RAG (stacked)      |  Projects by Team Lead/Owner (bar)
Progress % by Project (horizontal bar list, sortable)
Approaching Due Dates (table)  |  Delayed / Escalated (red table)
```

### 7.2 KPI Tiles (each drill-through)
| KPI | Definition |
|---|---|
| Total Projects | count(projects) in scope |
| Active | status = In Progress |
| Completed | status = Completed |
| Delayed | status = Delayed OR (end<today & <100%) |
| On Hold | status = On Hold |
| Critical / Red | RAG = Red |
| Overall Completion % | avg(completion_pct) across active projects |
| Due This Month | target_end_date within current month, not completed |
| Open Risks / Issues | risks status not in (Closed, Mitigated) |
| Overdue Tasks | tasks end_date<today & not terminal |

### 7.3 Visuals
- **Projects by Function** — donut (HRO/EGC/GR).
- **Projects by Status** — vertical bar.
- **Projects by RAG** — stacked bar / traffic-light tiles.
- **Projects by Team Lead / Owner** — horizontal bar (workload lens).
- **Progress % by Project** — horizontal progress bars, colour by RAG, sortable.
- **Approaching Due Dates** — table: project, owner, end date, days-left, completion.
- **Delayed / Escalated** — red-accented table: project, owner, days late, RAG, top risk, Escalate/Open.

### 7.4 Behaviour
- Every widget respects the filter bar and is **click-to-drill** into a pre-filtered Master Tracker.
- Auto-refresh on load; "Last refreshed" timestamp.
- Executive view = same dashboard, read-only, no action buttons.

---

## 8. User Roles and Permissions

### 8.1 Roles
1. **Admin** — system configuration & user management.
2. **PMO / HR Reporting Owner** — portfolio-wide operational control.
3. **Project Owner / Team Lead** — own projects only.
4. **Read-only Management** — view & report, no edits.

### 8.2 Permission Matrix
| Capability | Admin | PMO Owner | Project Owner/Lead | Read-only Mgmt |
|---|:---:|:---:|:---:|:---:|
| View dashboard | Yes | Yes | Yes | Yes |
| View all projects | Yes | Yes | Yes (view) | Yes |
| Create project | Yes | Yes | Yes (own function) | No |
| Edit any project | Yes | Yes | No | No |
| Edit own project | Yes | Yes | Yes | No |
| Delete project | Yes | No (archive) | No | No |
| Create/edit tasks | Yes | Yes | Yes (own project) | No |
| Create/edit risks | Yes | Yes | Yes (own project) | No |
| Escalate risk/project | Yes | Yes | Yes (raise only) | No |
| Approve/close project | Yes | Yes | request only | No |
| Run/export reports | Yes | Yes | Yes (own scope) | Yes |
| Manage users & roles | Yes | No | No | No |
| Manage reference tables | Yes | Yes (values) | No | No |
| System settings (RAG rules) | Yes | No | No | No |

Notes: project creation can be restricted to PMO-only (configurable); PMO archives, Admin hard-deletes; Owner marks "ready to close", PMO/Admin confirms; PMO adds reference values, Admin does structural changes.

### 8.3 Scope Rules
- **Function scoping (optional):** users limited to one or more functions; PMO/Admin see all three.
- **Ownership scoping:** Owner/Lead edit rights limited to projects they own, lead, or are a member of.
- **Dashboard access:** all roles view; action buttons hidden for Read-only.

---

## 9. Reporting Design

| Report | Purpose | Key content | Params | Export |
|---|---|---|---|---|
| Project Portfolio Summary | Full inventory snapshot | Code, name, function, owner, status, RAG, completion %, dates, next milestone | function, status | Excel, PDF |
| Delayed Projects Report | Escalation focus | Project, owner, days late, RAG, root cause, top risk, action | function, date | Excel, PDF |
| Upcoming Milestones Report | Forward look | Project, milestone, due date, owner, days-left, % | horizon (7/14/30 d) | Excel, PDF |
| Open Risks / Issues Report | Risk oversight | Risk code, project, severity, owner, due, status, escalation | function, severity, status | Excel, PDF |
| Team Workload Report | Capacity view | Owner/lead -> # projects, # active tasks, # overdue, # open risks | function | Excel |
| Progress by Function/Owner/Project | Roll-up analytics | Grouped completion %, counts by status/RAG | grouping dim | Excel, PDF |
| Project Status / Health Report | 1-page project brief | Overview, milestones, risks, RAG history, next steps | project | PDF |

- All reports honour role scope and the global function filter.
- **Scheduling:** PMO/Admin can schedule email delivery (weekly digest, daily overdue alert).
- **Executive one-pager:** auto-generated PDF combining dashboard KPIs + delayed list + upcoming milestones.

---

## 10. UI/UX Recommendations

### 10.1 Principles
- Clean, low-clutter, scannable — HR users aren't PMO specialists; plain labels, whitespace, colour only for meaning (RAG).
- Traffic-light language everywhere (Green/Amber/Red chips).
- Consistency: one component library; identical chips, date pickers, buttons.
- Responsive, laptop-first, tablet-friendly; grid degrades to cards on narrow screens.
- Accessibility: WCAG AA contrast; never colour alone (pair RAG with label/icon).

### 10.2 Dashboard
- KPI tiles at top, large numbers, click-to-drill.
- Max 6 charts above the fold; donut only for the function split.
- Persistent function filter; "Delayed/Escalated" table with a red left border.

### 10.3 Master Tracker (many projects)
- Virtualised data grid (AG Grid/MUI) — hundreds of rows smoothly.
- Sticky header + first column; sortable/filterable columns; column chooser; saved views.
- Row density toggle; inline RAG & progress-bar cells.
- Group-by Function/Owner/Status with collapsible headers and roll-up counts.
- Toolbar: search, filter chips, +New, Export, Gantt toggle.

### 10.4 Expandable Details / Project Page
- Prefer a dedicated Project Detail page with tabs over cramped inline expansion.
- Optional row expander for a quick peek (mini progress + next milestone + open risks).
- Sticky project header (name, RAG, completion bar, key dates) across tabs.

### 10.5 Timeline / Gantt
- Horizontal Gantt: project bar + task bars grouped by workstream; milestones as diamonds; today line; dependency arrows.
- Colour bars by RAG/status; hover tooltip; zoom week/month/quarter.
- Read-only by default; drag-to-reschedule as a Phase-2 enhancement.

### 10.6 Data-entry Forms (HR-friendly)
- Single-column, grouped forms (Basics → Ownership → Schedule → Status).
- Inline validation, plain-language messages.
- Sensible defaults, dropdowns over free text, required-field markers.
- Auto-save drafts; clear Save & Cancel; toast confirmations.
- Bulk Excel import template for initial data load and task lists.

---

## 11. Implementation Roadmap in Phases

**Phase 0 — Foundations (1–2 wks):** repo, CI/CD, environments, Docker, DB provisioning; auth/SSO, RBAC skeleton, reference tables + seed data, audit logging.

**Phase 1 — Core Portfolio / MVP (3–4 wks):** Projects CRUD + Master Tracker grid + filters/search + Project Detail (Overview); reference-driven statuses/RAG; project code generation; basic role scoping. *Deliverable: usable master tracker, all projects in one view.*

**Phase 2 — Execution Tracking (3–4 wks):** Tasks/Workplan + completion roll-up engine; Risks/Issues/Action log + escalation flags; auto status & RAG engine; Last Update automation.

**Phase 3 — Dashboard & Reporting (2–3 wks):** executive dashboard (KPIs + visuals + drill-through); core reports + Excel/PDF export.

**Phase 4 — Timeline & Notifications (2–3 wks):** Gantt/timeline views; scheduler for overdue detection, email notifications, weekly digest.

**Phase 5 — Admin, Polish, UAT & Rollout (2–3 wks):** Admin screens; Excel bulk import, saved views, accessibility pass, performance tuning; UAT with HR, training, data migration, go-live.

**Future Phases (out of scope):** budget/cost management, procurement workflow, employee self-service, MS Teams integration, advanced analytics/forecasting, drag-to-reschedule Gantt, mobile app.

---

## 12. Risks, Assumptions, and Recommendations

### 12.1 Requirement Gaps & Proposed Resolutions
| Gap | Recommendation |
|---|---|
| Completion roll-up method unspecified | Weighted average of task % (weight default 1; milestones weight 0). Configurable. |
| RAG derivation not defined | Auto-RAG engine (schedule variance + risk severity) with manual override + reason. |
| "Project Duration" ambiguous | Default calendar days; expose working-day option via calendar setting. |
| Milestones vs tasks distinction | Model milestones as tasks with `is_milestone=true` (zero-duration, weight 0). |
| Escalation threshold | Configurable `X days` in settings; default 3 days. |
| Attachments not mentioned | Lightweight polymorphic attachments table (evidence/docs). |
| Multi-function users / visibility | Optional function scoping per user; PMO/Admin unrestricted. |
| Audit/history (implied by "Last Update") | Append-only audit log for accountability. |

### 12.2 Assumptions
- Internal users on corporate network/VPN, moderate concurrency (tens of users).
- Corporate IdP (Entra ID) for SSO; email relay for notifications.
- No financial, procurement, or employee-self-service data this phase.
- Single language (English) at launch; localisation future.
- Project counts in the low hundreds — one PostgreSQL instance suffices.

### 12.3 Key Delivery Risks & Mitigations
| Risk | Impact | Mitigation |
|---|---|---|
| Scope creep into budget/procurement | Timeline slip | Lock phase-1 scope; backlog future items |
| Low HR adoption (data-entry burden) | Stale data | Simple forms, Excel import, auto-calcs, reminders |
| Inconsistent status/RAG discipline | Unreliable dashboard | Auto-engines + validation rules |
| Data migration from spreadsheets | Dirty data | Import template + validation + UAT dry-run |
| Over-engineering | Cost/time | Modular monolith, proven stack, phased delivery |
| Permission mis-config | Governance | Central RBAC matrix, per-role testing, audit log |

### 12.4 Top Recommendations
1. Ship the MVP master tracker first (Phase 1) — biggest immediate value.
2. Automate status, RAG, and completion to keep the dashboard trustworthy.
3. Drive everything from reference tables so HR/PMO reconfigure without code changes.
4. Keep data entry effortless (defaults, dropdowns, Excel import) — adoption is make-or-break.
5. Design for extension (functions as data, modular services) so future phases slot in cleanly.

---

*End of blueprint.*
