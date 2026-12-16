# AI CFO Platform

An AI-powered finance platform that automates month-end close, reconciliation
and financial reporting, and answers finance questions in plain English.
Built for a (fictional) multi-entity retail group as a full-lifecycle learning project.

## Repository layout

| Folder | What lives there | Owner |
|---|---|---|
| `services/ledger-service/` | General ledger and reports (Java, Spring Boot) | Squad 2 |
| `services/ai-service/` | AI copilot and agents (Python, FastAPI) | Squad 3 |
| `services/web-app/` | Dashboards and UI (React, TypeScript) | Squad 5 |
| `infra/` | Cloud infrastructure (Terraform, AWS) | Platform |
| `docs/adr/` | Architecture decision records | Architecture |
| `.github/workflows/` | CI/CD pipelines | Platform |

## How to contribute

1. Create a branch named after the ticket: `ACFO-<number>-short-description`
2. Commit with the ticket ID: `ACFO-12: add P&L endpoint`
3. Push and open a pull request into `main`
4. The **CI gate** check must pass before merging

## Known gaps

- Required approvals is 0 while there is a single contributor; reviews happen
  through the review process documented per ticket.
