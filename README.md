# Automate_Deployment_Workflow

Automated multi-environment deployment of a Databricks Asset Bundle using **GitHub Actions and Databricks Asset Bundles (DAB)**.

A push or merge to the configured Git branches automatically triggers bundle validation, deployment to the corresponding environment (Dev, QA, or Production), and metadata initialization through a setup job — without manual deployment steps.

This workflow deploys the **BakeFlow Data Platform**, which includes Bronze, Silver, and Gold pipelines built on the Bakehouse dataset.

The data-loading implementation and its documentation are maintained in the BakeFlow: End-to-End Databricks Data Loading Platform(https://github.com/vyshnaviu/BakeFlow-End-to-End-Databricks-Data-Platform)).

## Features

- **Multi-Environment Deployment:** Deploy a single Databricks Asset Bundle across Dev, QA, and Production using three Git branches.
- **Automated CI/CD:** Trigger validation and deployment automatically through GitHub Actions.
- **Secure Configuration:** Keep the bundle free of credentials. Workspace host, authentication token, and catalog name are supplied through GitHub environments.
- **Automated Metadata Initialization:** Create catalogs, schemas, and metadata tables through an idempotent setup job.
- **Environment Isolation:** Maintain separate catalogs, workspace deployment folders, and resource name prefixes for each environment.
- **Infrastructure as Code:** Manage Databricks notebooks, jobs, and pipelines through YAML configuration files.

## How It Works

```text
             Git Push / Merge
             dev / qa / main
                    |
                    v
          GitHub Actions Workflow
          (.github/workflows/deploy.yml)
                    |
                    v
          1. Load GitHub Environment
             (Secrets and CATALOG)
                    |
                    v
          2. Install Databricks CLI
                    |
                    v
          3. Validate Asset Bundle
             databricks bundle validate
                    |
                    v
          4. Deploy Asset Bundle
             databricks bundle deploy
                    |
                    v
          5. Run Metadata Setup Job
             databricks bundle run
             setup_metadata_job
                    |
                    v
             Databricks Workspace
                    |
             +------+------+
             |             |
             v             v
           Jobs         Pipelines
             |
             v
       Environment-Specific
       Deployment Folders
       and Resource Prefixes
```

## Environment Configuration

| Git Branch | Bundle Target | Deployment Folder | Resource Prefix |
|---|---|---|---|
| `dev` | `dev` | `DEV/<username>` | `dev-<username>-` |
| `qa` | `qa` | `QA` | `qa-` |
| `main` | `prod` | `PROD` | `prod-` |

The `main` Git branch maps to the `prod` Databricks Asset Bundle target.

## Deployment Strategy

Changes are promoted through the following Git branching strategy:

```text
       dev
        |
   Pull Request
        |
        v
       qa
        |
   Pull Request
        |
        v
      main
        |
        v
   Production
```

Each push or merge triggers the corresponding environment deployment automatically.

## GitHub Environment Configuration

Each GitHub environment maintains its own configuration:

| Type | Name | Purpose |
|---|---|---|
| Secret | `DATABRICKS_HOST` | Databricks workspace URL |
| Secret | `DATABRICKS_TOKEN` | Databricks authentication |
| Variable | `CATALOG` | Environment-specific Unity Catalog name |

The catalog is passed to the Databricks CLI through `BUNDLE_VAR_CATALOG`, allowing the same bundle configuration to work across all environments.

## Deployment Automation

The GitHub Actions workflow performs three main operations:

1. **Validate:** Check the Databricks Asset Bundle configuration.
2. **Deploy:** Create or update Databricks notebooks, jobs, pipelines, and associated resources.
3. **Initialize:** Execute the metadata setup job to create the required catalog, schemas, and metadata tables.

## Technologies Used

- Databricks
- Databricks Asset Bundles (DAB)
- GitHub Actions
- Git and GitHub
- Databricks CLI
- YAML
- Unity Catalog

---

**Key Objective:** Implement a repeatable, secure, and automated CI/CD deployment process for managing Databricks resources across Development, QA, and Production environments.
