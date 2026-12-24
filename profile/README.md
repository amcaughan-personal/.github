# amcaughan-personal

Aaron McAughan's projects: infrastructure, data pipelines and analytics on AWS, built and run the way a small platform team would run them.

## At a glance

| Project | Status | What it is |
|---|---|---|
| [eks-platform](https://github.com/amcaughan-personal/eks-platform) | **On demand**: brought up when approved, taken down nightly | A shared Kubernetes (EKS) cluster that teams onboard onto |
| [demo-eks-data-pipelines](https://github.com/amcaughan-personal/demo-eks-data-pipelines) | **Active**, runs on the cluster | Airflow and dbt pipelines for a grocery chain's sales, freezer sensors and stock |
| [data-simulator-api](https://github.com/amcaughan-personal/data-simulator-api) | **Live** | The public synthetic-data API every pipeline here pulls from |
| [self-hosted-ai](https://github.com/amcaughan-personal/self-hosted-ai) | **Working**: used from a laptop | Any AI agent on any model, switched with one flag: Bedrock, a laptop, or open models on a GPU rented for the session; running on the cluster is planned |
| [demo-elt-analytics](https://github.com/amcaughan-personal/demo-elt-analytics) | **Paused**: AWS resources torn down | A serverless pipeline end to end: hourly ELT into S3, dbt models on Athena, and a [dashboard](https://amcaughan-personal.github.io/demo-elt-analytics/) |
| [personal-infra](https://github.com/amcaughan-personal/personal-infra), [shared-workflows](https://github.com/amcaughan-personal/shared-workflows), [dev-environment](https://github.com/amcaughan-personal/dev-environment), [repo-template](https://github.com/amcaughan-personal/repo-template) | **Active** | The foundations every project stands on: AWS account, CI, dev container |

## The data platform on Kubernetes

```
data-simulator-api ──► demo-eks-data-pipelines (Airflow, ingest, dbt) ──► S3 + Athena
                       └─ runs as a tenant on eks-platform (EKS, Karpenter, Argo CD)
```

| Repository | What it is | Read more |
|---|---|---|
| [eks-platform](https://github.com/amcaughan-personal/eks-platform) | Terraform creates EKS, Karpenter and Argo CD; Argo CD installs everything else from git. Karpenter adds spot nodes (Graviton or x86) as pods need them and removes them when they empty. A team onboards with one folder: a namespace, a budget, network isolation and AWS roles through Pod Identity. Postgres (CloudNativePG) and monitoring (Prometheus, Grafana, Alertmanager) are shared, and each team brings its own metrics, alerts and dashboards. The cluster comes up from a GitHub workflow you approve; a teardown checks nothing is left behind | [Design decisions](https://github.com/amcaughan-personal/eks-platform/blob/main/docs/design-decisions.md) |
| [demo-eks-data-pipelines](https://github.com/amcaughan-personal/demo-eks-data-pipelines) | The platform's first tenant, with its own Airflow. Three pipelines for one grocery chain, joined up by store: sales (hourly), freezer and chiller sensors (every 5 minutes) and stock (daily). Each pipeline is one YAML file. Ingest lands raw data in S3, and dbt models it on Athena (bronze, silver, gold) whenever new data lands. A store overview reads all three pipelines. Alerts fire when a feed falls behind | [Design decisions](https://github.com/amcaughan-personal/demo-eks-data-pipelines/blob/main/docs/design-decisions.md) |

## The synthetic data API

[data-simulator-api](https://github.com/amcaughan-personal/data-simulator-api) generates realistic synthetic data from a spec: you describe the columns and distributions, and get tables or an endless stream fetched window by window, with labelled anomalies. FastAPI on Lambda behind CloudFront and WAF, deployed to staging, then by canary to production. [API reference](https://amcaughan-personal.github.io/data-simulator-api/).

## The serverless pipeline

[demo-elt-analytics](https://github.com/amcaughan-personal/demo-elt-analytics) takes the API's payments feed all the way to a [dashboard](https://amcaughan-personal.github.io/demo-elt-analytics/), with no servers and for under $1 a month. It has two halves, each with its own code, tests and docs:

- **[Data engineering](https://github.com/amcaughan-personal/demo-elt-analytics/tree/main/elt)**: hourly, incremental ingest into S3 with Lambda. It catches up by itself after an outage and checks every response against a contract.
- **[Analytics](https://github.com/amcaughan-personal/demo-elt-analytics/tree/main/analytics)**: tested dbt models on Athena (bronze, silver, gold), rebuilt daily.

Its AWS resources are torn down to save cost, so the dashboard shows its last data; the README says how to bring it back. demo-eks-data-pipelines does the same job on Kubernetes.

## The foundations

| Repository | What it is |
|---|---|
| [personal-infra](https://github.com/amcaughan-personal/personal-infra) | The AWS account baseline (CloudTrail alarms, GuardDuty, budgets and cost anomaly alerts), the IAM roles CI uses, and this organization's own settings, all as Terraform |
| [shared-workflows](https://github.com/amcaughan-personal/shared-workflows) | Reusable GitHub Actions workflows every repository calls: Terragrunt plan and apply, Python checks, security scans, Kubernetes manifest validation |
| [dev-environment](https://github.com/amcaughan-personal/dev-environment) | The dev container base image and dotfiles |
| [repo-template](https://github.com/amcaughan-personal/repo-template) | What every new repository starts from |

## How it's run

- **Everything as code.** AWS infrastructure and GitHub settings (repositories, branch rules, required checks, deployment environments) are Terraform, managed with Terragrunt. The cluster's contents are git, applied by Argo CD.
- **Pull requests only.** The main branch is protected in every repository, and changes merge when their checks pass. Pull requests that touch infrastructure get the Terraform plan posted as a comment.
- **Infrastructure applied from CI.** Merging to main applies each project's infrastructure, with production waiting for an approval. eks-platform differs: a workflow brings the cluster up once approved, and the few resources kept between clusters are applied by hand. A daily drift check fails if AWS no longer matches main. The account baseline is also applied by hand, so CI can never change its own permissions.
- **Least-privilege CI.** GitHub Actions signs in to AWS with short-lived OIDC credentials (no stored keys), as a separate role for each job: read-only for plans, create-and-change but never delete for applies, and every role a project creates carries a permissions boundary.
- **Deploys through CI.** Application code ships from main: the API through staging, then a canary to production; pipeline images are built for every commit, and the DAGs run the images of the commit they came from.
- **Shared, pinned CI.** Common workflows live in one repository and are released as version tags. Projects pin them by commit, and Dependabot proposes updates.
- **Security checks on every pull request:** Checkov, Trivy, Gitleaks and actionlint.
