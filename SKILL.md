---
name: docker-prod
description: Author multi-stage, non-root, minimal production Dockerfiles and Docker Compose configurations with healthchecks and resource limits.
---
# Production Docker Skill
1. Use multi-stage builds (`builder` -> `runtime`) to keep final images minimal.
2. Always create and switch to a non-root `USER` before `CMD`/`ENTRYPOINT`.
3. Pin base image digests or minor tags (never `latest` in production).
4. Define `HEALTHCHECK` and `deploy.resources.limits` in Compose.
