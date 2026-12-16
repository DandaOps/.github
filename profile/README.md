# DandaOps

**Data & Analytics on Databricks, as code.** Terraform and Declarative Automation Bundles for Azure and AWS:
from an empty Databricks account to data products deployed dev → test → prod, with GitHub OIDC everywhere,
no stored secrets and [least privilege](https://github.com/DandaOps/databricks-bootstrap-framework#least-privilege)
per identity (every plan is shown in the pull request, no pull request gets a token).

## How it fits together

Three steps. Each step has a **framework** (reusable code, released by tag) and a **deployments template**
(YAML only). You copy the template and fill in the values. You never edit the framework.

```
 Phase 0         1. Bootstrap            2. Platform                          3. Data products
 Databricks  →   once, run locally   →   CI, per environment            →    CI, one repo per product
 account         state · identities      1-account → 2-cloud →               jobs · pipelines · SQL · ML · apps
                 GitHub repos            3-registration → 4-workspace         dev → test → prod
```

| Step | What it does | Framework | Template | Run by |
|---|---|---|---|---|
| **0. Phase 0** | The customer creates the Databricks account and hands over the account ID | — | [PHASE-0.md](https://github.com/DandaOps/databricks-bootstrap-deployments-template/blob/main/PHASE-0.md) | customer |
| **1. Bootstrap** | Terraform state, CI identities with OIDC trust, Databricks automation service principals, and the customer's private platform and product repositories with their GitHub environments | [bootstrap-framework](https://github.com/DandaOps/databricks-bootstrap-framework#what-it-creates) | [bootstrap-deployments-template](https://github.com/DandaOps/databricks-bootstrap-deployments-template) | admin, locally, once |
| **2. Platform** | Account groups and metastores, cloud network, storage and workspace, workspace registration, Unity Catalog, compute and security | [platform-framework](https://github.com/DandaOps/databricks-platform-framework#stages) | [platform-azure-deployments-template](https://github.com/DandaOps/databricks-platform-azure-deployments-template) · [platform-aws-deployments-template](https://github.com/DandaOps/databricks-platform-aws-deployments-template) | CI, on merge |
| **3. Data products** | One bundle per product: ingestion jobs, pipelines, dashboards, ML, apps | [asset-bundles-framework](https://github.com/DandaOps/databricks-asset-bundles-framework#use-the-template) | [asset-bundles-deployments-template](https://github.com/DandaOps/databricks-asset-bundles-deployments-template) | CI, on merge |

## Quick start

1. **Phase 0.** Get the Databricks account ID: [PHASE-0.md](https://github.com/DandaOps/databricks-bootstrap-deployments-template/blob/main/PHASE-0.md).
2. **Bootstrap.**
   - Create a private copy of the bootstrap template and fill in `bootstrap.yaml`.
   - Run it once: [runbook](https://github.com/DandaOps/databricks-bootstrap-deployments-template#4-run-bootstrap).
   - It creates the platform repository (from the Azure or AWS platform template, by `cloud:`) and one repository per data product.
3. **Platform.**
   - In the platform repository bootstrap created, fill in the YAML: [YAML reference](https://github.com/DandaOps/databricks-platform-framework#yaml-reference).
   - Open a pull request: CI shows the plan of every affected stage in every environment.
   - Merge: CI applies the stages in order ([what runs when](https://github.com/DandaOps/databricks-platform-azure-deployments-template#what-runs-when)).
4. **Data products.**
   - In each product repository, open the one-time init pull request: [one-time init](https://github.com/DandaOps/databricks-asset-bundles-deployments-template#one-time-init-first-pull-request).
   - After that, every merge deploys dev → test → prod.

Every optional feature (Private Link, customer-managed keys, serverless networking, compliance profile,
Delta Sharing, Lakehouse Federation, ML, apps, …) is switched on in YAML. The defaults are minimal and secure.

What the modules cover: the [module list](https://github.com/DandaOps/databricks-platform-framework#layout), and
every resource of the Databricks provider with where it is handled (platform, bundles, or not used and why):
[provider coverage](https://github.com/DandaOps/databricks-platform-framework/blob/main/docs/provider-coverage.md).

## Using the modules on their own

The frameworks are also module libraries. Pin a module by tag, like a registry module:

```hcl
source = "git::https://github.com/DandaOps/databricks-platform-framework.git//modules/azure/networking?ref=v0.1.0"
```

Examples with every input:
- [bootstrap modules](https://github.com/DandaOps/databricks-bootstrap-framework#using-modules-directly)
- [platform modules](https://github.com/DandaOps/databricks-platform-framework#using-modules-directly)
- [bundle template and dbx_lib](https://github.com/DandaOps/databricks-asset-bundles-framework#using-the-framework-directly)

## Versions

Frameworks are released as immutable tags (`v0.1.0`, …). A deployments repository pins one tag in
`cicd.yaml` (`framework.ref`). To upgrade, change that line in a pull request. Terraform, provider and CLI
versions are pinned and move only with a new tag:
[upgrading](https://github.com/DandaOps/databricks-platform-framework#upgrading-terraform-and-providers).

## License

Proprietary — all rights reserved. Use requires a written license agreement: https://github.com/DandaOps
