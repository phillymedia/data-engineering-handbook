# The Inquirer Data Platform

This page gives an overview of how the pieces of our data platform fit together. Each repository's README goes into the details.

## Repositories
Our platform is spread across five repositories:

- [inq-data-resources](https://github.com/phillymedia/inq-data-resources) holds the Python connectors (built on [vestapol](https://github.com/phillymedia/vestapol)) that extract data from our vendors and load it into the warehouse. Every merge to `main` builds a new Docker image, and Airflow always pulls the latest one, so merging is effectively a deploy.
- [inq-warehouse-dags](https://github.com/phillymedia/inq-warehouse-dags) holds the YAML configs that `dags/dag_builder.py` turns into Airflow DAGs. Merging syncs them to our Composer environment, so deleting a config deletes its DAG.
- [inq-warehouse-terraform](https://github.com/phillymedia/inq-warehouse-terraform) manages our GCP infrastructure, our dbt Cloud jobs and the settings for these GitHub repos. Pull requests get the Terraform plan as a comment, and merging applies it.
- [inquirer-dbt](https://github.com/phillymedia/inquirer-dbt) is our dbt project. dbt Cloud runs whatever is on `main`.
- dbt-ga4 is our fork of Velir's GA4 dbt package, with changes for dbt Fusion. inquirer-dbt pins its `support-fusion` branch.

## Ingestion

### Vestapol Connectors
Most of our vendor data (APIs, SFTP servers and S3 buckets) comes in through the connectors in inq-data-resources:
```
vendor API / SFTP / S3
  → Airflow (Composer "inq-warehouse-airflow-test", our production environment) runs the connector
  → gs://inq-warehouse-data-catalog-<vendor>/
  → a BigQuery external table in data_catalog_<vendor>
  → dbt staging models → marts in `analytics`
```

### Google Exports
- **GA4** exports to the `ga360-173318` project. When a new export table lands, a log sink publishes a message to Pub/Sub, and a sensor DAG triggers the GA4 dbt Cloud job (669274).
- **Firebase** Crashlytics and Cloud Messaging export to the `com-philly-phillydotcom` project.
- **GCP billing** exports to `ga360-173318.billing`.

#### Managed in Terraform
- **Salesforce CRM** is loaded into `salesforce_crm` by the BigQuery Data Transfer Service (see `salesforce.tf`).
- **Braze Currents** exports to GCS, and an hourly scheduled query merges it into BigQuery (see `braze.tf`).

### External Loaders
A few sources are loaded by tools outside of these repos:
- **Fivetran** loads Braze, YouTube, Google Play, the Apple App Store, Facebook, LinkedIn and Twitter. The `facebook_refresh_token` DAG refreshes the Facebook token every 58 days.
- **windsor.ai** loads TikTok.
- **Stitch** and **Informatica** are retired. Their tables (`sfmc_batch`, Eventbrite, SFMC `marketingcloud`, and the `dsi_*` and `salesforce_subscription_data` tables in `inq-circulation`) are frozen history.

There are also a few frozen legacy tables in `ga360-173318` that nothing loads anymore: `consumer_data` (arc2hermes, hermes_typesetting), `arc_content_feed` and `editorial_analytics`.

## Transformation and Scheduling
Our dbt project runs in dbt Cloud, and its jobs are defined in `dbt_cloud.tf` in inq-warehouse-terraform. Most of them are triggered by Airflow once their source data has landed, including the daily Production Run at 11:00 UTC. The [inq-warehouse-dags README](https://github.com/phillymedia/inq-warehouse-dags#dags-that-trigger-dbt-cloud-jobs) lists which DAG triggers which job. New jobs should be scheduled in dbt Cloud instead.

## Who Uses the Data
- **Hex** is our main analysis tool. It reads the endorsed models in `analytics` and our dbt semantic layer, with the guides in inquirer-dbt's `hex_guides/` as context for its AI.
- **Looker Studio** is our dashboard tool, and it mostly reads the semantic-layer export models (the `exp_*` tables in `analytics`).
- **GrowthBook** reads experiment metrics from the saved queries in `models/marts/core/growthbook_metrics/`.
- **Steep** is synced after each Airflow-triggered dbt job.
- **Subsets** only has access to its own dataset, `analytics_subsets`, which is built from `models/subsets_external/` and includes PII.
- **BlueConic** reads the `models/blueconic/` outputs through a service account.
- **Permutive** gets a weekly export of the `rpt_permutive_*` tables from the `Permutive_export` DAG.

## Alerting
All alerts go to Slack **#data-engineering-alerts**: Airflow DAG failures (through Opsgenie), dbt test failures (through Elementary) and GitHub Actions deploy failures.

## GCP Projects
- `inq-warehouse` is our main project: the warehouse itself (`analytics`, `data_catalog_*`), Composer, buckets and secrets.
- `ga360-173318` holds the GA4, Universal Analytics and Firebase exports, the billing export and some legacy datasets.
- `inq-circulation` holds circulation data (`Subscription_Data`).
- `com-philly-phillydotcom` is the mobile app's Firebase project (Cloud Messaging and Crashlytics).

## Where to Start When Something Looks Wrong
- **A vendor's data is stale:** start with the DAG run in Airflow and read the task's log. If the connector is failing to authenticate, check the vendor's credential in Secret Manager (`airflow-variables-<name>`).
- **A mart is stale or wrong:** look at the dbt Cloud job run, then at the Airflow DAG that triggers it.
- **Someone needs access to something:** add the IAM binding in inq-warehouse-terraform. It's applied when the pull request is merged.
