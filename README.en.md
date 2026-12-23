# Business Intelligence portal (demo)

**[Open the live demo](https://tomaco2020.github.io/portal-bi-demo/)** (interface in Spanish) · [Versión en español](README.md)

Demo version of a BI portal I designed and built for a multi-branch distribution company in Argentina. It brings sales,
receivables, inventory, purchasing and finance together in one place, on top of the company's ERP data.

> All data is fictitious and comes from a fixed-seed generator. The original system is private: this demo was written
> separately, without its code, its data or its commercial parameters.

![Sales overview](capturas/ventas.png)

## The problem

Information was spread across the ERP, separate dashboards and spreadsheets. Finding out how much a branch earns, who to
collect from first or which stock to move took time, and two departments could reach different numbers. The portal answers
those questions in one place, with the same rules for everyone.

## What you can try

| Area | Screens |
|---|---|
| Sales | Overview with cross-filtering, ABC Pareto, back-tested trends, quote conversion, opportunity board, step-by-step commissions |
| Receivables | Aging, credit risk with the reasons behind each score, collection calls |
| Inventory and purchasing | Coverage and stockouts, transfers between branches, purchase order tracing, eroded margins, competitor price matching |
| Finance | 13-week cash flow with adjustable assumptions, result by branch, VAT position |
| Platform | Data quality simulator, assistant, role-based access |

Three short tours:

1. **Calidad de datos** (data quality): void or renumber an invoice, run the incremental load, and see the dashboard stay wrong until you reconcile.
2. **Flujo de fondos** (cash flow): increase customer payment delay and find the week when cash runs out.
3. **Rol** (role): switch from Gerencia to Vendedor; the menu and branches change, and costs disappear.

## The original system

ERP (Firebird) → Python incremental load with reconciliation → BigQuery raw tables → SQL views → FastAPI (JWT, roles) → React + ECharts, PDF/Excel reports and an AI assistant.

- 60+ screens, 40+ API modules and 50+ SQL views, in production and used daily.
- **ELT**: raw tables are copied as they are and business logic lives in versioned SQL views, so fixing a rule needs no reload.
- **Reconciliation against the source**: the ERP voids and renumbers documents without updating their modification date, so key-by-key checks detect and repair what the incremental load misses.
- **Figures that add up**: the parts on each screen sum to the total.
- **Server-side permissions**: the menu only mirrors what the API allows.

## How it was developed

1. **Understand the business.** Work out from the existing dashboards and the ERP how each figure is calculated: what net sales means, when an invoice is overdue, which documents don't count.
2. **Bring the data together.** Python ETL into BigQuery, untransformed, with the rules in versioned SQL views.
3. **Validate against the source.** Compare each figure with the ERP before publishing it. This exposed voided or renumbered documents the load was missing and led to the reconciliation checks.
4. **Build module by module.** Sales and receivables first; then inventory, purchasing, accounting, finance and CRM. Each has its own views, API, screens and permissions.
5. **Release often and adjust with users.** 220+ numbered versions between August and December 2026, each documented with its reason and the test behind it.

## What is simulated here

- Calculations run in the browser on the fictitious data.
- The assistant matches keywords and uses no AI. In the original, a language model queries the API with the user's permissions.
- Roles are illustrative: without a server there is no real security.
- Commission rules, scores, expenses and VAT rates by product family are invented.

> The source code is private: this repository only publishes the live demo and its description. © Tomás Arias. All rights reserved.

Author: Tomás Arias
