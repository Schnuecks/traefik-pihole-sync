# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project uses [Semantic Versioning](https://semver.org/).

## 2.0.5

### Security
- The image now ships OpenSSL 3.5.10 from the Debian security updates, fixing CVE-2026-107494 and CVE-2026-124709 reported by the weekly image scan.

## 2.0.4

### Fixed
- Failed Pi-hole record writes now fail the sync cycle instead of leaving the health check green and `--once` exiting with `0`. Repeated write failures are deduplicated in the log, and adding a replacement record is skipped if deleting the previous record failed.
- Stopping the container (`SIGTERM`) during a sync cycle now persists already written records to the state file before logging out of Pi-hole.
- Startup now checks that the state directory is writable (unless `DRY_RUN=true`) before writing anything to Pi-hole.
- `DOMAINS` now rejects wildcard entries such as `*.example.com` and invalid domain names instead of silently matching nothing. `CNAME_TARGET`, `PIHOLE_URL`, `TRAEFIK_API_URL`, `WRITE_DELAY` and `LOG_LEVEL` are validated on startup as well, and an empty `LOG_LEVEL` falls back to `INFO`.
- Hostname validation no longer accepts a trailing newline before a dot.
- Names with a manual record are no longer touched even when the manual record matches one of several desired records, and managed records are no longer deleted during a target change when a foreign record blocks adding the replacement.
- `logout()` suppresses `InsecureRequestWarning` when `PIHOLE_VERIFY_TLS=false`, `Retry-After: nan` is ignored, and `authenticate()` checks `session.valid` and avoids repeating login calls when Pi-hole does not issue a session ID.
- `--healthcheck` keeps an explicit `HEALTH_MAX_AGE` even if `SYNC_INTERVAL` is empty.
- Release CI runs the container smoke test and Trivy vulnerability gate before pushing the multi-arch image to GHCR.

## 2.0.3

### Security
- The image now installs the Debian security updates that the base image does not contain yet. This fixes two vulnerabilities in zlib (CVE-2026-76844, CVE-2026-85091) and one in apt (CVE-2026-109518) that the weekly image scan reported.

### Changed
- The image is based on Python 3.15. The tests also run on Python 3.15.

## 2.0.2

### Security
- certifi 2026.10.19 removes the emSign root certificates, which are no longer trusted
  (GHSA-6q48-6c7w-9gw2). The tool uses certifi to check the HTTPS certificates of Traefik
  and Pi-hole.
- The Docker image no longer contains pip. It is only needed to build the image, and the
  copy of certifi bundled with pip was affected as well.

## 2.0.1

### Changed
- The Docker image now runs on Python 3.14 (was 3.12).

### Tests
- CI also runs the test suite on Python 3.14, the version in the Docker image.
- Property-based tests with random input (Hypothesis) for the rule parser, the Pi-hole
  entry parsers, the domain filter and the rule that records the tool did not create are
  never touched.

## 2.0.0

### Changed (breaking)
- `DOMAINS` is required. Local Pi-hole records override public DNS for the whole network, so
  syncing every hostname could hijack domains you do not own (for example through a typo in
  a router rule). Set your own domains, or `DOMAINS=*` to keep syncing every hostname; the
  tool then warns at every start. `ALLOWED_ZONE` still works as before.

### Security
- `PIHOLE_VERIFY_TLS=false` no longer silences urllib3 warnings for the whole process; the
  tool logs one warning at start instead.
- GitHub Actions are pinned to commit SHAs and the base image to a digest; Dependabot keeps
  them up to date.

### Documentation
- README: when `http://` to Pi-hole is acceptable, the app password with `app_sudo` is
  effectively an admin password, and how to limit who can read the Traefik API.

## 1.0.0

First stable release.

### Features
- Reads `Host()` rules of Traefik HTTP routers, optionally `HostSNI()` rules of TCP routers
  (`TRAEFIK_TCP_ROUTERS`), with every page of the Traefik API. `Host()` matchers with several
  values (Traefik v2) and double-quoted values are supported.
- A records (`TARGET_IP`), AAAA records (`TARGET_IPV6`) or CNAME records
  (`RECORD_TYPE=CNAME` with `CNAME_TARGET`, optionally with an A/AAAA record for the target
  itself).
- Several Pi-hole instances in `PIHOLE_URL`, with one password for all or one per instance,
  and a separate state per instance. Instances without a password skip authentication.
- `DOMAINS` filter for one or more domains; `INCLUDE_APEX` adds the matching domain itself,
  so multi-part suffixes such as `.co.uk` work.
- Only records the tool created are ever deleted; names with records it did not create are
  left alone. Deletion waits `DELETE_THRESHOLD` cycles; a changed target is replaced at once.
  `DRY_RUN=true` logs changes without writing anything.
- `PIHOLE_VERIFY_TLS` (`true`, `false` or a CA bundle path); TLS is verified by default.
- Built-in health check (`--healthcheck`) and `--once` for a single run.
- Container runs as a non-root user; images for amd64 and arm64.

### Security
- Requests to Pi-hole do not follow redirects, so the session ID and the password can never
  be sent to another address. A redirect is reported as an error.
- A `Retry-After` header from Pi-hole is capped at 300 seconds.
- A damaged state file stops the tool with a clear message instead of a traceback.

### Deprecated
- `ALLOWED_ZONE` (use `DOMAINS`), `PIHOLE_APP_PASSWORD` and `PIHOLE_APP_PASSWORD_FILE`
  (use `PIHOLE_PASSWORD` and `PIHOLE_PASSWORD_FILE`). They still work, and an old
  `managed_hosts.json` state file is migrated automatically.
