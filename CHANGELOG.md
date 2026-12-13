# Changelog
All notable changes to this project will be documented in this file.

## [Unreleased]
### Added
- Added Tdarr library and linked-flow discovery so routing rules select stable server IDs while displaying server-provided names and deriving input folders automatically.
- Added Settings controls for bypassing dashboard Basic authentication only for explicitly trusted network CIDRs received through operator-trusted proxy headers.
- Added dashboard-wide HTTP Basic authentication with failed-login throttling and same-origin checks for state-changing proxy requests.

### Changed
- Disabled routine Dependabot version update PRs for Python, npm, GitHub Actions, and Docker. Dependabot security updates retain their separate limit.
- Patched dashboard and lint dependencies, including Next.js image optimization and cache handling. Restricted repeated extglobs in the development-only matcher pending an upstream security release.
- Moved route tags and Tdarr destinations entirely into Settings, removing guessed `.env` tag/flow fallbacks and making an empty route list safely copy nothing.
- Organized Tdarr input files as configurable `Sonarr` or `Radarr` source folders, followed by the route flow folder and original library-relative path.
- Changed dashboard version reporting to use immutable source-branch metadata, normalize `dev/vX.Y.Z` labels to `vX.Y.Z`, and ignore runtime environment overrides.
- Modernized Python type annotations, imports, and formatting to satisfy the current Ruff ruleset across application and test code.
- Upgraded Next.js and its ESLint configuration to 16.2.12, React and React DOM to 19.2.8, and refreshed compatible frontend type and transitive dependencies.
- Upgraded the container and CI toolchain to Node.js 24, migrated frontend linting to ESLint 10 with direct plugins, and expanded CI auditing to include development dependencies.
- Updated Dependabot grouping and Docker coverage to match the current repository layout and supported lint toolchain.
- Bound the dashboard to localhost by default, with an explicit `WEB_BIND_ADDRESS` setting for intentional LAN exposure.
- Made the authenticated Routing Settings form the sole place to configure the Tdarr destination, removing the duplicate `TDARR_ALLOWED_HOSTS` environment requirement while retaining strict URL validation.

### Fixed
- Reduced series-selection loading time by avoiding per-episode network-filesystem path resolution and briefly caching unchanged catalogs.
- Replaced overly broad exception handlers with targeted filesystem, network, parsing, and database errors while retaining explicit process-boundary safeguards.
- Bound copy-progress callbacks to the active media item and corrected smaller lint findings in runtime settings, timestamps, API defaults, and tests.
- Moved Sonarr and Radarr API keys from query strings into request headers, disabled credential-forwarding redirects, and sanitized upstream request failures.
- Disabled redirects for Tdarr API requests so configured destinations cannot redirect status checks to another host.

### Security
- Apply Debian package updates when building the runtime image to pick up patched glibc, OpenSSL, and zstd packages.
- Updated the frontend tooling dependencies `cross-spawn` to 7.1.2 and `minimatch` to 11.0.10 to address Dependabot alerts #24–26 and an additional cross-spawn advisory (GHSA-ghv9-86vm-4v8m).
- Removed build-only `pip` from the runtime container so its vulnerable vendored `msgpack` and `setuptools` copies are not shipped in the production image.
- Remediated the production Next.js, PostCSS, and Sharp advisories by pinning fixed releases and verified that the production frontend and Python dependency audits report no known vulnerabilities.
- Removed the vulnerable legacy ESLint dependency path and verified the replacement frontend lockfile reports no known npm vulnerabilities.

## [2.3.7] - 2026-07-07
### Changed
- Updated container version metadata so the dashboard displays the selected image tag and GHCR publish date, with Compose passing `IMAGE_TAG` into the runtime and CI baking image publish metadata into GHCR builds.

## [2.3.6] - 2026-07-02
### Removed
- Removed obsolete split-image Dockerfiles, entrypoints, legacy release notes, and the unused standalone database initialization helper after the combined Docker image migration.

### Fixed
- Corrected the README runtime settings path to point at `/config/runtime_settings.json`.
- Added `.codegraph/` to `.gitignore` so local CodeGraph indexes remain untracked.

## [2.3.5] - 2026-07-02
### Changed
- Updated the container image workflow so merges to `main` publish the multi-arch `latest` GHCR image automatically, while release tags continue publishing versioned and architecture-specific tags.

## [2.3.4] - 2026-07-01
### Added
- Added a LinuxServer-style combined Docker image with s6-overlay supervision for the API and web dashboard, plus worker mode for one-shot sync runs.
- Added GHCR multi-arch image publishing for `linux/amd64` and `linux/arm64`, including versioned manifest tags and architecture-specific tags.

### Changed
- Updated Compose, environment defaults, and README guidance to use the single published image with `/config` as the preferred persistent state mount while keeping `/data` mounted for compatibility.
- Updated container scanning CI to build and scan the combined runtime image.

## [2.3.3] - 2026-07-01
### Changed
- Updated the release branch helper to create only the next development branch and leave version tag creation to publishing the GitHub release draft.
- Added Release Drafter fallback categorization and PR autolabeling so unlabeled merged PRs remain visible in draft release notes.

## [2.3.2] - 2026-07-01
### Changed
- Split Dependency Review into a pull-request-only workflow so push CI runs no longer show skipped dependency-review jobs.
- Reworked README deployment guidance into a clearer implementation checklist covering host mounts, path mappings, dashboard routes, Tdarr watch folders, restore behavior, and current source support.

## [2.3.0] - 2026-06-29
### Changed
- Grouped related Dependabot updates for Python API packages, React peer packages, Next.js tooling, and frontend TypeScript tooling to reduce broken split dependency PRs.
- Configured Dependabot to ignore unsupported major updates for ESLint and the web Node base image until the surrounding toolchain supports them.

## [2.2.4] - 2026-05-23
### Added
- Added an authenticated database removal workflow in Library Metrics with a drill-down processed-record browser for removing selected TV shows, seasons, episodes, movies, or folder groups from the state database.
- Optimized the database removal browser so the initial catalog returns grouped counts only and file records lazy-load as the user drills down.
- Updated copy progress reporting to show the file currently being copied, include a copied count in the dashboard pane, and report copy throughput in MB/s while large files are transferring.

### Changed
- Upgraded Next.js and its ESLint configuration to 16.2.9, and upgraded FastAPI, Starlette, and Pydantic to compatible patched releases.
- Expanded CI to cover development branches, frontend lint/build/audit, Python dependency auditing, Bandit, dependency review, working-tree secret scanning, container scanning, and Dependabot updates.
- Updated CI setup actions to current Node 24-backed majors and allow-listed known dependency-review license metadata gaps while keeping vulnerability checks enforced.
- Changed the CI gitleaks job to scan full git history so historical secret leaks fail future pull requests.
- Migrated FastAPI startup logging from deprecated startup events to a lifespan handler.

### Fixed
- Made the Tdarr API key write-only: routing settings responses now return `configured` instead of the stored credential, and blank updates preserve the existing key.
- Updated the web runtime image to honor `PUID`/`PGID` (default `1000:1000`) like the API/worker image, and wired those values through Compose so bind-mounted logs remain writable by the web process.
- Added routing settings regression tests to ensure API credentials are never returned.
- Kept routing settings API-key preservation tests aligned with the sanitized non-secret fixture value after history cleanup.
- Replaced applicable silent or overly broad exception handlers with targeted exception handling and diagnostic logging.
- Confirmed `.env` remains ignored; credentials exposed in legacy commits still require rotation and a separately authorized coordinated remote history rewrite.
- Changed the web runtime image to Next.js standalone output, removed npm and development dependencies from the final image, upgraded Alpine runtime packages, and replaced a realistic test credential that triggered secret scanning.

### Security
- Remediated the audited Next.js and Starlette CVEs and verified that production npm and Python dependency audits report no known vulnerabilities.
- Added automated working-tree secret scanning and high/critical container vulnerability checks.
- Updated frontend development dependency lockfile entries flagged by the latest npm audit advisories for Babel, brace-expansion, and js-yaml.
- Hardened Dockerfile security posture by running the web runtime as a non-root user and documenting the Python image root-start/gosu-drop exception required for bind-mount ownership repair.

## [2.2.3] - 2026-05-17
### Added
- Started v2.2.3 development changelog tracking.

### Changed
- Moved the active sync progress panel into a full-width dashboard pane between the summary cards and Recent Files.
- Updated Tdarr queue reporting to derive current queued/error counts from `FileJSONDB`; historical job error totals can be enabled from Settings and are hidden by default.

### Fixed
- Added the missing `httpx` dependency required by FastAPI/Starlette `TestClient` so API auth tests collect in CI.

## [2.2.2] - 2026-04-26
### Added
- Added fail-closed API bearer-token authentication for every FastAPI endpoint except `/health`.
- Added a server-side Next.js `/tdarr-api/*` proxy that injects the API bearer token without exposing it to the browser.
- Added API authentication tests covering public health checks, missing tokens, invalid tokens, and valid-token access.
- Added a committed `web/package-lock.json` so web dependency installs are reproducible.

### Changed
- Tightened API CORS defaults so wildcard CORS is disabled by default and localhost is the default allowed browser origin.
- Bound the Docker Compose API port to `127.0.0.1` so direct FastAPI access is local-only by default.
- Updated the dashboard API client to always call the same-origin server-side proxy instead of using browser-visible API origins.
- Migrated the web app to Next.js 16, ESLint 9 flat config, and `npm ci` based Docker installs.
- Updated Python and web dependencies to patched versions and documented the new `API_AUTH_TOKEN`, `API_CORS_ALLOW_ALL`, and `API_CORS_ALLOW_ORIGINS` settings.

### Security
- Remediated known Python dependency vulnerabilities reported for `requests`, `python-dotenv`, and transitive `starlette`.
- Remediated known npm dependency vulnerabilities reported for Next.js, PostCSS, and related lint tooling dependencies.
- Removed browser exposure of backend API credentials by keeping the shared bearer token server-side only.

## [2.2.1] - 2026-04-26
### Added
- Added sync progress snapshots at `SYNC_PROGRESS_FILE` so active runs report phase, current item, counts, percent complete, skipped/failed totals, and best-effort ETA.
- Added Tdarr queue status to `/sync/status`, including reachability, queue/error counts, active workers, current worker file, worker progress, and ETA when available.
- Added dashboard progress and Tdarr queue panels to show what tdarr-sync and Tdarr are currently processing.

## [2.2.0] - 2026-02-13
### Added
- Added UI-managed routing settings (`/settings/routing`) so Tdarr server URL/IP, Tdarr API key, and ordered Sonarr/Radarr tag-to-flow routes are persisted in `/data/runtime_settings.json`.
- Added dashboard Routing Settings editor for managing route order, source, tag, flow name, and Tdarr input subdirectory.
- Added Radarr copy-phase support so tagged movies can be routed into Tdarr alongside Sonarr content.
- Added `/version` API endpoint and header label displaying git version + last commit date.
- Added dedicated Settings modal opened from the header and moved routing controls into that modal.
- Added API fallback parsing of `.git` metadata files so branch/date can resolve in Docker even when the `git` binary is unavailable.

### Changed
- Refactored copy/restore pipeline to support route-based input subfolders and source prefixes while preserving existing backup/retention behavior.
- Worker/API Docker mounts now include dedicated Sonarr and Radarr library mounts (`SONARR_LIBRARY_MOUNT`, `RADARR_LIBRARY_MOUNT`) with fallback compatibility.
- Updated docs and environment template for Radarr settings, runtime settings file, and route-driven workflows.
- Updated README to document that from `v2.2.0` onward Tdarr API keys must be enabled in Tdarr (disabled by default) before using UI routing/API-key features.
- Header control now renders on the right of `Tdarr Sync Dashboard` as `branch (commit-date) | Settings`, and only `Settings` opens the modal.
- Removed boxed styling from the header version/settings control so it displays as inline text.
- Updated `docker-compose.yml` so `web` waits for a healthy `api` service before startup, reducing transient DNS/proxy errors during restarts.
- Temporarily disabled `remux` tag routes in the sync pipeline so tagged files are skipped for copy and restore downstream handling.

## [2.0.4] - 2025-01-29
### Added
- Added Release Drafter, CI checks (Ruff/Pytest), and a local code-check script with logging to `logs/tdarr_sync_build.log`.

### Changed
- Hardened local checks/tests to run cleanly (PYTHONPATH handling, deps install, Pydantic compatibility, and mocked Sonarr calls).
- Updated README repo URL and removed remaining whiskey-db references.

### Removed

## [2.0.3] - 2025-01-29
### Added
- Dashboard trigger form now includes a **Select** toggle that opens a modal for choosing series/seasons before starting a sync.
- `/sync/run` accepts structured selection payloads and passes them to the worker via the new `TDARR_SYNC_SELECTION` environment hook.

### Changed
- Manual sync trigger on the dashboard calls the API directly and surfaces inline success/error feedback instead of relying on a server action.
- Docker deployment no longer auto-runs syncs on a timer; scheduling is now cron-driven via the manual runner profile or direct CLI calls.
- Removed auto-run scheduling variables from the environment configuration template to match manual-only execution.

### Removed
- Deleted the `dev-docs/` directory and its contents after they were committed by mistake.

---

## [2.0.2] - 2025-10-14
### Added
- Password-protected “Restore Originals” workflow on the dashboard with modal series selection (supports ranges and comma lists) and detailed results.
- Restore Originals modal now supports per-season targeting so you can roll back individual seasons without touching the rest of a series.
- FastAPI `/restore/series` and `/restore/run` endpoints that validate the admin password, restore archived originals, archive transcoded files, and purge matching SQLite entries.

### Changed
- `.env.example` advertises the required `RESTORE_ADMIN_PASSWORD` variable for enabling the restore feature.
- Dashboard API calls now flow through a Next.js rewrite (`/tdarr-api/*`) so browsers can reach the FastAPI service without hard-coding container hostnames.
- Restore modal shows a live in-progress bar while a restore job is running so users have visible feedback during longer operations.
- `/restore/run` now accepts async submissions by default, returning a job id while the restore executes in the background; use the new `/restore/jobs/{job_id}` endpoint to poll status.
- Dashboard restore workflow polls job status and surfaces success/failure without relying on the Next.js proxy timeout, so long-running restores finish reliably.
- Restore API emits detailed job lifecycle logging (start, completion, failures) to help diagnose future issues.
- Hardened restore endpoint to tolerate Sonarr episode payloads without `seasonNumber` so season-level restores no longer crash the API.
- Restore process now leaves SQLite markers intact whenever any series reports errors, preventing accidental data loss on partial failures.
- Additional guards ensure malformed Sonarr episode entries and unexpected per-series exceptions no longer crash restores; failures are surfaced in the response instead of dropping the API connection.

---

## [2.0.1] - 2025-10-08
### Added
- Dashboard auto-refresh that polls `/sync/status` and reloads automatically when sync state changes.

### Changed
- Default deployment disables interactive CLI prompts (`INTERACTIVE`) so container runs are fully headless; pass `--interactive` only for manual CLI runs.
- Worker/API/web logging now respects the configured `TZ`, and the web logger writes timestamps in the same zone.
- API service mounts the Sonarr/Tdarr media directories, enabling web-triggered syncs to reuse library paths.
- Docker entrypoint ensures `/logs` and `/data` (and their contents) are owned by `PUID`/`PGID`.

### Fixed
- Consolidated log writer guarantees all `[WORKER]`, `[API]`, and `[WEB]` entries land in `tdarr_sync.log`.
- Next.js build passes after moving the server action to its own module and tightening SyncStatus types for auto-refresh.
- Web-triggered runs no longer fail due to missing TTYs; interactive prompts are skipped when none is available.

---

## [2.0.0] - 2025-10-08
### Added
- Docker-first deployment with `docker-compose.yml`, shared volumes, and `.env.example`.
- FastAPI service exposing health, metrics, processed file history, and manual sync trigger endpoints.
- Next.js dashboard (`web/`) that surfaces status, metrics, and a one-click sync trigger.
- Worker service wrapper that schedules `tdarr_sync.py` inside the container and respects interval/dry-run settings.

### Changed
- README restructured around the new containerised architecture while retaining legacy CLI guidance.
- Consolidated service logging into a single shared `tdarr_sync.log` with service-prefixed entries.

---

## [1.1.0] - 2025-08-12
### Changed
- **Archive originals only after a successful restore from `TDARR_OUTPUT_DIR`.**
  - No rename/move/delete during copy-to-Tdarr phase.
  - On restore: rename existing original with `BACKUP_SUFFIX`, optionally move it under `MOVE_ORIGINAL_FILES_DEST`, then restore the transcoded file.
  - Run deletion sweeper post-restore if `DELETE_ORIGINAL_FILES` is enabled.
- Kept SQLite `processed_files` logic intact.
- **No `.env` changes.** Behavior timing only.

### Why
- Prevents premature archival if Tdarr never outputs a file.
- Keeps library intact until a confirmed transcoded replacement exists.

### Notes
- If you relied on immediate archival, be aware this is now deferred.
- Existing `.orig` files remain; sweeper only affects items under `MOVE_ORIGINAL_FILES_DEST`.

[2.2.4]: https://github.com/keatre/tdarr_sync/compare/v2.2.3...v2.2.4
[2.2.3]: https://github.com/keatre/tdarr_sync/compare/v2.2.2...v2.2.3
[2.2.2]: https://github.com/keatre/tdarr_sync/compare/v2.2.1...v2.2.2
[2.2.1]: https://github.com/keatre/tdarr_sync/compare/v2.2.0...v2.2.1
[2.2.0]: https://github.com/keatre/tdarr_sync/compare/v2.0.4...v2.2.0
[2.0.4]: https://github.com/keatre/tdarr_sync/compare/v2.0.3...v2.0.4
[2.0.3]: https://github.com/keatre/tdarr_sync/compare/v2.0.2...v2.0.3
[2.0.2]: https://github.com/keatre/tdarr_sync/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/keatre/tdarr_sync/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/keatre/tdarr_sync/compare/v1.1.0...v2.0.0
[1.1.0]: https://github.com/keatre/tdarr_sync/compare/v1.0.0...v1.1.0
