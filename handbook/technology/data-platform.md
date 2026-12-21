# The Inquirer Data Platform

_Last reviewed December 2026. Each repo's README covers the details; this page shows how the repos fit together._

## The five repos
| Repo | What it holds | Deploys how |
|---|---|---|
| [inq-data-resources](https://github.com/phillymedia/inq-data-resources) | Python extract/load connectors built on vestapol, plus the k8s entrypoint scripts and the Elementary CLI configuration | Merge to `main` builds and pushes `us-central1-docker.pkg.dev/inq-warehouse/prod-airflow-worker/inq-airflow-images`. The image is untagged, so the next DAG run uses it. |
| [inq-warehouse-dags](https://github.com/phillymedia/inq-warehouse-dags) | YAML DAG configs that `dags/dag_builder.py` turns into Airflow DAGs | Merge to `main` rsyncs the files to the Composer bucket. Deleting a config deletes its DAG. |
| [inq-warehouse-terraform](https://github.com/phillymedia/inq-warehouse-terraform) | GCP infrastructure (buckets, datasets, IAM, secrets, Composer, reservations), dbt Cloud jobs, GitHub repo settings | A PR posts the plan. Merge to `main` auto-applies. |
| [inquirer-dbt](https://github.com/phillymedia/inquirer-dbt) | dbt project: staging, marts, semantic layer, Hex guides | Merge to `main` is the deploy. dbt Cloud prod env 171533 runs `main`. |
| dbt-ga4 (fork, currently `EvavW/dbt-ga4`) | Fusion-compatible fork of Velir's GA4 package | inquirer-dbt pins the `support-fusion` branch. |

Related repos not covered here: `phillymedia/vestapol` (the connector base library, on PyPI), `phillymedia/dbt-cloud-action`, `septa-extractor`, `tap-auth0-v2`.

## How data flows in

**1. Vestapol connectors.** This is most vendors.
```
vendor API / SFTP / S3
  → Composer (env "inq-warehouse-airflow-test", which is PRODUCTION)
      KubernetesPodOperator in namespace k8s-composer, image inq-airflow-images
      secrets: Secret Manager "airflow-variables-<name>" → Airflow Variable → pod env var
  → GCS gs://inq-warehouse-data-catalog-<vendor>/...  (hive-partitioned; optional -archive bucket)
  → BigQuery external table in data_catalog_<vendor>   (create_table task)
  → dbt source (loader: Vestapol) → staging → marts in `analytics`
```

**2. Native Google exports.**
- GA4 export into `ga360-173318` → log sink → Pub/Sub `ga4-*-table-loaded` → sensor DAG → dbt Cloud job 669274.
- Firebase Crashlytics and Messaging export into `com-philly-phillydotcom`.
- The GCP billing export goes to `ga360-173318.billing`.

**3. BigQuery Data Transfer Service**, configured in Terraform:
- Salesforce CRM → `salesforce_crm` (23 objects)
- Braze Currents → GCS → external tables → hourly scheduled MERGE (`braze.tf`)

**4. Loaders outside every repo.** Nothing in code documents these.
**Still live (Dec 2026):** Fivetran and windsor.ai. **No longer live:** Stitch and Informatica. Their dbt sources are frozen history.
- **Fivetran:** Braze, YouTube, Google Play, Apple App Store, Facebook, LinkedIn, Twitter. The Facebook token is refreshed every 58 days by the `facebook_refresh_token` DAG.
- **Stitch:** Eventbrite, SFMC `marketingcloud`, and historical firebase_topics and auth0.
- **Informatica:** `dsi_*` and `salesforce_subscription_data` in `inq-circulation`.
- **windsor.ai:** TikTok.
- **Unknown:** `sfmc_batch`, `viafoura_users`, `phone_numbers`, `hermes_typesetting`, `arc_content_feed`, `editorial_analytics`, `search_console`.

## Transformation and scheduling
- **dbt Cloud** runs it: account 38962, project 222243. Jobs are defined in `inq-warehouse-terraform/dbt_cloud.tf`.
- **Most jobs have no dbt Cloud trigger.** Airflow starts them (`transform.dbt_job_id` in a DAG config). Examples:
  - `production_models_dag`: job 225359 at 11:00 UTC
  - the GA4 sensors: job 669274
  - Apple News: job 825370
  - the freshness checks
- **A few jobs schedule themselves:** Braze models (`20 * * * *`) and Generate Artifacts (on merge).
- **Every Airflow-triggered transform** is followed by `elementary_report`, `elementary_monitor` (Slack) and `steep_trigger`.

The Production Run is timed at 11:00 UTC to follow the morning extracts (the last are Informer at 08:25 and Apple News at 10:30). If a vendor load lands late, its data reaches the marts in the next day's run. If that's urgent, re-run the Production Run job (225359) by hand in dbt Cloud after the load finishes.

## Data out: consumers
All of these were active as of December 2026.

| Consumer | What it reads |
|---|---|
| **Hex** | The main analysis tool. It reads all endorsed models in the `analytics` dataset and the dbt semantic layer (`hex_semantic_layer/`, plus the `hex_guides/` agent guidance in inquirer-dbt). |
| **Looker Studio** (Data Studio) | The dashboard tool. It reads mainly from the semantic-layer export models (the `exp_*` saved-query tables in `analytics`). |
| **GrowthBook** | Experiment metrics, defined as saved queries in `models/marts/core/growthbook_metrics/`. |
| **Steep** | Synced after each Airflow-triggered dbt run (the `steep_trigger` task). |
| **Subsets** | Only the authorized views in its own dataset (`analytics_subsets`, built from `models/subsets_external/`). These include PII. |
| **BlueConic** | A service account reads the `models/blueconic/` outputs. |
| **Permutive** | A weekly GCS export of `rpt_permutive_*` (the `Permutive_export` DAG). |

**Possibly retired:** Lightdash, Cube, Looker Modeler, DataHub. See "Likely-unused services" in the inq-warehouse-terraform README.

Recording these consumers as dbt exposures (only `article_performance` has one today) is a goal for later, not done yet.

## Observability
All alerts end up in Slack **#data-engineering-alerts**. The team watches it together; there's no paging rotation.
- **Opsgenie:** Airflow failure callbacks, responders "Data Engineering". The Composer health alert also goes to Opsgenie.
- **Elementary:** the dbt package lives in inquirer-dbt. `edr` runs from the worker image, sends Slack alerts and uploads its report to `gs://inq-warehouse-elementary`.
- **Daily BigQuery quota test:** `tests/bigquery_daily_quota_usage_alert.sql`.
- **GitHub Actions failures:** reported in Slack via `SLACK_WEBHOOK_URL_GH_ACTION_MONITOR`.

## GCP projects
| Project | Role |
|---|---|
| `inq-warehouse` | Main warehouse, Composer, buckets, secrets |
| `ga360-173318` | GA4, UA and Firebase exports, billing export, consumer_data, editorial_analytics |
| `inq-circulation` | Circulation / Informatica (Subscription_Data) |
| `com-philly-phillydotcom` | Mobile app (FCM, Crashlytics) |
| `935538357678` (project number) | Holds the `facebook-ads_*` secrets that `facebook_refresh_token` refreshes every 58 days for the external Facebook loader (Fivetran or similar). |

## Where to look when…
- **A vendor table is stale:** check the DAG in Composer, then the pod log, then the vendor credential in Secret Manager.
- **A mart is wrong or stale:** check the dbt Cloud job run, then whether the Airflow DAG that triggers it ran (see the inq-warehouse-dags README job map).
- **A permission is needed:** add it in inq-warehouse-terraform via PR. Merging applies it.
- **A secret needs rotating:** add a new secret version to `airflow-variables-<name>`. No deploy is needed.
