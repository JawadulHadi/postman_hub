# Postman Hub

Central API development and testing hub for the **APAC HRMS** platform, the **Talentnix ATS** (Applicant Tracking System) and the legacy **iAgility / AgileBrains** consulting platform. This file indexes every collection, environment and document in the workspace.

## Quick start

1. Pick the environment for the system you are testing (see Environments).

2. Fill in the credentials variables for your personas. Never commit real credentials or real employee/candidate data.

3. Run the login request first. Tokens are stored in environment variables and reused by later requests.

4. Run folders top to bottom; requests store ids (department_id, request_id, candidate_token, etc.) for the next ones.

---

## Collections

| Collection | Requests | System | Base URL variable |
| --- | --- | --- | --- |
| APAC HRMS | 135 | APAC HRMS backend (APAC-BE, NestJS) | `{{base_url}}` |
| Requests for flow: APAC-FLOW | 7 | Requests used by the APAC-FLOW Postman Flow | `{{base_url}}` |
| Talentnix - ATS | 155 | Applicant Tracking System | `{{baseUrl}}` |
| Iagility | 217 | iAgility consulting platform backend | `{{API_URL}}`, `{{Server 1}}`, devserver.iagility.com |
| AgileBrains | 213 | AgileBrains consulting platform backend | `{{API_URL}}`, `{{Server 1}}`, server.agilebrains.com |

### APAC HRMS

Complete request set for every controller of APAC-BE. Every response uses the envelope `{ success, data, message, statusCode, timestamp }`. Each request description has a Use cases by perspective table. Requests named (negative) assert a failure status on purpose. Auth routes are throttled (5/min), so add a 15 s runner delay. The collection uses bearer auth with `{{access_token}}`; per-persona tokens are `token_sa`, `token_hr`, `token_coo`, `token_team_lead`, `token_member`, `token_trainer`, `token_recruiter`.

Top-level folders:

- **Health & Info** - service health and info.

- **Auth** - logins per persona, activation, password reset.

- **Users** - user management.

- **Profiles** - employee profiles.

- **Departments** - department administration.

- **Documents** - document handling and storage.

- **HR Agent** - AI policy Q&A, knowledge sources, answer history and feedback.

- **Requests (WFH & Leave)** - work-from-home and leave requests and approvals.

- **Leave Bank** - leave bank tracking, Excel upload, email notifications.

- **Recruitment - Candidate** - contains **Recruitment** (internal candidate workflow) and **Recruitment Public** (candidate token-based public routes: get candidate, clarification form, personal info and documents).

- **Timesheets** - timesheet submission and review.

- **PMS** - Performance Management System, contains:

  - **PMS - Manager** (open cycle, update dates, dashboard, cycle and department detail, assign HR and L&D forms, build Team Lead and Client forms, public client link)

  - **PMS - Client (public)** (open and submit client feedback form, no login)

  - **PMS - Assessor** (list cycles, forms to fill, my queue, member detail, save drafts, submit HR / L&D / Team Lead forms, negative cases)

  - **PMS - Close cycle** (close and reopen a cycle; run last)

  - **PMS - Email (Reminder)** (Login as HR, set reminder dates, check reminder dates and sent dates, send reminders now)

- **Support** - submit support requests, list, update status.

- **AI Logs** - AI usage stats.

- **Session End** - logout / cleanup.

### Requests for flow: APAC-FLOW

Seven requests consumed by the APAC-FLOW Flow: HRMS Login, HRMS Get User, HRMS Manage Request, HRMS PMS Dashboard, HRMS Manage Department, HRMS Recruitment, Ask HR Agent. They target the APAC-BE routes (`/auth/login`, `/users/{{user_id}}`, `/requests`, `/pms/dashboard`, `/departments`, `/recruitment/candidates`, `/hr-agent/ask`).

### Talentnix - ATS

Applicant Tracking System API. Uses `{{baseUrl}}` and a JWT (`{{jwtToken}}`).  
Top-level folders: Authentication, Analytics, Search, Organizations, Templates (pipelines, Folders, Scorecards with Submissions, Positions with Categories / Departments / Job Templates / Template Folders / Bulk Operations, Messaging Module with Template Variables / Attachments / Email Templates / Folders / Default Subject), Roles, Teams, Members, Jobs, Applicant, Careers, Domains, Recruitment Pilot, Applications, Tasks, Emails Tracking (with Webhooks).

### Iagility

Backend API surface of the iAgility consulting platform. Requests target both local servers and the live devserver.iagility.com endpoint.  
Folders: Technical Skill Route, COTS Routes, adminRoutes, JobRoutes, ClientRoutes, User microRoutes, Consultant MicroRoutes (with ALL Consultant Filter), OrConsultant, PublicProjects, talentSearch, Contact Us Form, FCM (push notifications), Application, Business Skill Route. Also two top-level requests.

### AgileBrains

Same API surface as Iagility, pointed at server.agilebrains.com and local servers.  
Folders: Business Skill Route, Technical Skill Route, COTS Routes, adminRoutes, JobRoutes, ClientRoutes, User microRoutes, Consultant MicroRoutes (with ALL Consultant Filter), OrConsultant, PublicProjects, talentSearch, Contact Us Form, FCM, Application. Also six top-level requests.

Note: some Iagility and AgileBrains requests still use hardcoded hosts or localhost:3080; prefer the variables.

---

## Environments

### APAC HRMS (APAC-BE)

| Environment | Purpose |
| --- | --- |
| APAC-BE-LOCAL | Local development server |
| APAC-BE-DEV | Shared dev server |
| APAC-BE-PROD | Live production. Be careful: requests change real data and send real emails |

All three share the same 77 variable keys: `base_url`, `frontend_url`; credentials per persona (`sa_`, `hr_`, `coo_`, `team_lead_`, `member_`, `trainer_`, `recruiter_` + `username` / `password`); tokens and ids (`access_token`, `user_id`, `active_role`, `token_`, `_user_id`); working values (`department_id`, `request_id`, `employee_id`, `document_id`, `candidate_token`, `support_id`, `timesheet_id`, `answer_id`, `knowledge_source_id`, etc.); PMS values (`pms_year`, `pms_department_id`, `pms_client_token`).

### Talentnix ATS

| Environment | Purpose |
| --- | --- |
| TalentNix-ATS-3030 | Local server on port 3030 |
| TalentNix-ATS-4410 | Local server on port 4410 |
| TalentNix-ATS-Dev | Dev server |
| TalentNix-ATS-Prod | Live production |

Shared variables: `baseUrl`, `jwtToken`, `userId`, `organizationId`, `email`, `password`, `invitationToken`, `resetToken`, and entity ids (`roleId`, `pipelineId`, `scorecardId`, `folderId`, `templateId`, `attachmentId`, `positionId`, `jobTemplateId`, `positionFolderId`, `jobId`, `applicationId`, `teamId`, `taskId`, `categoryId`, `departmentId`, `applicantId`, `hiringManagerId`, `message_folder_Id`, `publicSlug`, `domainId`), plus `testEmail`, `testPhone`, `orgSlug`. 3030 and Dev additionally hold `emailId`; 4410 and Prod hold `domain`; 4410 holds `notesId` / `notesid`.

---

## Documents

| Document | Description |
| --- | --- |
| WORKSPACE-README | This file |
| APAC-BE Module Map | Dependency graph of the 18 modules under AppModule, the five-module people core (Auth, User, Profile, Department, Request), and confirmed import cycles |
| APAC PMS - Design | Design reference for the Performance Management System: cycles, forms, assessors, scoring and tiers, data model and API |
| APAC Resources Agent | Master guide for the internal assistant answering APAC policy questions from the 10 official APAC Resources documents: system prompt, setup, evaluation tests, go-live and monitoring |
| Leave Bank - Architecture | Leave Bank module architecture: controller, service, repository, Excel processing, utilities, validators and API endpoints |

---

## Conventions

- Use placeholder data (Jane Doe, mailinator.com); never real employee or candidate PII.

- Keep secrets in environment variables or the vault, not in requests or docs.

- Document each request with Route, Access, and a Use cases by perspective table.

- Run PMS - Close cycle last; a closed cycle is read-only.
