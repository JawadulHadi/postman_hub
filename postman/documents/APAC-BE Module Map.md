# APAC-BE Module Map

Dependency graph · APAC-BE

## APAC - Modules Map

Every `@Module` under `AppModule`, read from the module files. An arrow points from the module that imports to the module it imports. Five people modules form one tightly cyclic core that nine other modules lean on.

| Stat                             | Value  |
| -------------------------------- | ------ |
| Modules under AppModule          | **18** |
| Modules import UserModule        | **8**  |
| Confirmed import cycles          | **4**  |
| Unused imports that close cycles | **2**  |

---

## Overview

Feature modules on top, what they depend on below. The five people modules are folded into one node here and opened up in the next diagram. Infrastructure modules (Database, Cache, Shared, Config) are left out of the drawing and listed further down.

``` markdown
RANK 0 · FEATURES
┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ Pms          │  │ Recruitment  │  │ LeaveBank    │  │ Support      │  │ Hr-Agent     │  │ Timesheet    │
│ modules/pms  │  │ modules/     │  │ modules/     │  │ modules/     │  │ modules/     │  │ via          │
│              │  │ recruitment  │  │ leave-bank   │  │ support      │  │ hr-agent     │  │ Procurement  │
│ 0 IN         │  │ 0 IN         │  │ 0 IN         │  │ 0 IN         │  │ 0 IN         │  │ 1 IN         │
└──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └──┬────┬──────┘  └──────┬───────┘
       │                 │                 │                 │             │    │                │
       ▼                 ▼                 ▼                 ▼             ▼    ▼                ▼
┌──────────────────────────────────────────────────────────────────────────────┐  ┌──────────────┐  ┌──────────────┐
│ People core                                                                  │  │ Document     │  │ Ai → AiLogs  │
│ 5 modules · cyclic · see below                                               │  │ modules/     │  │ 2 modules ·  │
│ 5 IN                                                                         │  │ document     │  │ chain        │
└──────────────────────────────────────────────────────────────────────────────┘  │ 1 IN         │  │ 2 IN         │
                                                                                  └──────────────┘  └──────────────┘
RANK 1 · DEPENDENCIES

 ```

**Figcaption:** 9 nodes · people core = Auth, User, Profile, Department, Request · Ai node = AiModule importing AiLogsModule · Timesheet's 1 in is ProcurementModule

---

## The people core

Imports drawn top to bottom by depth. The highlighted back-edge is the cycle every other module touches: User and Profile import each other. The other back-imports are listed under the diagram rather than drawn, so the graph stays readable.

``` text
RANK 0
┌──────────────────────────────┐
│ Auth                         │
│ auth.module.ts               │  1 IN
└──────────────┬───────────────┘
               │
               ▼
RANK 1
┌──────────────────────────────┐
│ User                         │
│ user.module.ts               │  8 IN
└──────┬───────────────┬───────┘
       │               │
       ▼               ▼
RANK 2
┌──────────────────────────────┐  ┌──────────────────────────────┐
│ Profile                      │  │ Department                   │
│ profile.module.ts            │  │ department.module.ts         │  4 IN
│ 5 IN                         │  │                              │
└──────┬───────────────────────┘  └──────────────────────────────┘
       │
       │  ╔══════════════════════════════════════════════════════╗
       │  ║  CYCLE: Profile → User (dashed accent back-edge)    ║
       │  ╚══════════════════════════════════════════════════════╝
       │
       ▼
RANK 3
┌──────────────────────────────┐
│ Request                      │
│ request.module.ts            │  1 IN
└──────────────────────────────┘

 ```

**Figcaption:** Fan-in counts every importing module except AppModule · not drawn: Profile → Auth, Department → User, Department → Profile, Request → User (runtime only)

---

## Cycles

A cycle is listed only when both directions were confirmed in the module files. Each fix is a suggestion; no code was changed.

### User ↔ Profile `Highlighted`

`user.module.ts` imports `forwardRef(() => ProfileModule)`; `profile.module.ts` imports `forwardRef(() => UserModule)`. ProfileService reads users with `getUserById`, `getAllUsers` and `fetchExecutives`.

**Fix:** Move those three read-only lookups into a small user-directory provider in the user domain that imports nothing from Profile or Department, and let Profile depend on it instead of the whole UserModule.

### User ↔ Department

`user.module.ts` imports `forwardRef(() => DepartmentModule)`; `department.module.ts` imports `forwardRef(() => UserModule)`. DepartmentService calls `getUser` and `getUserById`.

**Fix:** The same user-directory provider removes this one too: Department needs only reads.

### Profile ↔ Department

`profile.module.ts` imports `forwardRef(() => DepartmentModule)`; `department.module.ts` imports `forwardRef(() => ProfileModule)`. Nothing in `src/modules/profile/` uses DepartmentService.

**Fix:** Delete the unused DepartmentModule import from `profile.module.ts`; Department keeps its import for `getProfileByUserId`.

### Auth → User → Profile → Auth

`auth.module.ts` imports UserModule, UserModule imports ProfileModule, and `profile.module.ts` imports `forwardRef(() => AuthModule)`. Nothing in `src/modules/profile/` uses AuthService or JwtService.

**Fix:** Delete the unused AuthModule import from `profile.module.ts`.

### User ↔ Request `Runtime only`

`user.module.ts` imports `forwardRef(() => RequestModule)`, but `request.module.ts` does not import UserModule: RequestService resolves UserService with `moduleRef.resolve(…, { strict: false })`. The dependency is real but invisible in the module graph.

**Fix:** Have Request import the user-directory provider explicitly; User only calls `deleteRequestsByUser` when an account is disabled.

---

## Most depended-on

| Module               | Imported by | Importers                                                                                           |
| -------------------- | ----------- | --------------------------------------------------------------------------------------------------- |
| **UserModule**       | 8           | Auth, Department, Hr-Agent, LeaveBank, Pms, Profile, Recruitment, Support · plus Request at runtime |
| **ProfileModule**    | 5           | Department, LeaveBank, Pms, Recruitment, User                                                       |
| **DatabaseModule**   | 5           | Auth, Department, Profile, Request, User                                                            |
| **DepartmentModule** | 4           | Pms, Profile, Recruitment, User                                                                     |
| **AiModule**         | 2           | Hr-Agent, Timesheet                                                                                 |

---

## Infrastructure and other notes

- **Global modules** give their providers to every module without an import edge: `CacheModule` (`@Global`, Nest cache, Redis in production), `SharedModule` (`@Global`: Config, Throttler, three app-wide interceptors and the throttler guard) and `ConfigModule.forRoot({ isGlobal: true })`.
    
- **DatabaseModule** wraps `MongooseModule.forRootAsync` and exports nothing. The connection is app-wide once AppModule imports it, so its five other imports add nothing.
    
- **App-wide providers:** `APP_FILTER` GlobalExceptionFilter (AppModule), `APP_GUARD` AuthGuard (AuthModule), `APP_GUARD` ThrottlerGuard and three `APP_INTERCEPTOR`s (SharedModule).
    
- **forwardRef without a cycle:** LeaveBankModule wraps its ProfileModule and UserModule imports in `forwardRef`, but neither imports LeaveBank back.
    
- **Runtime lookups:** Department, LeaveBank, Profile, Recruitment, Request and User resolve services with `moduleRef.resolve(…, { strict: false })`. Only Request has no matching import.
    
- **ProcurementModule** only imports TimesheetModule; it has no providers or controllers of its own.
    

---

## All imports

| Module            | Imports (project modules)                                      | Exports                                   |
| ----------------- | -------------------------------------------------------------- | ----------------------------------------- |
| AuthModule        | User (forwardRef), Database                                    | AuthService, JwtModule                    |
| UserModule        | Request, Department, Profile (all forwardRef), Database, Cache | UserService, UserRepository               |
| ProfileModule     | Auth, User, Department (all forwardRef), Database              | ProfileService, ProfileRepository         |
| DepartmentModule  | User, Profile (both forwardRef), Database                      | DepartmentService                         |
| RequestModule     | Database                                                       | RequestService, RequestRepository         |
| DocumentModule    | —                                                              | DocumentService                           |
| LeaveBankModule   | Profile, User (both forwardRef)                                | LeaveBankService, LeaveBankRepository     |
| RecruitmentModule | User, Department, Profile                                      | RecruitmentService, RecruitmentRepository |
| SupportModule     | User                                                           | —                                         |
| PmsModule         | User, Profile, Department                                      | —                                         |
| Hr-AgentModule    | User, Ai, Document                                             | —                                         |
| ProcurementModule | Timesheet                                                      | —                                         |
| TimesheetModule   | Ai                                                             | —                                         |
| AiModule          | AiLogs                                                         | UnifiedAiService                          |
| AiLogsModule      | —                                                              | AiLogsService                             |

---

_Read from src/**/\*.module.ts and moduleRef lookups · 3 Dec 2026_