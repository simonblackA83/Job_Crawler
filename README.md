# Job Crawler

The application currently contains crawler and entry-point placeholders. The Docker image can be built and smoke-tested, but it does not perform a crawl until the crawler and main-process milestones are implemented.

## Local development with Docker Compose

Build and run the one-shot crawler container:

```powershell
docker compose build
docker compose run --rm crawler
```

Compose mounts the source YAML files read-only and binds `dev_output/` to `/app/dev_output` for temporary local output. No credentials are required by the current placeholder app.

## Kubernetes-aware architecture

This milestone does not add Kubernetes deployment resources. The Docker image is designed to remain suitable for the existing Kubernetes cluster:

- The crawler is a finite process that starts, performs work, and exits; it does not require a continuously running service.
- The image runs as a non-root user and does not rely on writable image-layer storage.
- Per-source configuration and credentials should be supplied at runtime, not baked into the image. Keep credentials out of source control.
- Send operational logs to stdout/stderr. Production output is intended for SharePoint per milestone 2.1; `dev_output/` is only for local development.

Cluster-specific workload resources and configuration belong to a later deployment task.
