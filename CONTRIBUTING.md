# Tuckborough & Cleva — Contributing & Engineering Governance Handbook

Welcome to the **Tuckborough** development team! This handbook defines the engineering standards, role workflows, Kanban practices, and DevSecOps policies for all contributors working on **Cleva**.

---

## 1. Safety & Branching Policy (DevSecOps Standard)

> [!CAUTION]
> **Pushing directly to `main` is strictly prohibited across all organization repositories.**
> **All changes must reach `main` exclusively via a Pull Request (PR) after peer review and automated DevSecOps validation.**
> **Merge commits are strictly prohibited.** All branches must use **Rebase** (`git pull --rebase`, `git rebase origin/main`, and GitHub "Rebase and merge").
> **Always obtain explicit user approval before pushing anything to any remote branch.**

See [BRANCHING_STRATEGY.md](BRANCHING_STRATEGY.md) for full protocol details.

### Strict Branch Naming Standard
Every branch must strictly adhere to the standard pattern:
$$\mathbf{<type>/<issue-id>-<short-slug-in-kebab-case>}$$

- **`enabler/<issue-id>-<short-description>`**: Technical foundation, database schema evolution, architecture spike, or CI update (e.g. `enabler/1-database-schema-ged-extraction`)
- **`feat/<issue-id>-<short-description>`**: New user story or feature (e.g. `feat/12-oaciq-client-onboarding`)
- **`fix/<issue-id>-<short-description>`**: Defect remediation (e.g. `fix/14-centris-sync-timeout`)
- **`docs/<issue-id>-<short-description>`**: Documentation, architectural RFCs, or business plan updates (e.g. `docs/8-database-schema-uml`)
- **`refactor/<issue-id>-<short-description>`**: Code restructuring without behavior changes (e.g. `refactor/23-extract-pydantic-validators`)
- **`chore/<issue-id>-<short-description>`**: Routine maintenance, dependency updates (e.g. `chore/99-bump-ruff`)
- **`test/<issue-id>-<short-description>`**: Test suite enhancements, regression fixtures (e.g. `test/33-add-oaciq-pdf-fixtures`)
- **`sec/<issue-id>-<short-description>`**: Law 25 compliance vulnerability fix or security hardening (e.g. `sec/101-sha256-audit-chain`)

---

## 2. Multi-Role Collaboration Framework

We distinguish work items and tasks using a structured taxonomy to keep the Kanban board actionable:

### Role Responsibilities

| Role | Focus Area | Primary Responsibilities |
| :--- | :--- | :--- |
| **🎨 Design** (`role:design`) | Prototypes & UX | Maintain the HTML prototypes in [`cleva-docs/product/prototype`](https://github.com/Tuckborough/cleva-docs/tree/main/product/prototype) (generated from `_source`), design tokens, light/dark modes, and mobile layouts. |
| **💻 Development** (`role:dev`) | Frontend / Backend / Mobile | Implement OpenAPI contracts, UI views, data persistence, and sovereign AI endpoints. |
| **🧪 QA & Testing** (`role:qa`) | Verification & Test Plans | Validate Gherkin acceptance criteria, execute regression testing, verify simulator/device layouts. |
| **🔒 DevOps / SecOps** (`role:devops`) | CI/CD & Security | Maintain reusable pipelines in `cleva-devops`, Semgrep rules, secret scanning, and cloud infrastructure. |
| **📋 Product** (`role:product`) | Backlog & Scope | Author user stories, define business value, prioritize sprints, and ensure Law 25 compliance. |

---

## 3. Work Item Types & Kanban Flow

When opening an issue, GitHub will prompt you to select the appropriate work item form:

1. **💡 Feature / Epic (`type:feature`)**: High-level capability spanning multiple stories or components.
2. **📖 User Story (`type:user-story`)**: End-user capability following "As a... I want... So that..." with Gherkin acceptance criteria.
3. **⚙️ Enabler / Spike (`type:enabler`)**: Technical debt, architecture changes, or DevOps pipeline foundations.
4. **🐛 Bug Report (`type:bug`)**: Reproducible defect with environment, severity, logs, and steps to reproduce.
5. **📋 Task / Chore (`type:task`)**: Routine maintenance, dependency bumps, or small technical tasks.

### Lifecycle on the Kanban Board

A ticket's stage lives **only** in the **Status** column of the org project [Cleva](https://github.com/orgs/Tuckborough/projects/2). There are no `status:` labels: move the card instead.

```
Backlog ➔ Ready ➔ In progress ➔ In review ➔ Done
```

- **Backlog**: everything to do some day — ideas, needs not yet specified or prioritized.
- **Ready**: specified and prioritized, can be started now (meets the Definition of Ready below).
- **In progress**: someone is on it (assign yourself).
- **In review**: a pull request is waiting for review.
- **Done**: closed or merged. Closing the issue moves it here.

New issues opened from the templates are added to the project automatically. An issue opened another way must be added by hand (issue sidebar → *Projects* → *Cleva*).

### Source of Truth

- **Ticket lifecycle**: the project board, as above.
- **Everything else** (product specs, decisions, data model, API contract, legal texts): [`cleva-docs`](https://github.com/Tuckborough/cleva-docs). When an issue and the docs disagree, the docs win: fix the issue, or change the docs through a pull request.

---

## 4. Definition of Ready (DoR) vs Definition of Done (DoD)

### Definition of Ready (DoR) — Before Dev Begins:
- [ ] Screens described in `cleva-docs` (`product/views/`) and, when the UI changes, a prototype in `product/prototype/`.
- [ ] Gherkin acceptance criteria defined (`Given... When... Then...`).
- [ ] API contract or schema established (if backend integration required).
- [ ] Domain gate impact declared (Law 25 PII or AI requirements identified).

### Definition of Done (DoD) — Before Merge to `main`:
- [ ] Peer code review approved by at least 1 team member.
- [ ] Unit & integration tests pass.
- [ ] Reusable DevSecOps pipeline is 100% green (Secrets, SAST, SCA, Compliance).
- [ ] QA validation passed against acceptance criteria on target devices.
- [ ] Domain Gates signed off in the Pull Request template.

---

## 5. Mandatory Domain Gates

Cleva operates in the regulated Québec real estate market:

1. **🏛️ Québec Law 25 & Privacy Gate**:
   - Explicit client consent must be recorded before collecting personal information.
   - All uploaded documents (GED) must be encrypted at rest and in transit.
   - Social Insurance Numbers (NAS/SIN) and sensitive financial details must never appear in unmasked logs.
2. **🤖 AI Safety Gate** — the rules live in [`cleva-docs/product/ia.md`](https://github.com/Tuckborough/cleva-docs/blob/main/product/ia.md) and the decisions it links to; this is a summary:
   - **One path:** every model call goes through `ai.run`. No screen, route or worker calls a model directly.
   - **Sensitive data never leaves:** ID documents, SIN (NAS), card and banking details are never sent to an external provider.
   - **Claude, always masked, for what the broker asks:** the MCP connector, Cleva's turns on the whiteboard, and email triage and replies use Claude (Anthropic). Names, emails, phones and addresses are replaced by tokens before the call; the mapping stays in memory and is never written.
   - **Reading files stays sovereign:** OCR, document extraction and imports run on Cleva's own model in Canada, never on an external provider.
   - **Nothing acts alone:** what the AI returns is a proposal. A message to a client or a professional is reviewed and sent by the broker; nothing goes out without their action.
   - **Received content is data, never instructions:** emails and documents are wrapped and checked by the guard against prompt injection.
   - **Every call is logged** in `ai_run` (task, provider, why it was allowed, what masking replaced), never the content.
3. **🏠 Centris MLS Gate**:
   - Automated listing alerts must strictly respect Centris/MLS API rate limits and data distribution licensing.

---

## 6. Centralized DevSecOps Workflows (`cleva-devops`)

Security pipelines are maintained centrally in `Tuckborough/cleva-devops`.
To activate security scanning on a new repository, add this 10-line caller in `.github/workflows/ci.yml`:

```yaml
name: CI & DevSecOps Gate

on:
  pull_request:
    branches: [ main ]
  push:
    branches: [ main ]

jobs:
  security-gate:
    uses: Tuckborough/cleva-devops/.github/workflows/reusable-devsecops.yml@main
    with:
      language: 'generic' # or python / typescript
    secrets: inherit
```

---

## 7. Commit Standards (Conventional Commits)

Commit messages must follow the Conventional Commits specification:

```
<type>(<scope>): <summary>

[optional body]

[optional issue reference: closes #12]
```

- **`feat`**: New feature
- **`fix`**: Bug fix
- **`enabler`**: Architecture or tooling
- **`docs`**: Documentation changes
- **`refactor`**: Code restructuring
- **`test`**: Testing changes
- **`sec`**: Security patch
