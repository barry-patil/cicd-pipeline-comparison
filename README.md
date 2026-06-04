# CI/CD Pipeline Comparison: Jenkins vs GitHub Actions

This came out of a real decision I had to make at NCS. We had a self-hosted Jenkins setup that the team had been maintaining for years — plugins to update, a controller EC2 to patch, pipeline syntax that newer engineers found confusing. The question was whether GitHub Actions was mature enough to replace it or whether we'd be trading one set of problems for another.

Rather than debating it theoretically, I ran both pipelines in parallel against the same AWS infrastructure and compared them on the things that actually matter in production: setup overhead, pipeline maintainability, secret management, build time, and what happens when something breaks.

## Setup

Both pipelines deploy to the same EC2 application server. One deploys a Python Flask app (Jenkins), the other deploys a Node.js Express app (GitHub Actions). Using different stacks avoids any artificial advantage from caching.

```
AWS EC2 (Terraform-provisioned)
├── Jenkins controller         — self-hosted, manages its own agents
├── Application server         — target for both pipelines
│   ├── /opt/apps/python-app   ← Jenkins deploys here
│   └── /opt/apps/nodejs-app   ← GitHub Actions deploys here
└── SonarQube                  — both pipelines report here for quality gate
```

## Honest comparison

**Jenkins wins on:**
- Complex branching logic (Groovy is more expressive than YAML for conditional flows)
- Self-hosted agents give you full control over build environment and resources
- Better plugin ecosystem for niche integrations (legacy tools, SAP, etc.)
- Audit log and build history are on infrastructure you own

**GitHub Actions wins on:**
- Zero infrastructure to maintain — no Jenkins controller, no plugin updates
- Faster onboarding — developers already understand it from open source work
- Secrets management via GitHub is simpler than Jenkins credential stores
- YAML pipelines live in the repo alongside the code, not in a separate Jenkins config
- Native integration with GitHub PRs (status checks, required checks)

**My conclusion:** For greenfield projects or teams already on GitHub, Actions is the right default. For orgs with large existing Jenkins investments, heavy plugin dependencies, or strict on-premise requirements, Jenkins is still worth keeping.

The pipelines here both use SonarQube for quality gates, which was important for the comparison — I wanted the same quality bar in both and to see how each tool handles the integration.

## Running the comparison yourself

```bash
# Provision the infrastructure
cd terraform
terraform init && terraform apply

# Jenkins setup
# 1. Access Jenkins at http://<ec2-jenkins-ip>:8080
# 2. Install plugins: Pipeline, SonarQube Scanner, Slack Notification
# 3. Create pipeline job pointing to jenkins/pipelines/Jenkinsfile

# GitHub Actions
# 1. Add secrets: APP_SERVER_SSH_KEY, APP_SERVER_HOST, SONAR_TOKEN, SONAR_HOST_URL, SLACK_WEBHOOK_URL
# 2. Push to main branch — pipeline triggers automatically

# Both pipelines will deploy to the same EC2 application server
```

## Build time comparison (my results)

| Stage | Jenkins | GitHub Actions |
|-------|---------|---------------|
| Checkout + setup | ~45s | ~20s |
| Install deps + test | ~90s | ~60s (cached) |
| SonarQube scan | ~60s | ~60s |
| Deploy | ~30s | ~25s |
| **Total** | **~4 min** | **~2.5 min** |

GitHub Actions is faster mainly because of dependency caching (`actions/cache`) and faster agent startup. Jenkins agents took longer to spin up from the controller.

---

## Architecture

The full architecture diagram is in [architecture.drawio](./architecture.drawio). Open it at [app.diagrams.net](https://app.diagrams.net) — File → Open from Device → select the file.
