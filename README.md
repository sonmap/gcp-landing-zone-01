# GCP Landing Zone 01

`gcp-landing-zone-01` is a customized Google Cloud Landing Zone repository based on the SONMAP on GCP onboarding pattern and Terraform Example Foundation concepts.

This repository is used to build and operate the LAND-A Google Cloud foundation with Terraform. It contains bootstrap, organization, environment, network, project, policy, and workload onboarding layers.

## Purpose

This repository helps manage a repeatable GCP foundation.

- Create bootstrap resources for Terraform state and automation.
- Configure organization-level logging, IAM, policies, and monitoring.
- Build environment folders and baseline projects.
- Configure Shared VPC and network foundation.
- Onboard application projects and development workloads.
- Keep infrastructure definitions version-controlled.

## Repository Layout

```text
.
├── 0-bootstrap/                 # Bootstrap, state, CI/CD foundation
├── 1-org/                       # Organization-level IAM, logging, policies
├── 2-environments/              # Environment baseline: dev, nonprod, prod, etc.
├── 3-networks-dual-svpc/        # Dual Shared VPC network pattern
├── 3-networks-hub-and-spoke/    # Hub-and-spoke network pattern
├── 4-projects/                  # Application/project onboarding
│   └── land-a-dev-host01/       # LAND-A development host project stack
├── 5-app-infra/                 # Application infrastructure layer
├── 6-org-policies/              # Organization policy management
├── 7-fortigate/                 # Fortigate related configuration
├── 7-ngfw/                      # Network firewall related configuration
├── automation-scripts/          # Helper automation scripts
├── build/                       # CI/CD build definitions
├── docs/                        # Architecture and operation documents
└── README.md
```

## Main Custom Stack

The main custom workload stack is:

```text
4-projects/land-a-dev-host01/
```

It contains a LAND-A development foundation and optional test workloads.

```text
4-projects/land-a-dev-host01/
├── main.tf
├── variables.tf
├── outputs.tf
├── provider.tf
├── remote.tf
├── versions.tf
├── envs/
│   ├── test.tfvars
│   └── test-with-workloads.tfvars
├── inventory/
│   └── enterprise/
├── modules/
│   ├── dev_foundation/
│   ├── private_gke/
│   └── private_vm/
└── README.md
```

## LAND-A Inventory

The inventory master is stored under:

```text
4-projects/land-a-dev-host01/inventory/enterprise/
```

Important inventory files include:

| File | Purpose |
|---|---|
| `00_projects.csv` | Project inventory |
| `01_apis.csv` | Enabled APIs |
| `02_networks.csv` | VPC networks |
| `03_subnets.csv` | Subnets |
| `04_secondary_ranges.csv` | Secondary IP ranges |
| `05_firewall_rules.csv` | Firewall rules |
| `06_private_service_access.csv` | Private Service Access |
| `07_iam_bindings.csv` | IAM bindings |
| `10_vm_instances.csv` | Private VM inventory |
| `11_gke_clusters.csv` | GKE cluster inventory |
| `12_cloud_sql.csv` | Cloud SQL inventory |
| `13_cloud_run.csv` | Cloud Run inventory |
| `14_artifact_registry.csv` | Artifact Registry inventory |
| `15_bigquery_ai.csv` | BigQuery AI / Vertex AI inventory |
| `16_load_balancers.csv` | Load balancer inventory |
| `20_dns_records.csv` | DNS records |
| `30_monitoring_alerts.csv` | Monitoring alerts |
| `31_budgets.csv` | Budget configuration |
| `40_compliance_controls.csv` | Compliance controls |

Do not store passwords, API keys, tokens, private keys, or database credentials in CSV files. Use Secret Manager for sensitive values.

## Basic Workflow

Run each Terraform layer separately and in order.

```text
0-bootstrap
1-org
2-environments
3-networks
4-projects
5-app-infra
6-org-policies
```

For the custom LAND-A development stack:

```bash
cd 4-projects/land-a-dev-host01
terraform init -reconfigure
terraform fmt -recursive
terraform validate
terraform plan -var-file=envs/test.tfvars -out=tfplan
```

To apply:

```bash
terraform apply tfplan
```

To test optional VM/GKE workloads:

```bash
terraform plan -var-file=envs/test-with-workloads.tfvars -out=tfplan
terraform apply tfplan
```

## GitHub Repository

Target repository:

```text
https://github.com/sonmap/gcp-landing-zone-01.git
```

Recommended first push:

```bash
git remote set-url origin https://github.com/sonmap/gcp-landing-zone-01.git
git add README.md
git commit -m "Update landing zone README"
git push -u origin main
```

## Notes

- This repository is customized for the LAND-A GCP foundation.
- Keep Terraform state files, plans, credentials, and local cache files out of Git.
- Review all modified Terraform files before pushing.
- Run `terraform fmt -recursive` and `terraform validate` in the target layer before applying.

## Upstream Reference

This repository was originally based on Google Cloud PBMM onboarding and Terraform foundation patterns. Keep upstream documentation under `docs/` for architecture and operational reference.
