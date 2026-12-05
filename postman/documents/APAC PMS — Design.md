# APAC PMS — Design

The Performance Management System (PMS) of APAC HRMS. This document describes the module as it is implemented today: what it does, who uses it, how scores are calculated, what it stores and what it exposes. It is the reference for the backend (`src/modules/pms/`) and for the frontend that consumes it.

The scoring rules in section 6 follow the **PMS Evaluation Scoring – Dev Spec** (30 Nov 2026, [<code>appDocs/PMS_Evaluation_Scoring.pdf</code>](https://../PMS_Evaluation_Scoring.pdf)). The current implementation reproduces all seven worked scenarios of that spec.

---

## 1\. Purpose and scope

Once a year, every enrolled employee is assessed by several evaluators. The PMS:

- opens a **cycle** per year and keeps its history;
    
- gives each employee the forms that apply to them, assigns each form to its **assessor**, and collects the ratings;
    
- turns the ratings into **form scores**, a weighted **final score** out of 10, and a **tier**;
    
- gives HR a dashboard, and gives each assessor the forms that are theirs;
    
- emails assessors and clients when a form is assigned, and reminds them on dates HR chooses.
    

Out of scope: payroll, salary decisions, goal setting outside the forms, and anyone who is not on the PMS roster (section 3.1).

---

## 2\. Concepts

| Term                      | Meaning                                                                                                                                                             |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Cycle**                 | One performance year, such as `2026 APAC Performance`. Status `active` or `closed`. A closed cycle is read-only.                                                    |
| **Employee**              | A person on the PMS roster. A _team lead_ when they lead their department, otherwise a _member_.                                                                    |
| **Category**              | _Client facing_ (profile engagement type `CLIENT_FACING`) or _Internal_. The category decides which forms apply and how they are weighted.                          |
| **Form** (assessment)     | One questionnaire about one employee in one cycle, filled by one assessor.                                                                                          |
| **Form types**            | `hr`, `ld`, `team_lead`, secondary Team Lead slots (`team_lead_secondary`, `team_lead_secondary_2`, …), client slots (`client`, `client_2`, …).                     |
| **Item**                  | One rated line of a form, rated with a whole number from 1 to 10.                                                                                                   |
| **KPI**                   | A custom item written by HR for a Team Lead or Client form (3 to 9 per form).                                                                                       |
| **Core value (CV)**       | One of seven fixed company values, rated on every Team Lead form after its KPIs.                                                                                    |
| **Assessor**              | Whoever fills in a form: the HR account, the Trainer account, a team lead, a secondary team lead, the COO, an override user — or the client, through a public link. |
| **Status**                | `not_set_up` → `assigned` → `evaluated`. A saved draft keeps a form `assigned`.                                                                                     |
| **Tier**                  | `A`, `B1`, `B2` or `C`, derived from the final score.                                                                                                               |
| **`clientsCount`**        | Profile field: how many clients a client-facing employee serves. One Client form per client. `null` means 1.                                                        |
| **`secondaryTeamLeads`**  | Profile field: extra team leads. Each one gets their own secondary Team Lead form for the employee.                                                                 |
| **`pmsTlOverrideUserId`** | Profile field: when set, this user assesses the employee's primary Team Lead form instead of the usual assessor.                                                    |

---

## 3\. Actors and access

### 3.1 Who is assessed

The live roster is every employee who is **all** of the following:

- PMS-enabled on their profile (`pmsEnabled`);
    
- not a Consultant;
    
- an active personal account, not a department account (Super Admin, HR, HR Admin, Trainer);
    
- in an active department.
    

A **closed** cycle shows everyone who has a form in it, including people who have since left, had PMS turned off or changed category, so its results never change.

### 3.2 Who assesses what

| Form                                | Applies to                          | Assessor                                          |
| ----------------------------------- | ----------------------------------- | ------------------------------------------------- |
| HR                                  | Everyone                            | The HR account (shown as **Employee Experience**) |
| L&D                                 | Everyone                            | The Trainer account (shown as **L&D**)            |
| Team Lead (primary)                 | Everyone                            | See the routing below                             |
| Secondary Team Lead (one per entry) | Employees with `secondaryTeamLeads` | The matching secondary team lead                  |
| Client (one per client)             | Client-facing employees             | The client, through a public link — no login      |

The primary Team Lead form is routed in this order:

``` mermaid
flowchart TD
  F[Primary Team Lead form]  --> O{Override set on the profile?}
  O -- Yes  --> U[Override user]
  O -- No  --> L{Employee is a Team Lead or Reporting Line?}
  L -- Yes  --> C[COO]
  L -- No  --> D{Department has a team lead?}
  D -- No  --> C
  D -- Yes  --> T[Department team lead]
  style U stroke:#bf4520,stroke-width:2px

 ```

- **Override** (`pmsTlOverrideUserId`): set by HR through `PUT /user/:id`; `null` clears it. It affects that one employee only.
    
- _Reporting Line_ is a display label on a team lead. Assessors are matched by "is this the department's team lead?", never by the label.
    
- One rule decides who may act on a form: `PmsHelper.isDesignatedAssessor`. HR may submit any internal form. Nobody assesses themselves.
    

### 3.3 Who sees what

| Caller                                               | Cycle list               | Dashboard and set-up | Forms they see                                                                        |
| ---------------------------------------------------- | ------------------------ | -------------------- | ------------------------------------------------------------------------------------- |
| **HR** (role `HR`) or anyone with `can_manage_pms`   | Yes, with averages       | Yes                  | Every form, in any status, with scores, tiers and client links                        |
| **Trainer**                                          | Yes, no averages         | No                   | Every form that was sent, in any status; no final score, tier or client link          |
| **COO**                                              | Yes, no averages         | No                   | The Team Lead forms they assess, in any status                                        |
| **Team lead / Reporting Line / secondary team lead** | Yes, no averages         | No                   | The forms assigned to them, in any status — evaluated forms stay visible as completed |
| Members and everyone else                            | No (403 `NO_PMS_ACCESS`) | No                   | Nothing                                                                               |

- `PmsHelper.canViewForm` decides form access; `GET /pms/view-permissions` tells the frontend which tabs to show (`canManage`, `canViewHrForms`, `canViewLdForms`, `canViewTlForms`, `canAssess`).
    
- Assessors never receive the cycle average, an employee's final score or tier.
    
- **Client forms on an assessor's row** (`clientAssessments`): status, assignee and dates are always shown. Ratings, remarks and score are shown to managers and the Trainer, and to a Team Lead assessor only after they have evaluated their own form — they never see the client's answers first. The client link is shown to managers only.
    

### 3.4 Permissions

- `PmsManagerGuard` protects the admin routes: the `HR` role always passes; anyone else needs `can_manage_pms`.
    
- `can_take_pms_action` is required to **save a draft or submit**. It grants no read access by itself: a user who holds it without an assessor role still gets `NO_PMS_ACCESS`.
    
- The client link needs no login and is rate-limited (30 requests per minute).
    

---

## 4\. Lifecycle

### 4.1 Cycle

``` mermaid
stateDiagram-v2
  [*]  --> active: HR opens the cycle
  active  --> closed: HR closes it
  closed  --> active: HR reopens it

 ```

- Dates default to 1 January – 31 December of the year and must lie within it.
    
- A closed cycle is read-only: assigning, building, drafting and submitting are refused (400), including through the client link. The client link still opens, read-only.
    

### 4.2 Form

``` mermaid
stateDiagram-v2
  [*]  --> not_set_up
  not_set_up  --> assigned: Assign (HR, L&D) or build (Team Lead, Client)
  assigned  --> assigned: Save draft or rebuild KPIs
  assigned  --> evaluated: Submit
  evaluated  --> [*]

 ```

- **Not set up** — no document is stored; the form is generated on read.
    
- **HR and L&D forms** are _assigned_; their items are fixed. Assigning twice is refused (409).
    
- **Team Lead and Client forms** are _built_: HR writes 3–9 KPIs and the form is assigned in the same step. Rebuilding before submission replaces the KPIs, clears ratings and any draft, and keeps the assignee and the client link. All client slots, and all secondary Team Lead slots, can be built in one call each.
    
- **Draft** — HR, L&D and Team Lead assessors may save partial ratings (unrated items `null`) and remarks. The form stays `assigned`, is never scored, and keeps `draftSavedAt`. Client forms have no drafts.
    
- **Submit** — one valid rating per item. The server stamps the assessor's name, the date and the score. An evaluated form never changes (409 on a second submission).
    

### 4.3 Client link

``` mermaid
sequenceDiagram
  participant HR
  participant API as PMS API
  participant Client
  HR->>API: Build the Client form (KPIs, client name, client email)
  API->>API: Issue an 8-character token
  API -->>Client: "Feedback Request" email with /pms-feedback/<token>
  Client->>API: GET /pms-public/feedback/<token>
  Client->>API: POST ratings and remarks
  API -->>Client: Form evaluated

 ```

- The token has 8 characters with no look-alikes (no 0/O, 1/l/I) and is unique. Older 32-character tokens keep working.
    
- After submission, or once the cycle closes, the link still opens and shows the status; submitting again is refused. An unknown token, or an employee who is no longer active, returns 404.
    

---

## 5\. Forms and items

| Form                                  | Items                                                                                                                                                                                                                               | Set up with |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| **HR**                                | `CC1–CC10`, fixed: Grounded confidence · Kindness and Respect · Passion & Commitment · Articulate Communication · Dependability · Flexibility and agility · Teamwork · Trustworthiness & Integrity · Punctuality · Policy Adherence | Assign      |
| **L&D**                               | `LnD1–LnD5`, fixed: Learning Credit Completion & Training Attendance Track · Punctuality for Training · Training Program Participation · Learning Adoption · Behavior in Training                                                   | Assign      |
| **Team Lead** (primary and secondary) | `V1–V9`: 3 to 9 KPIs written for the employee, then `CV1–CV7`: the core values. Ends with **Recommended for Promotion** (Yes / No, required)                                                                                        | Build       |
| **Client** (each slot)                | `C1–C9`: 3 to 9 KPIs. No core values                                                                                                                                                                                                | Build       |

- **Core values**, in order: Take ownership to completion · Commit to customer success · Embrace the unconventional · Strive for greatness · Build trust · Win together · Keep it simple. They carry `group: "core_value"`.
    
- **Remarks** are required on submission for Team Lead and Client forms, and for HR and L&D forms built with `includeRemarks: true`. Drafts never require them.
    
- **Limits:** rating 1–10 (whole numbers); KPI title ≤ 1000 characters; remarks ≤ 1000; client name ≤ 1000; email ≤ 254; a draft holds at most 16 ratings (9 KPIs + 7 core values).
    

---

## 6\. Scoring and tiers

Every employee's final score is **out of 10**: the sum of weighted contributions from every evaluated form. Scores are computed only by the backend (`PmsHelper`); the frontend displays them.

### 6.1 Weights

Weights total 100% for each category. Where an employee has several Team Leads or several clients, that group's weight is split equally between them.

| Evaluator                       | Client facing        | Internal             |
| ------------------------------- | -------------------- | -------------------- |
| Team Lead — KPI section         | 20% ÷ no. of TLs     | 50% ÷ no. of TLs     |
| Team Lead — Core Values section | 20% ÷ no. of TLs     | 10% ÷ no. of TLs     |
| **Team Lead total**             | **40% ÷ no. of TLs** | **60% ÷ no. of TLs** |
| Client (KPIs only)              | 30% ÷ no. of clients | —                    |
| HR (Employee Experience)        | 20%                  | 25%                  |
| L&D                             | 10%                  | 15%                  |
| **Total**                       | **100%**             | **100%**             |

For client-facing staff, the Team Lead's 40% applies to C, the simple average of A and B — the same as KPI 20% + CV 20%.

### 6.2 Calculation

``` mermaid
flowchart LR
  R[Item ratings 1–10]  --> AB[Per TL form: A = KPI average, B = CV average]
  AB  --> TL[TL contribution]
  R  --> O[Client, HR, L&D form averages]
  O  --> W[Weighted contributions]
  TL  --> S[Final score = sum of contributions]
  W  --> S
  S  --> T[Tier]
  style S stroke:#bf4520,stroke-width:2px

 ```

#### Step 1 — averages per Team Lead form (out of 10)

``` text
A = sum of KPI ratings ÷ number of KPIs
B = sum of CV ratings ÷ number of CVs
C = (A + B) ÷ 2          (the form's score)

 ```

#### Step 2 — Team Lead contribution, per TL (n = number of TLs)

``` text
Internal:       (A × 0.5 + B × 0.1) ÷ n
Client facing:  (C × 0.4) ÷ n

 ```

#### Step 3 — Client contribution, per client (client facing only; m = number of clients)

``` text
(KPI average × 0.3) ÷ m

 ```

#### Step 4 — HR and L&D

``` text
Internal:       HR score × 0.25,  L&D score × 0.15
Client facing:  HR score × 0.20,  L&D score × 0.10

 ```

#### Step 5 — final score (out of 10)

``` text
Final = Σ TL contributions + Σ Client contributions + HR + L&D

 ```

### 6.3 Worked scenarios

All scenarios use the same ratings: TL 1 KPIs 9, 8, 7, 8 and CVs 7, 7, 8, 6, 8, 6, 9 (A = 8.000, B = 7.286, C = 7.643); TL 2 KPIs 7, 8, 6, 7 and CVs 8, 8, 7, 7, 9, 8, 8 (A = 7.000, B = 7.857, C = 7.429); Client 1 = 8.000, Client 2 = 7.000, Client 3 = 8.500; HR = 8.0; L&D = 7.0.

| #   | Scenario                        | Contributions                                                            | Final    |
| --- | ------------------------------- | ------------------------------------------------------------------------ | -------- |
| 1   | Internal, 1 TL                  | TL 4.729 + HR 2.000 + L&D 1.050                                          | **7.78** |
| 2   | Internal, 2 TLs                 | TL 2.364 + 2.143 + HR 2.000 + L&D 1.050                                  | **7.56** |
| 3   | Client facing, 1 TL, 1 client   | TL 3.057 + Client 2.400 + HR 1.600 + L&D 0.700                           | **7.76** |
| 4   | Client facing, 1 TL, 2 clients  | TL 3.057 + Clients 1.200 + 1.050 + HR 1.600 + L&D 0.700                  | **7.61** |
| 5   | Client facing, 1 TL, 3 clients  | TL 3.057 + Clients 0.800 + 0.700 + 0.850 + HR 1.600 + L&D 0.700          | **7.71** |
| 6   | Client facing, 2 TLs, 2 clients | TLs 1.529 + 1.486 + Clients 1.200 + 1.050 + HR 1.600 + L&D 0.700         | **7.56** |
| 7   | Client facing, 2 TLs, 3 clients | TLs 1.529 + 1.486 + Clients 0.800 + 0.700 + 0.850 + HR 1.600 + L&D 0.700 | **7.66** |

Scenario 1 in full: TL contribution = (8.000 × 0.5) + (7.286 × 0.1) = 4.000 + 0.729 = 4.729; HR = 8.0 × 0.25 = 2.000; L&D = 7.0 × 0.15 = 1.050; final = **7.78**.

### 6.4 Forms still open

The final score is usable mid-cycle. While some forms are pending, the weights of the evaluated forms are scaled up to 100%. The score is `null` until the first weighted form is evaluated. For internal employees, a Team Lead form counts only when it has both a KPI and a Core Values score.

### 6.5 Tiers and group figures

| Tier | Final score      |
| ---- | ---------------- |
| A    | 8.5 and above    |
| B1   | 7.5 to below 8.5 |
| B2   | 6.0 to below 7.5 |
| C    | below 6.0        |

- **Group figures** (department, cycle, service mix): headcount, forms total / evaluated / pending, completion (evaluated ÷ applicable forms), progress by employees (evaluated, in progress, not started), and the average of the employees' final scores, each person counted once.
    
- **Promotion eligible** (managers only): an A-tier employee with every applicable form evaluated.
    
- Stored scores outside 1–10, or non-finite, are ignored in every aggregate.
    

### 6.6 Implementation notes and known differences

| Topic                               | Spec                                                                                        | Implementation today                                                                                                                                                                                       |
| ----------------------------------- | ------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Rounding                            | Full precision; round only the final score to 2 decimals                                    | `kpiScore` (A), `valuesScore` (B) and the form score are stored rounded to 2 decimals and the final score is rounded to 2. All seven scenarios give identical results; a rare edge case can differ by 0.01 |
| Rating shown on an internal TL form | Show `(5A + B) ÷ 6` (7.881 for TL 1) so that the shown rating × 60% equals the contribution | The form shows C = (A + B) ÷ 2. The final score is correct; only the displayed form rating differs. **Open item**                                                                                          |
| Several TLs, internal               | Σ (A × 0.5 + B × 0.1) ÷ n                                                                   | Mean A × 50% + mean B × 10% — mathematically identical                                                                                                                                                     |

---

## 7\. Notifications

### 7.1 Emails

| Email                         | To                                                   | Trigger                                                    |
| ----------------------------- | ---------------------------------------------------- | ---------------------------------------------------------- |
| Team Lead Assessment Assigned | The Team Lead form's assessor (primary or secondary) | Team Lead form built, or re-built with a change            |
| Feedback Request              | The client                                           | Client form built, or re-built with a change               |
| Client feedback (manual)      | The client                                           | HR sends it with HR's saved template (`POST …/send-email`) |
| Team Lead reminder            | Each Team Lead assessor with a pending form          | A reminder date                                            |
| Client reminder               | The client, once per pending form                    | A reminder date                                            |

- HR and L&D accounts are never emailed. Submitting a form sends no email.
    
- A re-build re-sends the assignment email only when the recipient changed, the KPIs changed, or a saved draft was cleared.
    
- **Links:** the Team Lead button opens `/dashboard/tl-pms//` (secondary slots add `?form=`); the client button opens `/pms-feedback/`; the Team Lead reminder opens `/dashboard/tl-pms`. Each button has a small **Copy Link** button under it.
    
- **Manual client template:** one template stored in `pms_email_templates` (subject ≤ 200, body ≤ 5000). `[client-name]` and `[form-link]` are filled in; `[form-link]` is required. Until HR saves one, the default is returned with `isDefault: true`.
    
- Emails never block or undo an action: they are sent in the background, and failures are logged without names or addresses.
    

### 7.2 Reminders

HR sets up to two reminder dates per cycle (`PUT /pms/cycles/:year/reminders`, `[]` turns them off).

``` mermaid
flowchart TD
  J[Job, every minute]  --> D{Reminder date and 17:00 PKT or later?}
  D -- No  --> X[Nothing to send]
  D -- Yes  --> C[Claim the date on the cycle, once across all servers]
  C  --> F[Pending Team Lead and Client forms of open cycles]
  F  --> TL[One email per Team Lead assessor]
  F  --> CL[One email per pending client form]
  style C stroke:#bf4520,stroke-width:2px

 ```

- 17:00 Pakistan time is 12:00 UTC and 07:00 US Eastern.
    
- The date is claimed atomically (`reminderSentDates`), so several API instances never send it twice. A failed send is not retried.
    
- Team Lead reminders name no employee. Client reminders name the employee (their client-facing name if set) and carry that form's link.
    
- Assessors whose account is no longer active, employees off the roster, closed cycles and demo forms get no reminder.
    
- **Send now** (`POST /pms/cycles/:year/reminders/send`, managers): sends the same reminders immediately, on any day or hour. Use it when a reminder date was missed (the API was down, Postal failed) or to nudge between dates. Today is recorded in `reminderSentDates` first, so the 17:00 job does not email the same people again on a scheduled date. A second send while one is running is refused (409).
    
- The cycle returns `reminderSentDates`, so HR can see which days reminders went out.
    

---

## 8\. Data model

The PMS owns three collections. Accounts, profiles and departments belong to the User, Profile and Department modules and are read only through their services.

### `pms_cycles`

| Field                                | Notes                                                                      |
| ------------------------------------ | -------------------------------------------------------------------------- |
| `year`                               | Indexed; unique together with `startDate`                                  |
| `status`                             | `active` · `closed`                                                        |
| `startDate`, `endDate`               | `YYYY-MM-DD`, inclusive                                                    |
| `reminderDates`                      | Up to two dates set by HR                                                  |
| `reminderSentDates`                  | Days reminders went out (scheduled or sent by hand); returned on the cycle |
| `createdBy`, `isDeleted`, timestamps |                                                                            |

### `pms_assessments`

One document per cycle, employee and form type (unique index `cycleYear + employee + type`). Other indexes: `publicToken` (unique, sparse) and `cycleYear + status + type`.

| Field                                                                | Notes                                                              |
| -------------------------------------------------------------------- | ------------------------------------------------------------------ |
| `cycleYear`, `employee`, `type`                                      | Form types as in section 2                                         |
| `status`                                                             | `not_set_up` · `assigned` · `evaluated`                            |
| `items[]`                                                            | `{ id, title, group? }` — `group: core_value` on core values       |
| `ratings[]`, `remarks`, `includeRemarks`                             | `ratings` is parallel to `items`; `null` for an unrated draft item |
| `recommendedForPromotion`                                            | Team Lead forms only                                               |
| `assignee`                                                           | `{ userId                                                          | null, name, role, email }` — a snapshot; responses show the assessor's current name and photo |
| `assignedAt`, `assignedBy`                                           |                                                                    |
| `publicToken`                                                        | Client forms only                                                  |
| `assessorName`, `assessmentDate`, `score`, `kpiScore`, `valuesScore` | Stamped at submission                                              |
| `evaluatedAt`, `evaluatedBy`                                         | `evaluatedBy` is `null` for the client                             |
| `draftSavedAt`                                                       | Set while a draft exists                                           |
| `lastReminderAt`, `reminderCount`                                    | Team Lead and Client forms                                         |
| `isDemo`, `isDeleted`, timestamps                                    | `isDemo` is written by the test-data script only                   |

### `pms_email_templates`

One document per template type (unique `type`): `subject`, `body`, timestamps.

### Profile fields the PMS uses

| Field                          | Use                                                                          |
| ------------------------------ | ---------------------------------------------------------------------------- |
| `pmsEnabled`, `employmentType` | Roster membership                                                            |
| `engagementType`               | Client facing or internal                                                    |
| `clientsCount`                 | Number of Client forms; `null` = 1                                           |
| `clients[]`                    | `{ name, email }` per client slot, written back when HR builds a Client form |
| `secondaryTeamLeads[]`         | One secondary Team Lead form per entry                                       |
| `pmsTlOverrideUserId`          | Override for the primary Team Lead assessor                                  |
| `fullName`, `profilePicture`   | Assessor name and photo, read live                                           |

---

## 9\. Architecture

``` mermaid
flowchart LR
  FE[Frontend]  --> CT[Controllers]
  CL[Client link]  --> CT
  CT  --> SV[PmsService]
  SV  --> RP[PmsRepository]
  RP  --> DB[(MongoDB: cycles, assessments, templates)]
  SV  --> RS[PmsRosterService]
  RS  --> US[User, Profile and Department services]
  SV  --> EM[PmsEmailService]
  SV  --> HP[PmsHelper rules]
  style SV stroke:#bf4520,stroke-width:2px

 ```

| Part                | Location                                                                                            | Responsibility                                                                                                                                                              |
| ------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Controllers         | `modules/pms/controllers/`                                                                          | `PmsController` (admin, behind `PmsManagerGuard`), `PmsAssessorController` (signed-in users, narrowed per caller), `PmsPublicController` (client link, no login, throttled) |
| Service             | `modules/pms/services/pms.service.ts`                                                               | Cycles, forms, dashboards, access narrowing, emails, reminders                                                                                                              |
| Roster              | `modules/pms/services/pms-roster.service.ts`                                                        | Who is on the roster and who the assessors are; cached per instance for `PMS_ROSTER_CACHE_SECONDS` (default 30)                                                             |
| Repository          | `modules/pms/pms.repository.ts`                                                                     | The only code that touches the PMS collections                                                                                                                              |
| Rules               | `shared/helpers/pms.helper.ts`                                                                      | Pure functions: access, assessor matching, scoring, tiers, group figures, paging                                                                                            |
| Constants and types | `types/constants/pms.constants.ts`, `types/enums/pms.enums.ts`, `types/interfaces/pms.interface.ts` | Forms, items, core values, weights, tier bands, limits, error messages, link paths                                                                                          |
| Guard               | `core/guards/pms-manager.guard.ts`                                                                  | HR role or `can_manage_pms`                                                                                                                                                 |
| Emails              | `services/email/pms/`                                                                               | Assignment, reminder and template emails through Postal                                                                                                                     |

Principles: the module owns its collections and nothing else; other modules' data comes through their services; rules live in one helper, free of Nest and the database; emails never block an action.

---

## 10\. API

All routes return `{ success, statusCode, message, timestamp, data }`. `…` stands for `/pms/cycles/:year/members/:memberId`.

### 10.1 Cycles, dashboard and settings (managers)

| Route                                             | Use                                                                                                                                   |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `POST /pms/cycles`                                | Open a cycle                                                                                                                          |
| `PATCH /pms/cycles/:year`                         | Close, reopen or change dates                                                                                                         |
| `PUT /pms/cycles/:year/reminders`                 | Set up to two reminder dates; `[]` turns them off                                                                                     |
| `POST /pms/cycles/:year/reminders/send`           | Send the Team Lead and Client reminders now; returns counts                                                                           |
| `GET /pms/cycles/:year`                           | Cycle, departments with progress, `departmentOptions`; `?departmentId=&search=&page=&limit=`; `?include=dashboard` adds the dashboard |
| `GET /pms/cycles/:year/dashboard`                 | KPIs, form breakdown, score and tier distribution, departments, top performers, service mix; `?tier=&sort=`                           |
| `GET /pms/cycles/:year/performers`                | All eligible employees ranked; `?tier=&search=&sort=&page=&limit=`                                                                    |
| `GET /pms/cycles/:year/departments/:departmentId` | Team lead and members with each form's status; `?search=&tier=&progress=&page=&limit=`                                                |
| `GET` / `PUT /pms/settings/client-email-template` | Read or save HR's client email template                                                                                               |

### 10.2 Forms (managers)

| Route                                          | Use                                                                                                     |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `POST …/assessments/:type/assign`              | Assign the HR or L&D form (optional `assessorId` with the right role)                                   |
| `PUT …/assessments/:type/form`                 | Build or edit a Team Lead or Client form (`kpis`, and for a client `clientName`, `clientEmail`)         |
| `PUT …/assessments/clients/build`              | Build every client slot in one call (shared `kpis`, one `clients` entry per slot, up to `clientsCount`) |
| `PUT …/assessments/secondary-team-leads/build` | Build every secondary Team Lead slot in one call                                                        |
| `POST …/assessments/:type/send-email`          | Send the client email with HR's template                                                                |

### 10.3 Assessors (signed in, narrowed per caller)

| Route                                            | Use                                                                                                                                                                                    |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `GET /pms/view-permissions`                      | Which PMS tabs the caller may see                                                                                                                                                      |
| `GET /pms/cycles`                                | Cycles with headline numbers; assessors get no average                                                                                                                                 |
| `GET …`                                          | One employee: forms, `canSubmit` per form; managers also get the final score, tier and `suggestedAssignee`                                                                             |
| `GET /pms/cycles/:year/forms/:type`              | The HR, L&D or Team Lead forms that were sent, plus `departmentOptions` (departments of every visible form, for the filter); `?search=&departmentId=&status=&assessor=me&page=&limit=` |
| `GET /pms/my-assessments`                        | The caller's queue across open cycles; `?status=&year=`                                                                                                                                |
| `GET /pms/cycles/:year/top-performers/:memberId` | A top performer's profile card                                                                                                                                                         |
| `PUT …/assessments/:type/draft`                  | Save a draft (`can_take_pms_action`)                                                                                                                                                   |
| `POST …/assessments/:type/submit`                | Evaluate the form (`can_take_pms_action`)                                                                                                                                              |

### 10.4 Client link (public)

| Route                              | Use                            |
| ---------------------------------- | ------------------------------ |
| `GET /pms-public/feedback/:token`  | The form as the client sees it |
| `POST /pms-public/feedback/:token` | Submit ratings and remarks     |

### 10.5 Responses and errors

- **One shape per resource:** `data` is the resource itself, whatever the verb. A form is an assessment view on assign, build, draft and submit; a cycle is a cycle summary on list, create and update.
    
- **Paging is optional:** without `page` and `limit` the whole list returns as one page. Paged lists return `pagination: { total, page, limit, totalPages }` (limit 1–100).
    
- **Assignee** on every form: `{ id, name, role, email, avatarUrl }`. `name` and `avatarUrl` come from the assessor's current profile; `role` reads "Employee Experience" for the HR form and "L&D" for the L&D form.
    

| Code | When                                                                                                                                                        |
| ---- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 400  | Invalid ratings or KPIs, missing remarks, promotion answer or client email, form not applicable, not set up, cycle closed, more clients than `clientsCount` |
| 403  | No PMS access, or not the form's assessor                                                                                                                   |
| 404  | Unknown cycle, employee, department or client token                                                                                                         |
| 409  | Cycle exists, form already assigned or evaluated                                                                                                            |

---

## 11\. Configuration

| Variable                                                   | Use                                                 |
| ---------------------------------------------------------- | --------------------------------------------------- |
| `APP_PROD_URL` / `APP_DEV_URL`                             | Frontend address in every PMS link                  |
| `POSTAL_API_KEY`                                           | Sending the emails                                  |
| `PMS_MAIL_FROM`, `PMS_MAIL_FROM_NAME`, `PMS_MAIL_REPLY_TO` | Sender, sender name and reply-to of PMS emails      |
| `PMS_ROSTER_CACHE_SECONDS`                                 | Roster cache per API instance (default 30; 0 = off) |

---

## 12\. Frontend contract

- The backend is authoritative for rules, permissions, cycle state, scores, tiers and tokens. The frontend displays `score`, `overallScore` and `tier` and recomputes nothing.
    
- Show the evaluate action only when `canSubmit` is true for that form.
    
- Show `suggestedAssignee` on a form not yet sent, and `assignee` (with `avatarUrl`) once sent.
    
- Render one Client column or row per `clientsCount`; never derive the count from `clients.length`.
    
- A Team Lead form's items are the KPIs followed by the core values; the submission needs one rating per item and the promotion answer.
    
- Submission body: `{ ratings, remarks, recommendedForPromotion? }`; draft body: `{ ratings (null allowed), remarks? }`.
    
- Use the user and department ObjectIds the API returns as route ids; employee numbers are display text.
    

---

## 13\. Invariants

- One form per employee, cycle and type; each client and secondary Team Lead slot is its own form with its own assignee.
    
- Ratings are whole numbers 1–10; an evaluated form has exactly one rating per item and never changes.
    
- A closed cycle never changes.
    
- A form's weight depends on its group, not on its number of items; several TLs or clients share their group's weight equally.
    
- Nobody rates themselves; only the designated assessor (or HR) submits; the client submits only through the token link.
    
- Assessors never see cycle-wide or per-employee scores.
    
- Emails and reminders never block, undo or fail an action.
    

---

## 14\. Open items

| Item                                                                                                                  | Owner              |
| --------------------------------------------------------------------------------------------------------------------- | ------------------ |
| Show `(5A + B) ÷ 6` as the Team Lead rating on internal employees' forms (section 6.6)                                | Backend + frontend |
| Keep A and B at full precision until the final score (section 6.6)                                                    | Backend            |
| Decide whether setting `pmsTlOverrideUserId` should also move a Team Lead form that is already sent but not evaluated | HR + backend       |