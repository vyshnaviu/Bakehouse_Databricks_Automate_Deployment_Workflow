## Automate_Deployment_Workflow

Automated multi-environment deployment of a Databricks Asset Bundle with GitHub Actions. A push to a branch validates the bundle, deploys it to the matching environment (dev, qa or prod) and runs a metadata setup job, with no manual deploy steps.

It deploys the BakeFlow data platform (Bronze, Silver, Gold pipelines on the Bakehouse dataset). The data-loading code and its documentation live in the BakeFlow repository: 

What it does
Deploys one Databricks Asset Bundle to dev, qa and prod from three Git branches
Keeps the bundle free of credentials: host, token and catalog name come from GitHub environments
Creates the catalog, schemas and metadata tables automatically with an idempotent setup job
Uses a separate catalog, workspace folder and name prefix for each environment
How it works
 git push to dev / qa / main
            |
            v
 GitHub Actions workflow (.github/workflows/deploy.yml)
   1. Load the GitHub environment for the branch (secrets and CATALOG)
   2. Install the Databricks CLI
   3. databricks bundle validate
   4. databricks bundle deploy
   5. databricks bundle run setup_metadata_job
            |
            v
 Databricks workspace
   jobs and pipelines (dev- / qa- / prod- prefix)
   bundle files under the environment's root path
