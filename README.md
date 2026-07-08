# fabric-templates

Microsoft Fabric workspace, Lakehouse, KQL database, and Power BI templates for OPAL Foundation member institutions.

## Purpose

This repository will hold the reference workspace templates that member institutions deploy into their own Microsoft Fabric tenant to receive OPAL Foundation-published analytical capability. Each template is designed to be deployable via the Fabric Deployment Pipelines API or via manual workspace creation, and to work against the MortarCAPS Common Data Standard canonical schema in Dataverse and OneLake.

## Initial template families

- **Reporting workspace** — the substrate for the regulatory reporting pipelines (TCSI, HESF, ATEC, HERDC, GBV, Modern Slavery)
- **At-risk analytics workspace** — the Bayesian mastery estimation, engagement signals aggregation, and student success dashboards
- **Cohort confusion mapping workspace** — teaching quality signal aggregation for course convenor use
- **ATEC compact workspace** — Universities Accord compact reporting
- **Real-time intelligence templates** — Eventhouse and Eventstream configurations for streaming substrate use cases

## Status

**Scaffolding.** This repository is a placeholder for the workspace templates under development. Deployment definitions, Power BI semantic models, and Fabric Item exports will be published progressively as the Foundation's analytics engineering programme advances.

## Licence

Apache License 2.0 — see [LICENSE](LICENSE).

## Related

- [OPAL Foundation website](https://opal.foundation)
- [mcds-solution](https://github.com/OPAL-Foundation/mcds-solution) — the canonical schema templates read from
- [reporting-pipelines](https://github.com/OPAL-Foundation/reporting-pipelines) — the pipelines that run in these workspaces
- [Organisation index](https://github.com/OPAL-Foundation)
