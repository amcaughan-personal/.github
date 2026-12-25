# Aaron McAughan

I build cloud platforms, data pipelines and the APIs around them, mostly on AWS with Python, Terraform and Kubernetes. The projects here connect: a synthetic-data API feeds the pipelines, the Airflow ones run on a Kubernetes platform I built, and it all ships through shared CI.

These are my own projects, not a company's, but I build them to the standard I'd want at one. They come in two kinds:

- **Demos** are realistic systems built end to end to show how I work: the Kubernetes platform, the data pipelines and the API. The businesses and their data are made up; the infrastructure, tests and deploys are real. Some are paused between uses to save cost.
- **Personal** projects are what I use myself: my AWS and GitHub setup, AI tools, shared CI and development environment.

**See it for yourself:** [try the live API](https://dugofbkmzxbl.cloudfront.net/docs) · [open the dashboard](https://amcaughan-personal.github.io/demo-elt-analytics/) · [read why the platform is built this way](https://github.com/amcaughan-personal/eks-platform/blob/main/docs/design-decisions.md)

## Highlights

- **A Kubernetes platform that rebuilds itself from git.** One approved workflow brings up EKS, Karpenter, Argo CD, Postgres and monitoring in about 15 minutes. A nightly teardown then checks AWS for anything left behind. A new team onboards with one small pull request. → [eks-platform](https://github.com/amcaughan-personal/eks-platform)
- **A public API that's safe to leave running.** Releases go to staging, then to 10% of production traffic, and roll back on their own if errors rise. Rate limits and a circuit breaker cap what heavy traffic can cost. → [data-simulator-api](https://github.com/amcaughan-personal/data-simulator-api/blob/main/docs/engineering.md)
- **One command for any AI model, anywhere.** Point a coding agent at Bedrock, another company's API, a laptop or a rented GPU by changing one flag. It also makes pictures, speech, music and video. Rented machines have no open ports and delete themselves when idle or at a deadline. → [self-hosted-ai](https://github.com/amcaughan-personal/self-hosted-ai/blob/main/docs/how-it-works.md)
- **CI that can't give itself more access.** There are no stored AWS keys. Each job gets its own narrow, short-lived role, defined in a repository that CI can't apply. → [personal-infra](https://github.com/amcaughan-personal/personal-infra#readme)
- **A complete data pipeline for about $0.45 a month.** Hourly ingest, tested dbt models and a dashboard, with no servers. It catches up by itself after an outage. → [demo-elt-analytics](https://github.com/amcaughan-personal/demo-elt-analytics)

[![Payments dashboard: 152,402 transactions, $9.5M approved value, a 3.9% decline rate, and daily transactions by merchant category](https://raw.githubusercontent.com/amcaughan-personal/.github/main/profile/dashboard.png)](https://amcaughan-personal.github.io/demo-elt-analytics/)

*The dashboard at the end of demo-elt-analytics. The payments data is synthetic, from the API above.*

## Projects by area

### Data engineering and analytics

`Python` `SQL` `Airflow` `dbt` `Athena` `Iceberg` `S3` `Glue`

| Project | Kind | What it does | Status |
|---|---|---|---|
| [demo-eks-data-pipelines](https://github.com/amcaughan-personal/demo-eks-data-pipelines) | Demo | Sales, freezer sensors and stock for a 20-store grocery chain, joined to answer questions like how much stock was at risk when a freezer failed. Each pipeline is one YAML file, and models rebuild when new data lands | Paused to save cost |
| [demo-elt-analytics](https://github.com/amcaughan-personal/demo-elt-analytics) | Demo | Card payments from an external API to a dashboard, including a fraud rule scored against labelled data | Paused; [dashboard](https://amcaughan-personal.github.io/demo-elt-analytics/) still up |

### Cloud platform and infrastructure

`AWS` `Kubernetes (EKS)` `Terraform` `Terragrunt` `Argo CD` `Karpenter` `Prometheus` `Grafana`

| Project | Kind | What it does | Status |
|---|---|---|---|
| [eks-platform](https://github.com/amcaughan-personal/eks-platform) | Demo | A shared cluster where each team gets its own namespace, budget, network isolation and AWS roles, on spot nodes that appear only when needed | On demand |
| [personal-infra](https://github.com/amcaughan-personal/personal-infra) | Personal | The AWS accounts underneath: security alerts, cost guardrails, CI roles, and this GitHub organization's own settings | In use |

### Backend and APIs

`Python` `FastAPI` `Lambda` `CloudFront` `WAF`

| Project | Kind | What it does | Status |
|---|---|---|---|
| [data-simulator-api](https://github.com/amcaughan-personal/data-simulator-api) | Demo | Describe your columns and how they're distributed, and get realistic rows or an endless stream, with labelled anomalies. The same request and seed always return the same data | [Live](https://dugofbkmzxbl.cloudfront.net/docs) |

### AI tooling

`Python` `Bedrock` `vLLM` `Ollama` `GPUs on EC2`

| Project | Kind | What it does | Status |
|---|---|---|---|
| [self-hosted-ai](https://github.com/amcaughan-personal/self-hosted-ai) | Personal | Run any AI agent on any model by changing one flag: Bedrock, another company's API, a laptop, or an open model on a rented GPU that deletes itself when idle | In use |

### CI/CD and developer experience

`GitHub Actions` `OIDC` `Docker` `Checkov` `Trivy` `Gitleaks`

| Project | Kind | What it does | Status |
|---|---|---|---|
| [shared-workflows](https://github.com/amcaughan-personal/shared-workflows) | Personal | Reusable CI for every repository: Terraform plans and applies, tests, security scans, Kubernetes checks | In use |
| [dev-environment](https://github.com/amcaughan-personal/dev-environment) | Personal | The dev container every project starts from, my dotfiles, and guides for coding agents | In use |
| [repo-template](https://github.com/amcaughan-personal/repo-template) | Personal | The starting point for new repositories | In use |

## How I work

- **Everything is code.** AWS, the cluster's contents and GitHub's own settings are all in git, and scheduled checks catch AWS drifting from it.
- **Nothing goes straight to main.** Changes go through pull requests that must pass their checks, and infrastructure changes show their plan before they merge.
- **Risky steps wait for a person.** Production infrastructure needs an approval, and CI's apply roles can't delete anything.
- **Decisions are written down.** The main projects explain what was chosen, why, and what it gives up: [platform](https://github.com/amcaughan-personal/eks-platform/blob/main/docs/design-decisions.md), [API](https://github.com/amcaughan-personal/data-simulator-api/blob/main/docs/design-decisions.md), [pipelines](https://github.com/amcaughan-personal/demo-eks-data-pipelines/blob/main/docs/design-decisions.md).
