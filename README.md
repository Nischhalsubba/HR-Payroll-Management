<div align="center">

# HR Payroll Management

**An HR operations product exploring employee onboarding, administration, permissions, attendance-related workflows, and payroll management.**

![Top language](https://img.shields.io/github/languages/top/Nischhalsubba/HR-Payroll-Management?style=flat-square)
![Last commit](https://img.shields.io/github/last-commit/Nischhalsubba/HR-Payroll-Management?style=flat-square)
![Repo size](https://img.shields.io/github/repo-size/Nischhalsubba/HR-Payroll-Management?style=flat-square)

[Browse source](https://github.com/Nischhalsubba/HR-Payroll-Management/tree/main) · [Issues](https://github.com/Nischhalsubba/HR-Payroll-Management/issues)

</div>

![AtlasHR — HR Payroll Management](https://raw.githubusercontent.com/Nischhalsubba/Nischhalsubba/main/assets/card-hr-payroll-management.png)

**Role:** Product design & front-end implementation — Nischhal Raj Subba, Freelance Lead Product Designer · **Status:** Live demo · [Open demo](https://hr-payroll-management-orcin.vercel.app)

## Overview

**HR Payroll Management** is documented as an operations system rather than just a collection of screens. The project map shows how employees, HR/admin users, business rules, records, permissions, and payroll outcomes relate to one another.

| Audience | Focus |
|---|---|
| Employees | Personal information, status and self-service workflows |
| HR / admins | Employee lifecycle, permissions, records and payroll operations |
| Developers | Domain rules, data state, authorization and UI behavior |
| Designers | Complex workflows, dense tables, states, errors and role clarity |

<details open>
<summary><strong>🏗️ Interactive HR architecture</strong></summary>

```mermaid
flowchart LR
    USER["Employee / HR / admin"] --> UI["HR & payroll interface"]
    UI --> AUTH["Role / permission checks"]
    AUTH --> EMP["Employee records"]
    AUTH --> HR["HR workflows"]
    HR --> PAY["Payroll workflow"]
    EMP --> PAY
    PAY --> RESULT["Payroll / operational outputs"]
    RESULT --> UI
```

</details>

## Operational flow

```mermaid
flowchart TD
    START["User enters workflow"] --> ROLE["Resolve role / permissions"]
    ROLE --> ACTION["Create, review or update HR data"]
    ACTION --> VALIDATE["Validate business rules"]
    VALIDATE -->|Issue| FIX["Explain required correction"]
    FIX --> ACTION
    VALIDATE -->|Valid| SAVE["Persist / confirm change"]
    SAVE --> OUTPUT["Update employee or payroll state"]
```

## Getting started

The maintained Vite application and npm lockfile live in [`app/`](./app), not the repository root. Use Node.js 24.x and npm 11.x (see [`app/package.json`](./app/package.json)):

```bash
git clone https://github.com/Nischhalsubba/HR-Payroll-Management.git
cd HR-Payroll-Management/app
npm ci
npm run dev
```

Run `npm run check` from `app/` to lint, type-check, run Vitest tests and verify the production build. For an end-to-end browser run, use `npm run test:e2e` after installing the required Playwright browsers.

## Product, security & accessibility

HR software handles sensitive information. Keep role boundaries explicit, expose only necessary data, validate changes, avoid leaking secrets or personal records, and preserve useful audit context. Interfaces should support keyboard use, visible focus, readable tables, error recovery, responsive layouts, and clear destructive-action confirmation.

## SEO & discoverability

If the project has public product pages, use accurate terms such as **HR management system, payroll management, employee management, HR operations, workforce administration, and payroll software** only where supported by implemented scope. Private application screens should not be indexed merely for the sake of SEO.

## Contribution flow

```mermaid
flowchart LR
    CHANGE["Workflow / rule change"] --> SECURITY["Review permissions & data impact"] --> BUILD["Implement"] --> TEST["Test roles + edge cases"] --> UX["Review states / accessibility"] --> PR["Pull request"]
```
