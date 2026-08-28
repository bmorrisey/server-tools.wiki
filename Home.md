# server-tools wiki

Operations toolkit for a single-box Docker VPS: health checks, alerts,
encrypted backups, safe deploys with automatic rollback, housekeeping,
application metrics, and an admin dashboard.

The repository documentation is the reference; this wiki is for worked
examples that are too specific to live in the repo, which is generic by
design.

## Pages

- [Deploying a delta-v app with server-tools](Deploying-a-delta-v-app-with-server-tools) -
  running an application built from the Δv Engineering dev container
  boilerplate on a VPS, end to end: production images, compose file, CI,
  server-tools config, and the deploy.

## Repository documentation

- [README](https://github.com/bmorrisey/server-tools/blob/main/README.md)
- [DEPLOY.md](https://github.com/bmorrisey/server-tools/blob/main/docs/DEPLOY.md) - step-by-step VPS deployment
- [CONFIG.md](https://github.com/bmorrisey/server-tools/blob/main/docs/CONFIG.md) - every config field
- [RUNBOOK.md](https://github.com/bmorrisey/server-tools/blob/main/docs/RUNBOOK.md) - restores, drills, incidents
- [METRICS.md](https://github.com/bmorrisey/server-tools/blob/main/docs/METRICS.md) - application metrics contract
- [DASHBOARDS.md](https://github.com/bmorrisey/server-tools/blob/main/docs/DASHBOARDS.md) - external dashboards and data connectors
- [SECURITY.md](https://github.com/bmorrisey/server-tools/blob/main/docs/SECURITY.md) - auth model and secret handling
