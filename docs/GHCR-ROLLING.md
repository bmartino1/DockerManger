# GHCR automated staging builds

Docker Hub remains independent. GitHub-hosted runners publish using the temporary GITHUB_TOKEN only. No personal tokens, Docker Hub credentials or homelab access are required.

## Tags and triggers
- Push to main or dev, scheduled build, or manual build: publish `latest` and `dev` as aliases of the same validated multi-architecture image.
- Pull request: build and validate only; no registry writes.
- Monthly: 28th at 09:17 UTC, main branch. Publish an additional `YYYY.MM` snapshot and a GitHub release containing build evidence.
- Manual: Actions > DockerManger GHCR > Run workflow. Select main to create a monthly snapshot and evidence release immediately; dev publishes staging aliases and a unique timestamped image.
- Each published build has a unique UTC date/time, workflow run ID and attempt tag. No new `rolling` tags are generated.
- Actions artifacts expire after 90 days. On successful scheduled monthly builds, the retention script removes recognized automated package versions and evidence releases older than 365 days. It protects current aliases and all referenced child manifests of retained versions, and conservatively preserves untagged or unknown versions. Source Git tags and manually authored releases remain untouched. Cleanup errors are reported but do not block publication.

The first successful push creates the GHCR package. In GitHub profile Packages > dockermanger > Package settings, change visibility to Public and confirm the repository has Actions access. Public pulls need no login.

```sh
docker pull ghcr.io/bmartino1/dockermanger:latest
docker pull ghcr.io/bmartino1/dockermanger:dev
docker compose -f compose.ghcr.yaml pull
docker compose -f compose.ghcr.yaml up -d
```

To use development or roll back, set DOCKERMANGER_TAG to dev or an existing dated release tag for both Compose commands. Back up persistent data first. Keep the existing compose.yaml for local development.

Both native Linux AMD64 and ARM64 jobs must build and pass basic smoke checks before the multiarch channel is updated. Trivy CVE and SBOM reports are advisory, not release gates; scanner outages do not prevent normal maintenance. Review findings when convenient. Tags latest, dev and YYYY.MM are mutable; use a digest for immutable deployment. A partial push can leave architecture-specific candidates, but neither alias is promoted until both jobs pass.

The scheduled workflow may be disabled after 60 days of repository inactivity; monitor Actions. For urgent security updates, run a manual build on main. Dependabot proposes updates; review major versions and native terminal dependencies before merging. npm 12 rolls within its major; terminal dependencies currently resolve at build time, with existing core-js override preserved.

Native installations remain independent of GHCR. Run `git pull --ff-only` followed by `DOCKERMANGER_RECONFIGURE=0 ./host_installer.sh` as root to refresh the application, named APT packages and npm 12, update eligible terminal dependencies and restart services while preserving data and saved settings. A full host OS upgrade remains administrator-managed.

No automatic production deployment is configured. Dockcheck can detect new images locally.
