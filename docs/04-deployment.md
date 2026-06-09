# 04 — Deployment

> **What this file is for.** How code reaches each environment. CI/CD pipeline shape, env sharding rules, rollback playbook. The reader should be able to answer "what gets deployed when I push to `main`?" and "how do I roll back?"

## Environments

<!-- TODO: list every env and what it's for. Be explicit about which is the
     production load-bearing one(s). -->

| Env | Purpose | AWS account / region |
|-----|---------|----------------------|
| `dev` | TODO | TODO |
| `stage` | TODO | TODO |
| `prod` | TODO | TODO |

## Branch / tag → env mapping

<!-- TODO: the convention. Common pattern:
       develop → dev (auto)
       main → stage (auto)
       semver tag → prod (manual gate) -->

| Trigger | Deploys to | Auto / manual |
|---------|------------|---------------|
| TODO | TODO | TODO |

## CI/CD platform

<!-- TODO: which CI? GitLab CI, GitHub Actions, CodePipeline?
     Where is the pipeline definition? -->

- **Platform**: TODO
- **Pipeline file**: TODO

## Production deploy strategy

<!-- TODO: blue/green via CodeDeploy? Rolling? Canary?
     What's the in-flight check that prevents two deploys at once? -->

- **Strategy**: TODO
- **Health check**: TODO
- **Rollback**: TODO — *be specific. "Click the button" is not enough.*

## Database migrations

<!-- TODO: who runs them? When? Before or after the service deploy?
     Lock or non-locking convention? -->

TODO

## Secrets and config

<!-- TODO: where secrets live (Parameter Store, Secrets Manager, env-specific
     vault). Don't list the secrets — list the *location* and *rotation cadence*. -->

TODO

## Where to go next

- `06-failure-points.md` — deploy-related fragile spots
- `07-runbook.md` — bad-deploy response runbook
