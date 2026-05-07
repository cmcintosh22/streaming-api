# streaming-api

> Core video delivery service for the Netflix streaming platform. Responsible for adaptive bitrate switching, playback session management, and CDN routing.
>
> ## Overview
>
> The `streaming-api` service is the backbone of Netflix's video playback infrastructure. It handles real-time stream negotiation, quality adaptation, and session state across all devices and regions.
>
> **Team:** Platform Engineering
> **On-Call:** platform-eng-team@netflix.com
> **Runbook:** https://runbooks.netflix.com/streaming-api
> **SLA:** 99.99% uptime | < 200ms p99 latency
>
> ## Architecture
>
> ```
> Client Device
>      │
>      ▼
> CDN Edge Layer
>      │
>      ▼
> streaming-api  ◄──► session-store (Redis)
>      │
>      ├──► bitrate-optimizer
>      ├──► cdn-router
>      └──► playback-events-kafka
> ```
>
> ## Endpoints
>
> | Method | Path | Description |
> |--------|------|-------------|
> | POST | `/v2/stream/start` | Initiate a new playback session |
> | GET | `/v2/stream/{sessionId}/manifest` | Fetch adaptive bitrate manifest |
> | PATCH | `/v2/stream/{sessionId}/quality` | Update stream quality in-flight |
> | DELETE | `/v2/stream/{sessionId}` | Terminate playback session |
>
> ## Configuration
>
> | Variable | Default | Description |
> |----------|---------|-------------|
> | `MAX_BITRATE_KBPS` | `16000` | Maximum stream bitrate |
> | `SESSION_TTL_SECONDS` | `3600` | Playback session timeout |
> | `CDN_FAILOVER_ENABLED` | `true` | Enable automatic CDN failover |
> | `REDIS_URL` | - | Session store connection string |
>
> ## Deployment
>
> ```bash
> # Build and deploy to production
> make build
> make deploy ENV=prod REGION=us-east-1
>
> # Rollback last deployment
> make rollback ENV=prod
> ```
>
> Deployments are triggered automatically via GitHub Actions on merge to `main`. Blue/green deployment with automatic rollback on health check failure.
>
> ## Runbook
>
> See the full runbook at https://runbooks.netflix.com/streaming-api for:
> - Incident response procedures
> - - Scaling playbooks
>   - - CDN failover steps
>     - - On-call escalation paths
>      
>       - ## SLOs
>      
>       - | Metric | Target | Current |
>       - |--------|--------|---------|
>       - | Availability | 99.99% | 99.997% |
> | p50 latency | < 50ms | 42ms |
> | p99 latency | < 200ms | 187ms |
> | Error rate | < 0.01% | 0.008% |
>
> ## Contributing
>
> See [CONTRIBUTING.md](./CONTRIBUTING.md) for development setup, coding standards, and the PR process.
>
> All PRs require:
> - Unit test coverage > 80%
> - - Load test sign-off for throughput changes
>   - - On-call team review for infrastructure changes
