# The Inquirer Data Platform

How the data platform's repositories and services fit together. Each repo's README has the details.

## Repositories
| Repo | Contents | Deploys on merge to `main` |
|---|---|---|
| [inq-data-resources](https://github.com/phillymedia/inq-data-resources) | Python extract/load connectors (built on vestapol), k8s entrypoint scripts, Elementary CLI config | Builds and pushes `us-central1-docker.pkg.dev/inq-warehouse/prod-airflow-worker/inq-airflow-images`. Images are untagged, so the next pod run uses the new one. |
| [inq-warehouse-dags](https://github.com/phillymedia/inq-warehouse-dags) | YAML DAG configs that `dags/dag_builder.py` turns into Airflow DAGs | Rsyncs to the Composer bucket. Deleting a config deletes its DAG. |
| [inq-warehouse-terraform](https://github.com/phillymedia/inq-warehouse-terraform) | GCP infrastructure, dbt Cloud jobs, GitHub repo settings | `terraform apply`. PRs get the plan as a comment. |
| [inquirer-dbt](https://github.com/phillymedia/inquirer-dbt) | dbt project: staging, marts, semantic layer, Hex guides | dbt Cloud Production (env 171533) runs `main`. |
| dbt-ga4 | Fork of Velir's GA4 dbt package with dbt Fusion support | inquirer-dbt pins its `support-fusion` branch in `packages.yml`. |

Supporting repos: `phillymedia/vestapol` (connector base library, published to PyPI) and `phillymedia/dbt-cloud-action` (the GitHub Action used by inquirer-dbt CI).

## Ingestion

### Vestapol connectors (most vendor APIs, SFTP and S3 sources)
```
vendor API / SFTP / S3
  → Airflow (Composer "inq-warehouse-airflow-test", production) runs the connector in a pod
  → gs://inq-warehouse-data-catalog-<vendor>/
  → BigQuery external table in data_catalog_<vendor>
  → dbt staging → marts in `analytics`
```

### Google exports
- **GA4:** export to `ga360-173318`. A log sink publishes to Pub/Sub `ga4-*-table-loaded`; a sensor DAG then triggers dbt Cloud job 669274.
- **Firebase:** Crashlytics and Cloud Messaging export to `com-philly-phillydotcom`.
- **GCP billing:** export to `ga360-173318.billing`.

### Managed in Terraform
- **Salesforce CRM:** BigQuery Data Transfer Service writes 23 objects to `salesforce_crm` (`salesforce.tf`).
- **Braze Currents:** GCS export, then external tables, then an hourly scheduled MERGE (`braze.tf`).

### External loaders
| Loader | Sources |
|---|---|
| Fivetran | Braze, YouTube, Google Play, Apple App Store, Facebook, LinkedIn, Twitter. The Facebook token is refreshed every 58 days by the `facebook_refresh_token` DAG. |
| windsor.ai | TikTok |
| Stitch (retired, frozen history) | `sfmc_batch`, Eventbrite, SFMC `marketingcloud`, historical firebase_topics and auth0 |
| Informatica (retired, frozen history) | `dsi_*`, `salesforce_subscription_data` in `inq-circulation` |

Several sources in `ga360-173318` are frozen legacy tables that are no longer loaded: `consumer_data` (arc2hermes, hermes_typesetting), `arc_content_feed` and `editorial_analytics`.

## Transformation and scheduling
dbt runs in dbt Cloud (account 38962, project 222243). The jobs are defined in inq-warehouse-terraform `dbt_cloud.tf`. Most are triggered by Airflow after their source loads, including the daily Production Run at 11:00 UTC; see the [DAG to job table](https://github.com/phillymedia/inq-warehouse-dags#dags-that-trigger-dbt-cloud-jobs). New jobs should be scheduled in dbt Cloud.

## Consumers
| Consumer | Reads |
|---|---|
| Hex | Endorsed models in `analytics`, and the dbt semantic layer (`hex_semantic_layer/`, with `hex_guides/` as agent context) |
| Looker Studio | Mainly the semantic-layer export models (`exp_*` tables in `analytics`) |
| GrowthBook | Experiment metrics (saved queries in `models/marts/core/growthbook_metrics/`) |
| Steep | Synced after each Airflow-triggered dbt job |
| Subsets | Only its own dataset, `analytics_subsets` (authorized views from `models/subsets_external/`, includes PII) |
| BlueConic | `models/blueconic/` outputs, through a service account |
| Permutive | Weekly GCS export of `rpt_permutive_*` (`Permutive_export` DAG) |

dbt exposures exist only for `article_performance`.

## Alerting
All alerts go to Slack **#data-engineering-alerts**: Airflow DAG failures (via Opsgenie), dbt test failures (via Elementary) and GitHub Actions deploy failures. There is no paging rotation.

## GCP projects
| Project | Role |
|---|---|
| `inq-warehouse` | Warehouse (`analytics`, `data_catalog_*`), Composer, buckets, secrets |
| `ga360-173318` | GA4, Universal Analytics and Firebase exports, billing export, legacy datasets |
| `inq-circulation` | Circulation data (`Subscription_Data`) |
| `com-philly-phillydotcom` | Mobile app (FCM, Crashlytics) |

## Troubleshooting
| Symptom | Check |
|---|---|
| A vendor table is stale | The DAG run in Airflow → the pod log in the task log → the vendor credential in Secret Manager (`airflow-variables-<name>`) |
| A mart is stale or wrong | The dbt Cloud job run → the Airflow DAG that triggers it |
| Need a permission | Add the IAM binding in inq-warehouse-terraform; it applies on merge |
