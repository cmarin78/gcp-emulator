<p align="center">
  <img src="docs/gcp-emulator-hero.png" alt="GCP Emulator — Portable Local Google Cloud Platform Emulator in Go" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/language-Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/persistence-BoltDB_(Single_File)-10b981?style=flat-square" alt="BoltDB">
  <img src="https://img.shields.io/badge/clients-gcloud_%C2%B7_Terraform_%C2%B7_SDKs-4285F4?style=flat-square" alt="gcloud and Terraform">
  <img src="https://img.shields.io/badge/external_deps-0_(No_Docker)-16a34a?style=flat-square" alt="Zero external deps">
</p>

A local Google Cloud Platform emulator written in Go. It exposes REST APIs
compatible with `storage.googleapis.com`, `compute.googleapis.com`, and
`iam.googleapis.com`, persists everything in a single embedded file
(BoltDB), and ships with a lightweight web console (a thin clone of the
Google Cloud Console) for inspecting resources.

Goal: a portable binary (no Docker, no Postgres, nothing external
required) that runs the same way on Windows, Linux, or macOS, against
which you can point the real `gcloud` CLI and the official Google SDKs by
overriding their API endpoints to `localhost`.

---

## ✨ Key Features

<table>
<tr>
<td width="33%" valign="top">

**Single-Binary Portability**
Written in Go with embedded **BoltDB** persistence — zero Docker, zero Postgres, identical across Linux, macOS, and Windows.

</td>
<td width="33%" valign="top">

**Real `gcloud` &amp; Terraform**
Point `gcloud` CLI, Terraform `google` provider, and official GCP SDKs directly at `localhost` endpoint overrides.

</td>
<td width="33%" valign="top">

**10+ Core GCP Services**
IAM, GCS (+ notifications), Compute Engine, Pub/Sub, Secret Manager, Artifact Registry, Cloud Run, Functions, SQL, Firestore, BigQuery SQL, KMS.

</td>
</tr>
</table>

---

## Quick Usage &amp; Terminal Preview

<table>
<tr>
<td width="50%" valign="top">

```bash
# Start local GCP emulator
go run ./cmd/gcp-emulator --port 8080

# Point real gcloud CLI to localhost
export CLOUDSDK_API_ENDPOINT_OVERRIDES_STORAGE=\
  "http://127.0.0.1:8080/storage/v1/"
export CLOUDSDK_API_ENDPOINT_OVERRIDES_COMPUTE=\
  "http://127.0.0.1:8080/compute/v1/"

gcloud storage ls
```

</td>
<td width="50%" valign="middle" align="center">
  <img src="docs/terminal-preview.svg" alt="GCP Emulator Terminal Preview" width="100%">
</td>
</tr>
</table>

---

## ⚙️ Architecture Flow

```mermaid
flowchart LR
    A["gcloud CLI / Terraform /<br/>Google SDKs"] --> B["Go REST Router<br/>(IAM · GCS · Compute · BQ)"]
    B --> C["In-Process Handlers<br/>&amp; BigQuery SQL Engine"]
    C --> D["Embedded BoltDB<br/>(Single-File State) + Web UI"]
```

## Current status

Implemented (functional subset, not exhaustive):

- **IAM**: create/list/get/delete service accounts, get/set project-level
  IAM policy, list of basic predefined roles, custom roles (create/get/
  list/patch/delete with soft-delete + `:undelete`), service account keys
  (create/list/get/delete, with `privateKeyData` returned only on create),
  and resource-level IAM bindings for service accounts
  (`:getIamPolicy`/`:setIamPolicy`).
- **Cloud Storage (GCS)**: create/list/get/delete buckets; upload
  (`uploadType=media`), list, download (`alt=media`), and delete objects;
  bucket-level IAM bindings (`GET`/`PUT /b/{bucket}/iam`); object compose and
  metadata patch; **Notification Configurations (`notificationConfigs`)** for
  reactive event dispatch to Pub/Sub topics and Eventarc CloudEvents on object
  upload (`OBJECT_FINALIZE`) and deletion (`OBJECT_DELETE`).
- **Compute Engine**:
  - Instances: create/list/get/delete, start/stop, with real
    `disks[]` and `networkInterfaces[]` (boot disks are created
    automatically from `initializeParams`, network/subnetwork references
    are normalized, and fake internal/external IPs are assigned).
  - Networking: `compute.networks` (VPC, global), `compute.subnetworks`
    (regional), `compute.firewalls` (global).
  - `compute.disks` (zonal), `compute.images` (static read-only catalog:
    debian-12, debian-11, ubuntu-2204-lts, cos-stable).
  - Static zones/machine types, singular `zones/{zone}` and
    `regions/{region}` lookups, and the `Operation` resource (synchronous)
    for compatibility with the real `gcloud`/Terraform flow.
- **Pub/Sub**: topics and subscriptions (CRUD), `topics.publish`,
  `subscriptions.pull`, `subscriptions.acknowledge`. Message delivery is
  in-memory (not persisted), enough for typical create/publish/consume
  flows.
- **Secret Manager**: secrets (CRUD), `secrets.addVersion`,
  `versions.access` (including the `latest` alias), `versions.destroy`.
  Payloads are stored base64-encoded, same as the real API.
- **Artifact Registry**: repositories (CRUD) under
  `projects/{p}/locations/{l}/repositories`, with create/delete returning
  a `google.longrunning.Operation`-shaped response (always resolved,
  `done: true`).
- **Cloud Run**: v2 services (`/v2/projects/{p}/locations/{l}/services`,
  create/get/list/update/delete) with synthesized `uri`, fake revision
  names, and `terminalCondition` always healthy; mutations return a
  `google.longrunning.Operation`.
- **Cloud Functions**: Gen2 functions (`/v2/projects/{p}/locations/{l}/functions`,
  create/get/list/update/delete), modeled as backed by a synthesized Cloud
  Run service (`serviceConfig.service`/`.uri`), matching how Gen2 actually
  works on real GCP; mutations also return an `Operation`.
- **Cloud SQL**: instances, databases, and users
  (`/sql/v1beta4/projects/{p}/instances[/...]`), with mutations returning a
  `sqladmin#operation` resource (status always `DONE`) and a matching
  `operations.get` endpoint for clients that poll.
- **Firestore**: databases (admin API,
  `/v1/projects/{p}/databases[/{database}]`) and simple document CRUD
  (`/v1/projects/{p}/databases/{database}/documents/{collection}[/{docId}]`).
  Document `fields` are stored and returned as opaque passthrough JSON
  rather than the full typed Firestore Value wire format — enough for
  create/get/update/delete/list, not for structured queries.
- **BigQuery**: datasets and tables
  (`/bigquery/v2/projects/{p}/datasets[/{dataset}[/tables[/{table}]]]`),
  streaming ingestion (`tabledata.insertAll`), and synchronous query execution
  (`jobs.query`). Includes an in-memory SQL execution engine (Phase 25)
  supporting column projection, `WHERE` condition evaluation, `ORDER BY`,
  pagination (`LIMIT`/`OFFSET`), and aggregations (`COUNT`, `SUM`, `AVG`,
  `MIN`, `MAX`, `GROUP BY`).
  Unlike the other v2-era services, BigQuery's real API is synchronous, so
  mutations return the resource directly (no `Operation`).
- **Cloud KMS**: keyrings and cryptokeys
  (`/v1/projects/{p}/locations/{l}/keyRings[/{keyRing}/cryptoKeys[/{cryptoKey}]]`),
  faithfully without a delete endpoint for either (the real API has none);
  cryptoKeyVersions support `:destroy` (state → `DESTROY_SCHEDULED`), which
  is what Terraform actually calls to "destroy" a crypto key.
- **Cloud Logging**: project-level sinks
  (`/v2/projects/{p}/sinks[/{sink}]`, CRUD). Stub only — no real log
  pipeline (no log entries written/queried).
- **Cloud Monitoring**: alert policies
  (`/v3/projects/{p}/alertPolicies[/{policy}]`, CRUD) and a `timeSeries`
  endpoint that always returns an empty list.
- **Resource Manager**: projects (`/v3/projects[/{project}]`, create/get/
  list/delete) returning a `google.longrunning.Operation`, matching
  `cloudresourcemanager.googleapis.com/v3`.
- **Cloud Scheduler**: jobs
  (`/v1/projects/{p}/locations/{l}/jobs[/{job}]`, CRUD) plus manual
  `:run`/`:pause`/`:resume` actions. No real cron firing — `:run` simulates
  execution by updating `lastAttemptTime`/`scheduleTime`.
- **Cloud Tasks**: queues and tasks
  (`/v2/projects/{p}/locations/{l}/queues[/{queue}[/tasks[/{task}]]]`),
  with `:pause`/`:resume` on queues. `createTask` enqueues the task but
  there's no real dispatcher delivering it anywhere.
- **Cloud DNS**: managed zones and resource record sets
  (`/dns/v1/projects/{p}/managedZones[/{zone}[/rrsets]]`). Rrsets are
  mutated atomically via the `changes` resource
  (additions/deletions), same as the real API and as Terraform's
  `google_dns_record_set` provider expects; resolved synchronously
  (`status: done`). No real DNS resolution.
- **Load Balancing**: global HTTP(S) load balancing resources
  (`/compute/v1/projects/{p}/global/{healthChecks,backendServices,urlMaps,
  targetHttpProxies,targetHttpsProxies,forwardingRules}`, CRUD), returning
  Compute's own `Operation` shape (not the simpler longrunning one) so
  gcloud's polling/selfLink resolution works the same way it does for
  networks/instances. No real traffic proxying — shape and resource graph
  only.
- **Cloud Build**: builds
  (`/v1/projects/{p}/locations/{l}/builds[/{build}]`, create/get/list),
  status always `SUCCESS` — no real build execution. Mutations return a
  `google.longrunning.Operation`.
- **Compute networking extensions**: `compute.routers` and
  `compute.routes` (global/regional), including Cloud NAT config nested on
  routers (`nats[]`), rounding out the networking family already in place
  (networks/subnetworks/firewalls).
- **Cloud Armor**: `securityPolicies`
  (`/compute/v1/projects/{p}/global/securityPolicies[/{policy}]`, CRUD),
  referenced from `backendServices`, shape-only (no real traffic filtering).
- **Memorystore (Redis)**: instances
  (`/v1/projects/{p}/locations/{l}/instances[/{instance}]`, CRUD), always
  `state: READY` with a synthesized host/port; mutations return a
  `google.longrunning.Operation`.
- **Cloud Spanner**: instances and databases
  (`/v1/projects/{p}/instances[/{instance}[/databases[/{database}]]]`,
  CRUD), database names parsed from the real `CREATE DATABASE <name>` DDL
  statement (same syntax gcloud/Terraform send); always `state: READY`;
  mutations return a `google.longrunning.Operation`. Includes a full
  **Data Plane (Phase 25)** supporting sessions (`/sessions`), transactions
  (`:beginTransaction`, `:commit`, `:rollback`), and `:executeSql` /
  `:executeBatchDml` with in-memory SQL execution for DDL (`CREATE TABLE`),
  DML (`INSERT`, `UPDATE`, `DELETE`), and queries (`SELECT`).
- **GKE (Kubernetes Engine)**: clusters and nodePools
  (`/v1/projects/{p}/locations/{l}/clusters[/{cluster}[/nodePools[/{nodePool}]]]`,
  CRUD, no `PATCH` on clusters), always `status: RUNNING` with a
  synthesized endpoint; mutations return a `container#operation`.
- **Service Usage**: enabling, disabling, getting, and batch-enabling services
  (`/v1/projects/{p}/services`, `/services:batchEnable`), unblocking
  `google_project_service` and `google_project_services` in Terraform.
- **Compute Metadata Server**: GCE metadata server (`/computeMetadata/v1/*`),
  enforcing `Metadata-Flavor: Google` and serving OAuth2 access tokens,
  service account emails, project ID, zone, and instance metadata.
- **IAM Credentials**: Service account impersonation and token generation
  (`/v1/projects/{p}/serviceAccounts/{sa}:generateAccessToken` and `:signBlob`).
- **AlloyDB for PostgreSQL**: clusters and instances (`/alloydb/v1/...`),
  with cascading instance deletion and VPC network configuration.
- **Private CA (Certificate Authority Service)**: CA pools and certificate
  authorities (`/v1/.../caPools`), activation/deactivation, and cascading deletion.
- **Cloud Deploy**: delivery pipelines and deployment targets (`/v1/.../deliveryPipelines`,
  `/v1/.../targets`) with GKE and Cloud Run support.
- **Dataflow, Dataproc, Vertex AI, Composer, App Engine, Bigtable, Memcache, Eventarc, Workflows, Filestore, VPC Access, Service Networking, Certificate Manager, Billing Budgets, Network Management, and Asset Inventory**.
- **Admin Snapshots & Hot Backups**: `GET /admin/snapshot` (binary BoltDB dump or JSON export)
  and `POST /admin/snapshot` (JSON import) for reproducible CI/CD state and testing.
- **Web console** (`web/console`): categorized dashboard to view and manage Storage,
  Compute, IAM, Service Usage, Pub/Sub, Secret Manager, AlloyDB, Snapshots, and system health.
- **Event-Driven Reactivity (Phase 24)**: GCS bucket notifications (`notificationConfigs`)
  with automatic dispatch to Pub/Sub topics and Eventarc CloudEvents triggers.
- **In-Memory SQL Engine (Phase 25)**: Pure Go AST SQL parser and evaluator for BigQuery
  (`jobs.query`) and Cloud Spanner Data Plane (`executeSql`, sessions, transactions).
- **Chaos Engineering & Resilience Engine (Phase 26)**: `/admin/chaos/rules[/{id}]` and
  `/admin/chaos/stats` for controlled latency, jitter, and stochastic fault injection.
- Verified end-to-end with a real `terraform apply`/`destroy` against
  `google_compute_network` + `google_compute_instance` (boot disk +
  network interface), against `google_cloud_run_v2_service`, against
  `google_bigquery_dataset` + `google_bigquery_table`, and against
  `google_kms_key_ring` + `google_kms_crypto_key` — all apply and destroy
  cleanly, no provider patches needed. Cloud Build, networking extensions,
  Cloud Armor, Memorystore, Cloud Spanner, and GKE were smoke-tested live
  via direct HTTP calls (see `E2E_TEST_REPORT.md`).

Roadmap / what's next: see [ROADMAP.md](ROADMAP.md) for the full phased
plan (all eight planned phases are now complete and verified; future work
would be new, unplanned phases). The architecture
(`internal/services/<service>`) is designed so new services can be added
without touching existing ones.

## Project structure

```
cmd/server/main.go               entry point, wires up the HTTP server
internal/storage/                embedded persistence (BoltDB)
internal/server/                 router, middlewares, JSON/error helpers, Operations
internal/chaos/                  chaos engineering, fault & latency injection (/admin/chaos)
internal/sqlengine/              pure Go in-memory SQL parser and evaluator (AST engine)
internal/realbackend/            governor & real execution backends (Docker, embedded Postgres)
internal/services/iam/           IAM emulation (service accounts, keys, policies)
internal/services/gcs/           Cloud Storage emulation (buckets, objects, notifications, compose)
internal/services/compute/       Compute Engine emulation (VMs, VPCs, subnets, firewalls, disks)
internal/services/pubsub/        Pub/Sub emulation (topics, subscriptions, push delivery, pull/ack)
internal/services/secretmanager/ Secret Manager emulation (secrets, versions, payloads)
internal/services/artifactregistry/ Artifact Registry emulation (repositories)
internal/services/cloudrun/      Cloud Run emulation (v2 services, containers)
internal/services/cloudfunctions/ Cloud Functions emulation (Gen2 functions)
internal/services/cloudsql/      Cloud SQL Admin emulation (instances, databases, users)
internal/services/firestore/     Firestore emulation (databases, simple document CRUD)
internal/services/bigquery/      BigQuery emulation (datasets, tables, streaming, in-memory SQL)
internal/services/spanner/       Cloud Spanner emulation (instances, databases, sessions, SQL)
internal/services/kms/           Cloud KMS emulation (keyrings, cryptokeys, versions)
internal/services/serviceusage/  Service Usage emulation (enable, disable, batchEnable)
internal/services/metadata/      Compute Metadata Server (token generation, instance metadata)
internal/services/alloydb/       AlloyDB for PostgreSQL emulation (clusters, instances)
internal/services/privateca/     Certificate Authority Service (caPools, certificateAuthorities)
internal/services/clouddeploy/   Cloud Deploy emulation (deliveryPipelines, targets)
internal/services/eventarc/      Eventarc emulation (triggers, CloudEvents dispatch)
web/console/                     static frontend (HTML/CSS/JS web dashboard)
scripts/                         scripts to point gcloud at the emulator
data/                            runtime embedded database file (gitignored)
```

## Requirements

- Go 1.22+ (uses `net/http` with method/pattern routing, no frameworks).
- gcloud CLI / Terraform (optional, to exercise real commands against the
  emulator).

> Note: this repo does not bundle the Go toolchain. If you don't have it
> installed, get it from https://go.dev/dl/ (or `winget install GoLang.Go`
> on Windows, `brew install go` on macOS, `apt install golang-go` on
> Linux).

## Running the emulator

```bash
cd gcp-emulator
go mod tidy        # downloads the single external dependency: go.etcd.io/bbolt
go run ./cmd/server
```

By default it listens on `:8443`, persists to `data/emulator.db`, and
serves the web console at `/`. It can be configured with flags or
environment variables:

```bash
go run ./cmd/server -addr :9000 -db data/other.db -web web/console
# or
EMULATOR_ADDR=:9000 EMULATOR_DB=data/other.db go run ./cmd/server
```

To produce a portable binary:

```bash
go build -o bin/gcp-emulator ./cmd/server
./bin/gcp-emulator
```

Open `http://localhost:8443` for the web console.

## Running with Docker (recommended: portable, no Go install needed)

```bash
docker compose up --build -d
# or, without compose:
docker build -t gcp-emulator .
docker run --rm -p 8443:8443 -v emulator-data:/data gcp-emulator
```

The image is multi-stage (built with `golang:1.22-alpine`, runtime on
plain `alpine`, no toolchain in the final image) and runs as a non-root
user. Data persists in the `emulator-data` volume (`/data/emulator.db`
inside the container), so it survives `docker compose down` /
container recreation (but not `docker compose down -v`, which also wipes
the volume).

## Using the gcloud CLI against the emulator

```bash
# Linux/macOS
./scripts/configure-gcloud.sh http://localhost:8443

# Windows (PowerShell)
.\scripts\configure-gcloud.ps1 http://localhost:8443
```

This configures `api_endpoint_overrides` for all 35+ emulated services pointing
at the emulator, and provides instructions for setting `GCE_METADATA_HOST` so
Google Cloud SDKs automatically discover local credentials and project IDs.
because their clients build the path differently: storage and compute
need the `v1/` in the override, iam appends it itself). gcloud also
requires an "active" account; if you already have a logged-in session in
your `default` configuration, it's enough to reuse it (the script does
this automatically) — the emulator doesn't validate the token. Then, for
example:

```bash
gcloud storage buckets create gs://my-bucket --project=demo-project
gcloud storage buckets list
gcloud compute instances create my-vm --zone=us-central1-a --project=demo-project
gcloud compute instances list --zones=us-central1-a --project=demo-project
gcloud iam service-accounts create demo-sa --display-name="Demo SA" --project=demo-project
gcloud iam service-accounts list --project=demo-project
```

Tip: use a separate `gcloud configuration` (`gcloud config configurations
create emulator-test`) so you don't overwrite your real configuration
while testing. To go back to real GCP, create/activate another
configuration:

```bash
gcloud config configurations create real-gcp
gcloud config configurations activate real-gcp
```

## Using Terraform against the emulator

Point the `google` provider's custom endpoints at the emulator and use a
dummy static access token to skip real OAuth:

```hcl
provider "google" {
  project                 = "demo-project"
  region                  = "us-central1"
  zone                    = "us-central1-a"
  access_token            = "dummy-token"
  storage_custom_endpoint = "http://localhost:8443/storage/v1/"
  compute_custom_endpoint = "http://localhost:8443/compute/v1/"
}

resource "google_compute_network" "vpc" {
  name                    = "tf-vpc"
  auto_create_subnetworks = true
}

resource "google_compute_instance" "vm" {
  name         = "tf-vm"
  machine_type = "e2-medium"
  zone         = "us-central1-a"

  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-12"
      size  = 20
    }
  }

  network_interface {
    network = google_compute_network.vpc.name
    access_config {}
  }
}
```

`terraform apply` / `terraform destroy` work against this without any
provider patches.

Cloud Run v2 uses a separate custom-endpoint attribute
(`cloud_run_v2_custom_endpoint`, not `run_custom_endpoint`):

```hcl
provider "google" {
  project                      = "demo-project"
  region                       = "us-central1"
  access_token                 = "dummy-token"
  cloud_run_v2_custom_endpoint = "http://localhost:8443/v2/"
}

resource "google_cloud_run_v2_service" "default" {
  name     = "tf-hello"
  location = "us-central1"

  template {
    containers {
      image = "gcr.io/cloudrun/hello"
      ports {
        container_port = 8080
      }
    }
  }
}
```

BigQuery uses `big_query_custom_endpoint`:

```hcl
provider "google" {
  project                   = "demo-project"
  region                    = "us-central1"
  access_token              = "dummy-token"
  big_query_custom_endpoint = "http://localhost:8443/bigquery/v2/"
}

resource "google_bigquery_dataset" "default" {
  dataset_id = "tf_dataset"
  location   = "US"
}

resource "google_bigquery_table" "default" {
  dataset_id          = google_bigquery_dataset.default.dataset_id
  table_id            = "tf_table"
  deletion_protection = false

  schema = jsonencode([
    { name = "id", type = "STRING" },
  ])
}
```

(`deletion_protection = false` is required by the provider itself to allow
`terraform destroy` on a table — it's a client-side guard, not something
the emulator enforces.)

Cloud KMS uses `kms_custom_endpoint`:

```hcl
provider "google" {
  project             = "demo-project"
  region              = "us-central1"
  access_token        = "dummy-token"
  kms_custom_endpoint = "http://localhost:8443/v1/"
}

resource "google_kms_key_ring" "default" {
  name     = "tf-keyring"
  location = "us-central1"
}

resource "google_kms_crypto_key" "default" {
  name     = "tf-key"
  key_ring = google_kms_key_ring.default.id
  purpose  = "ENCRYPT_DECRYPT"
}
```

`terraform destroy` on the crypto key calls `cryptoKeyVersions:destroy`
under the hood (the key ring/crypto key resources themselves are never
deleted, matching real GCP behavior).

The examples above only exercise the emulator's shape-only mode. For a
worked example that opts into the real-execution backends (Phases 12-15 —
a real embedded Postgres engine for Cloud SQL, a real Docker container for
Cloud Run) through plain, unpatched Terraform HCL, see
[`examples/terraform-real-poc/`](examples/terraform-real-poc/main.tf) and
the actual `init`/`plan`/`apply`/`destroy` run results in
[`TERRAFORM_REAL_POC.md`](TERRAFORM_REAL_POC.md).

## Trying it without gcloud (curl)

```bash
curl -X POST localhost:8443/storage/v1/b -d '{"name":"my-bucket"}'
curl localhost:8443/storage/v1/b

curl -X POST "localhost:8443/upload/storage/v1/b/my-bucket/o?name=hello.txt" \
  -H "Content-Type: text/plain" --data-binary "hello world"
curl "localhost:8443/storage/v1/b/my-bucket/o/hello.txt?alt=media"
```

## Event-Driven Architecture (GCS -> Pub/Sub & Eventarc)

The emulator features reactive inter-service eventing (Phase 24). Uploading or deleting objects in Cloud Storage automatically triggers real HTTP deliveries through Pub/Sub push subscriptions and Eventarc triggers.

### 1. GCS to Pub/Sub Push Webhook

1. **Create topic and push subscription pointing to your local webhook or mock service:**
   ```bash
   # Create topic
   curl -X PUT localhost:8443/v1/projects/my-project/topics/storage-events

   # Create push subscription with pushEndpoint
   curl -X PUT localhost:8443/v1/projects/my-project/subscriptions/storage-sub \
     -H "Content-Type: application/json" \
     -d '{
       "topic": "projects/my-project/topics/storage-events",
       "pushConfig": {
         "pushEndpoint": "http://localhost:9999/webhook"
       }
     }'
   ```

2. **Configure GCS bucket notification configuration:**
   ```bash
   curl -X POST localhost:8443/storage/v1/b/my-bucket/notificationConfigs \
     -H "Content-Type: application/json" \
     -d '{
       "topic": "//pubsub.googleapis.com/projects/my-project/topics/storage-events",
       "event_types": ["OBJECT_FINALIZE", "OBJECT_DELETE"],
       "payload_format": "JSON_API_V1",
       "object_name_prefix": "uploads/"
     }'
   ```

3. **Upload an object:**
   ```bash
   curl -X POST "localhost:8443/upload/storage/v1/b/my-bucket/o?name=uploads/doc.pdf" \
     -H "Content-Type: application/pdf" \
     --data-binary "dummy pdf content"
   ```
   The emulator dispatches an HTTP POST to `http://localhost:9999/webhook` containing the base64-encoded object metadata and attributes (`eventType=OBJECT_FINALIZE`, `bucketId=my-bucket`, `objectId=uploads/doc.pdf`).

### 2. GCS to Eventarc CloudEvents

Create an Eventarc trigger that filters on Cloud Storage events and delivers CloudEvents (v1.0 binary mode with `ce-type`, `ce-id`, and `ce-source` headers) to an HTTP endpoint or Cloud Run service:

```bash
curl -X POST "localhost:8443/v1/projects/my-project/locations/us-central1/triggers?triggerId=storage-trigger" \
  -H "Content-Type: application/json" \
  -d '{
    "eventFilters": [
      {"attribute": "type", "value": "google.cloud.storage.object.v1.finalized"},
      {"attribute": "bucket", "value": "my-bucket"}
    ],
    "destination": {
      "httpEndpoint": {
        "uri": "http://localhost:8080/events"
      }
    }
  }'
```

When any file is uploaded to `my-bucket`, `http://localhost:8080/events` immediately receives an HTTP POST with:
- Header `ce-type: google.cloud.storage.object.v1.finalized`
- Header `ce-source: //storage.googleapis.com/projects/_/buckets/my-bucket`
- Header `ce-bucket: my-bucket`
- Header `ce-object: uploads/doc.pdf`
- JSON body with the object details.

### 3. Terraform HCL Example

```hcl
resource "google_storage_bucket" "bucket" {
  name     = "my-event-bucket"
  location = "US"
}

resource "google_pubsub_topic" "topic" {
  name = "bucket-notifications"
}

resource "google_storage_notification" "notification" {
  bucket         = google_storage_bucket.bucket.name
  payload_format = "JSON_API_V1"
  topic          = google_pubsub_topic.topic.id
  event_types    = ["OBJECT_FINALIZE", "OBJECT_DELETE"]

  depends_on = [google_pubsub_topic.topic]
}
```

## In-Memory SQL Execution (BigQuery & Cloud Spanner)

The emulator features a lightweight, zero-CGO in-memory SQL execution engine (Phase 25) that evaluates real SQL queries across BigQuery and Cloud Spanner.

### 1. BigQuery Analytical Queries

Ingest structured data via streaming ingestion and run queries with filtering, sorting, and aggregations:

```bash
# Ingest sample metrics
curl -X POST localhost:8443/bigquery/v2/projects/my-project/datasets/my_ds/tables/metrics/insertAll \
  -H "Content-Type: application/json" \
  -d '{
    "rows": [
      {"json": {"sensor": "temp-1", "val": 22.5, "zone": "A"}},
      {"json": {"sensor": "temp-2", "val": 35.0, "zone": "B"}},
      {"json": {"sensor": "temp-3", "val": 18.2, "zone": "A"}}
    ]
  }'

# Run analytical query with WHERE, GROUP BY, and aggregations
curl -X POST localhost:8443/bigquery/v2/projects/my-project/queries \
  -H "Content-Type: application/json" \
  -d '{
    "query": "SELECT zone, COUNT(*) as cnt, AVG(val) as avg_temp FROM my_ds.metrics WHERE val > 20 GROUP BY zone ORDER BY avg_temp DESC",
    "useLegacySql": false
  }'
```

### 2. Cloud Spanner Sessions & `executeSql`

Create sessions, execute DDL/DML, and run transactions:

```bash
# 1. Create a session on a database
SESSION_NAME=$(curl -s -X POST localhost:8443/v1/projects/my-proj/instances/my-inst/databases/my-db/sessions | jq -r .name)

# 2. Insert rows using DML
curl -X POST "localhost:8443/v1/${SESSION_NAME}:executeSql" \
  -H "Content-Type: application/json" \
  -d '{
    "sql": "INSERT INTO Users (id, name, active) VALUES (\"u1\", \"Alice\", true), (\"u2\", \"Bob\", false)"
  }'

# 3. Query rows using SELECT
curl -X POST "localhost:8443/v1/${SESSION_NAME}:executeSql" \
  -H "Content-Type: application/json" \
  -d '{
    "sql": "SELECT id, name FROM Users WHERE active = true"
  }'

# 4. Commit transaction
curl -X POST "localhost:8443/v1/${SESSION_NAME}:commit"
```

## Chaos Engineering & Resilience Testing (`/admin/chaos`)

The emulator includes an integrated chaos engineering engine (Phase 26) to test client retry policies, timeouts, exponential backoff, and circuit breakers by injecting controlled latency and faults dynamically without restarting the server.

### 1. Inject Artificial Latency and Jitter

Add 150ms base latency with up to 50ms random jitter to all Pub/Sub publish operations:

```bash
curl -X POST localhost:8443/admin/chaos/rules \
  -H "Content-Type: application/json" \
  -d '{
    "service": "pubsub",
    "method": "POST",
    "delayMs": 150,
    "jitterMs": 50
  }'
```

### 2. Inject Stochastic HTTP Errors (Flaky Service)

Fail 25% of requests to a specific bucket with `503 Service Unavailable`:

```bash
curl -X POST localhost:8443/admin/chaos/rules \
  -H "Content-Type: application/json" \
  -d '{
    "pathPrefix": "/storage/v1/b/my-flaky-bucket",
    "probability": 0.25,
    "httpStatus": 503,
    "errorCode": "UNAVAILABLE",
    "errorMessage": "Transient upstream storage error"
  }'
```

### 3. Rate Limiting Simulation (`429 Too Many Requests`)

Simulate quota or rate-limit exhaustion for Cloud Spanner operations:

```bash
curl -X POST localhost:8443/admin/chaos/rules \
  -H "Content-Type: application/json" \
  -d '{
    "service": "spanner",
    "httpStatus": 429,
    "errorCode": "RESOURCE_EXHAUSTED",
    "errorMessage": "Quota exceeded for quota metric 'spanner.googleapis.com/reads'"
  }'
```

### 4. Inspect Stats and Clear Rules

```bash
# View active rules
curl localhost:8443/admin/chaos/rules

# View injection statistics (evaluated requests, injected delays, injected errors)
curl localhost:8443/admin/chaos/stats

# Delete a specific rule
curl -X DELETE localhost:8443/admin/chaos/rules/chaos-rule-1

# Clear all rules (restore normal operation)
curl -X DELETE localhost:8443/admin/chaos/rules
```

*(Note: `/admin/*`, `/healthz`, and web console endpoints are permanently exempt from chaos rules to prevent denial-of-service on management planes.)*

## Testing

Each service package under `internal/services/` has its own `*_test.go`
smoke-test file (lifecycle CRUD + key validation/error paths), built on a
shared harness in `internal/testutil` (in-memory BoltDB + an `httptest`
server per test). `cmd/server` also has a test that registers every
service on one mux and asserts there are no route collisions at startup.

```bash
go build ./...
go vet ./...
go test ./... -v
```

CI (`.github/workflows/ci.yml`) runs the same three commands on every
push/PR.

## Design

- **Portability**: a single Go binary plus a single BoltDB file. No
  Docker, no external database, no required environment variables.
- **API compatibility**: HTTP routes replicate the real Google API paths
  (`/storage/v1/b/...`, `/compute/v1/projects/.../zones/...`) so that
  `api_endpoint_overrides` in gcloud, the official SDKs, and Terraform's
  `google` provider can point straight at the emulator without patches.
  This includes faithfully reproducing subtle response-shape details the
  real clients rely on — e.g. numeric `id` fields serialized as strings,
  and objects like `metadata`/`tags`/`scheduling` on instances always
  being present and non-null, since some clients dereference them
  without a nil check.
- **Extensible**: each service lives in `internal/services/<name>` with
  its own `Register(mux)`; adding a new service doesn't touch existing
  ones.

## Roadmap

See [ROADMAP.md](ROADMAP.md) for the full list of planned services and
resources, grouped into phases by dependency and value.
