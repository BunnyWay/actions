---
"deploy-site": minor
---

Run `@bunny.net/cli` 0.24 by default, and add `keep_deployments` to keep only the newest deployment records in an environment. Every deploy is a production deployment, which GitHub never marks inactive, so the history grew with each run.
