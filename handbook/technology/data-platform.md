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
  → Airflow on Composer "inq-warehouse-airflow-test" (the production environment)
      KubernetesPodOperator, namespace k8s-composer, image inq-airflow-images
      secrets: Secret Manager "airflow-variables-<name>" → Airflow Variable → pod env var
  → gs://inq-warehouse-data-catalog-<vendor>/  (hive-partitioned by requested_at)
  → BigQuery external table in data_catalog_<vendor>
  → dbt source (loader: Vestapol) → staging → marts in `analytics`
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
- dbt Cloud account 38962, project 222243. Jobs are defined in `inq-warehouse-terraform/dbt_cloud.tf`; some are configured only in the dbt Cloud UI.
- Most jobs are triggered by Airflow (`transform.dbt_job_id` in a DAG config):

  | Job | Airflow trigger |
  |---|---|
  | Production Run (225359) | `production_models_dag`, 11:00 UTC, after the morning extracts |
  | GA4 models (669274) | GA4 sensor DAGs |
  | Apple News (825370) | Apple News DAG |
  | Freshness checks | Freshness DAGs |
- Braze models (`20 * * * *`) and Generate Artifacts (on merge) run on dbt Cloud triggers.
- Schedule new jobs in dbt Cloud, not as Airflow `transform:` steps.
- Every Airflow-triggered dbt job is followed by `elementary_report`, `elementary_monitor` and `steep_trigger`.
- **Late vendor loads:** the data appears in the next day's Production Run. If it's needed sooner, re-run job 225359 in dbt Cloud after the load finishes.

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

## Alerting and observability
All alerts go to Slack **#data-engineering-alerts**. There is no paging rotation.
- **Airflow:** DAG failure callbacks create Opsgenie alerts, which forward to Slack. The Composer health alert also goes through Opsgenie.
- **Elementary:** the dbt package is in inquirer-dbt. `edr` runs from the worker image after each Airflow-triggered dbt job, posts to Slack and uploads its report to `gs://inq-warehouse-elementary`.
- **BigQuery usage:** the inquirer-dbt test `tests/bigquery_daily_quota_usage_alert.sql` warns at 90% of the 34 TiB/day limit.
- **GitHub Actions:** deploy failures post to Slack via `SLACK_WEBHOOK_URL_GH_ACTION_MONITOR`.

## GCP projects
| Project | Role |
|---|---|
| `inq-warehouse` | Warehouse (`analytics`, `data_catalog_*`), Composer, buckets, secrets |
| `ga360-173318` | GA4, Universal Analytics and Firebase exports, billing export, legacy datasets |
| `inq-circulation` | Circulation data (`Subscription_Data`) |
| `com-philly-phillydotcom` | Mobile app (FCM, Crashlytics) |
| `935538357678` (project number) | `facebook-ads_*` secrets used by the Facebook loader |

## Troubleshooting
| Symptom | Check |
|---|---|
| A vendor table is stale | The DAG run in Airflow → the pod log in the task log → the vendor credential in Secret Manager (`airflow-variables-<name>`) |
| A mart is stale or wrong | The dbt Cloud job run → the Airflow DAG that triggers it (job map in the inq-warehouse-dags README) |
| Need a permission | Add the IAM binding in inq-warehouse-terraform; it applies on merge |
| Rotate a vendor secret | Add a new version: `gcloud secrets versions add airflow-variables-<name> --data-file=-`. The next task run uses it. |
