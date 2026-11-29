# Event-driven ML pipeline on Azure (telecom churn)

ECE Paris capstone 2026-2027, Distributed Systems and AI. Team: Nutesh Kumar, Veera Venkata Satyanarayana CHANAMOLU, Parjanya Sandilya Balivada. Azure for Students subscription, single region `koreacentral`.

## Architecture

```mermaid
flowchart LR
  U[Upload JSON] --> B[(Blob input/)]
  B -->|BlobCreated, filtered| EG[Event Grid]
  EG --> D[dispatcher Function]
  D -->|invalid| R[(Blob rejected/)]
  D -->|valid| Q[[Queue inference-requests]]
  Q --> W[worker Function]
  Q -.->|5 failures| P[[inference-requests-poison]]
  W -->|HTTPS /predict| A[ML API, Container Apps, 0 to 2 replicas]
  W --> O[(Blob output/)]
  W --> C[(Cosmos DB Free Tier)]
  C --> H[recent Function] --> S[Dashboard, Blob static site]
```

Cross-cutting: Application Insights (OpenTelemetry), GitHub Actions with OIDC, managed identities, budget and alerts. Resource inventory: `docs/resource-inventory.md`.

## Region choice

The subscription policy allows only `indiasouthcentral`, `uaenorth`, `eastasia`, `indonesiacentral` and `koreacentral`. `indiasouthcentral` has no Flex Consumption plan, which left four candidates. Cosmos DB, the service most often refused for capacity, was created first in `koreacentral` and succeeded, so that region was kept for everything. Latency from Europe is higher but irrelevant for this batch workload.

## Dataset and model

- Dataset: Telco Customer Churn (IBM sample data) via Kaggle, `blastchar/telco-customer-churn`, 7,043 rows, about 1 MB. Licence: Data files © Original Authors, as listed on the Kaggle page (IBM sample data, uploaded by BlastChar). Not redistributed in this repository; download it from Kaggle. The CSV is not tracked in this repository: download it to `data/telco_churn.csv`.
- Task: binary classification (churn). scikit-learn pipeline (imputer, scaler, one-hot encoding, logistic regression), version 1.0.0, seed 42, stratified 80/20 split.

| Model | AUC | F1 | Precision | Recall |
|---|---|---|---|---|
| Baseline (always the majority class) | 0.5000 | 0.0000 | 0.0000 | 0.0000 |
| Logistic regression 1.0.0 | 0.8419 | 0.6040 | 0.6572 | 0.5588 |

Median single-row inference 17.6 ms on CPU, artifact 8 KB. Reproduce: `pip install -r model/requirements.txt && python model/train.py`.

## API

FastAPI (Python 3.12) with `/health`, `/version`, `/predict`, `/metrics`, 5 pytest tests. Multi-stage image on `python:3.12-slim`, non-root user, HEALTHCHECK, **497,032,692 bytes** (`docs/image-size.txt`). Container Apps: 0.25 vCPU, 0.5 GiB, min 0, max 2 replicas, liveness and readiness probes on `/health`, configuration through environment variables.

```bash
curl -X POST https://api-nutesh.wittysky-4d391c8a.koreacentral.azurecontainerapps.io/predict \
  -H "Content-Type: application/json" -d @customer.json
# {"churn":true,"probability":0.6128,"model_version":"1.0.0","duration_ms":64.8}
```

![Scale to zero](docs/screenshots/api-scale-zero.png)
![Scale up on request](docs/screenshots/api-scale-up.jpg)

## Event-driven pipeline

- Event Grid subscription `blob-to-dispatcher`: `BlobCreated`, prefix `/blobServices/default/containers/input/`.
- `dispatcher` checks extension, size (max 20,000 bytes) and schema. Valid files become a queue message, invalid ones are copied to `rejected/` with the reason.
- `worker` is idempotent: the id is a hash of the blob name and ETag, and the Cosmos DB write is an upsert. It reuses one HTTP client with a 60 s timeout, writes `output/` and Cosmos DB, and retries up to `maxDequeueCount: 5` before the message moves to `inference-requests-poison`.
- Storage and Cosmos DB use the Function App's managed identity. The storage connection string was removed from the app settings.

Example event (simplified):

```json
{"subject":"/blobServices/default/containers/input/blobs/valid-01.json","eventType":"Microsoft.Storage.BlobCreated","data":{"eTag":"0x8DE...","contentLength":432}}
```

Example queue message (from the poison queue):

```json
{"blobName": "poison-01.json", "etag": "0x8DF4C697F20A85B", "size": 433, "timestamp": "2026-11-27T09:33:33.516583+00:00"}
```

Failure scenario: a file with `"tenure": -5` passes the dispatcher's schema check, the API answers 422, the worker fails five times, and the message lands in the poison queue.

## Dashboard

Static page in the `$web` container, https://stnuteshpipe.z12.web.core.windows.net/. It reads `/api/recent` (CORS restricted to that origin) every 30 s.

![Dashboard](docs/screenshots/dashboard.png)

## Observability

OpenTelemetry through `azure-monitor-opentelemetry`. Custom metrics: `inference_count`, `model_latency_ms`, `inference_errors`. The Log Analytics workspace has a 0.2 GB/day cap. Alert `alert-pipeline-errors` (more than 3 exceptions in 15 minutes, email through an action group) was fired deliberately with poison files.

![Alert fired](docs/screenshots/alert-fired.png)
![Alert email](docs/screenshots/alert-email.png)

KQL queries are in `docs/kql.md`.

![Inferences per hour](docs/screenshots/kql-1.png)
![Five slowest files](docs/screenshots/kql-2.png)
![Result codes](docs/screenshots/kql-3.png)

## CI/CD and security

`ci.yml` runs ruff and pytest, then builds and pushes the image to GHCR (tags: API version and commit SHA). `deploy.yml` runs after CI succeeds on `main`, uses the `production` environment with a required reviewer, logs in to Azure with OIDC through a user-assigned managed identity (Contributor on the resource group only), updates the Container App, then deploys the Functions code. GitHub secrets are limited to `AZURE_CLIENT_ID`, `AZURE_TENANT_ID` and `AZURE_SUBSCRIPTION_ID`. The Function App identity's role assignments were made once by the subscription owner.

![Deployment approval](docs/screenshots/deploy-approval.png)
![Deployment success](docs/screenshots/deploy-success.png)
![Live version](docs/screenshots/version-1.1.0.png)

## Costs

Budget of $25 with alerts at 20, 50 and 80%. Details: `docs/cost-report.md`.

![Budget](docs/screenshots/budget.jpg)

## Deployment steps

1. Run `infra/setup.sh` step by step (providers, resource group, Cosmos DB, monitoring, storage, Container Apps, Function App, roles, OIDC identity, alert).
2. Create the `production` environment with a required reviewer, and the three secrets.
3. Push to `main`, wait for CI, approve the deployment.
4. Create the Event Grid subscription once the dispatcher is deployed.

## Azure for Students restrictions encountered

| Restriction or obstacle | What happened | Solution applied |
|---|---|---|
| Imposed regions (5 allowed) | Policy allows only indiasouthcentral, uaenorth, eastasia, indonesiacentral, koreacentral | Intersected with the Flex Consumption list (indiasouthcentral drops out), created Cosmos DB first as the capacity test: koreacentral accepted it and became the single project region |
| Network timeout on provider registration | az provider register: connection to management.azure.com timed out | Re-checked state with az provider list, re-registered; all providers Registered |
| Auto-created resource groups | DefaultResourceGroup-EA and NetworkWatcherRG (eastasia) appear in az group list | Both pre-date the project (created Nov 7 and Nov 18) and hold nothing from this pipeline; reported at clean-up instead of deleting groups other courses may use |
| Static Web Apps often outside allowed regions | Not hit: avoided by design | Dashboard hosted as a Blob static website ($web); /api/recent CORS restricted to that origin |
| MSYS2 shell paths invisible to the Azure CLI (Windows) | az: /tmp/probes.yaml does not exist | Wrote the YAML to a git-ignored project folder (.local/), deleted right after use so the connection string is never committed |
| Azurite 3.37 rejects the newest storage API version | HttpResponseError: API version 2026-10-06 is not supported by Azurite | Local testing only: started Azurite with --skipApiVersionCheck; Azure itself is unaffected |
| GitHub OIDC subject includes numeric owner and repo IDs | AADSTS700213: no matching federated identity record for the presented subject | Read the exact subject from the failed login log and added a second federated credential with that subject on the same identity (Contributor on the resource group only) |
| Pushes rejected after files were added in the GitHub web interface | non-fast-forward: the remote contains work that you do not have locally | git pull --rebase before pushing; later changes made locally only |
