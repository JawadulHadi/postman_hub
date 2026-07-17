# **Centralized API Collections**

Postman collections and environment configs for all MicroAgility platform projects organized by module, with local and live environments ready to go.

---

## Repository Structure

```markdown
src/
├── APAC-ATS/         # Applicant Tracking System (recruitment workflows)
├── APAC-HRMS/        # HR Management System (leave, profiles, onboarding)
├── Agilebrains/      # AgileBrains EdTech platform
├── IAgility/         # iAgility project management
├── DiaGrams/         # Architecture & flow diagrams
└── Docs/             # Supporting documentation
```

Each project folder contains its Postman collection export and the matching environment files.

---

## Environments

Every project ships with two environments:

| Environment | Target | Use case |
|-------------|--------|----------|
| **Local** | `localhost` | Day-to-day development and debugging |
| **Live** | Deployed server | Staging or production verification |

Switch environments from the Postman environment selector before running requests.

---

## Getting Started

1. Clone this repository.
2. Open **Postman** and go to **File → Import**.
3. Import the collection file from the relevant `src/<project>/` folder.
4. Import the matching environment file (local or live).
5. Select your environment and start testing.

---

## Conventions

- Collections are organized by **module and feature** — keep new endpoints in the correct folder.
- Store base URLs, tokens, and secrets in Postman environment variables. Never hardcode them in requests.
- When you add or update endpoints, export the collection back to this repo so others stay in sync.
- Use placeholder data in saved examples — no real tenant names, candidate PII, or credentials.

---

## Contributing

1. Create a feature branch from `main`.
2. Make your changes and export the updated collection.
3. Commit with a clear message (e.g. `feat(apac-ats): add candidate search endpoints`).
4. Open a pull request for review.

---

## Maintainer

**Jawad Ul Hadi** — Solutions Delivery Team, MicroAgility Services
[linkedin.com/in/jawad-ul-hadi-5316b1261](https://linkedin.com/in/jawad-ul-hadi-5316b1261)
