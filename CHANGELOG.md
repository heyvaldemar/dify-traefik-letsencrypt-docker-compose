# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **`langgenius/dify-web:1.20.0` moved to `langgenius/dify-web:1.21.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`langgenius/dify-agent-local-sandbox:1.20.0` moved to `langgenius/dify-agent-local-sandbox:1.21.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`langgenius/dify-api:1.20.0` moved to `langgenius/dify-api:1.21.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`langgenius/dify-agent-backend:1.20.0` moved to `langgenius/dify-agent-backend:1.21.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.2.12] - 2026-12-22

### Changed

- **`langgenius/dify-plugin-daemon:0.6.19-local` moved to `langgenius/dify-plugin-daemon:0.6.20-local`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.2.11] - 2026-12-18

### Changed

- **`langgenius/dify-plugin-daemon:0.6.18-local` moved to `langgenius/dify-plugin-daemon:0.6.19-local`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.2.10] - 2026-12-18

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:941d9c397e4e…` to `sha256:a1e9a176df27…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.9] - 2026-12-16

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:dfa0119fead6…` to `sha256:941d9c397e4e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:15-alpine` was rebuilt upstream**; the pin moved from `sha256:4d19eae3dfa4…` to `sha256:6cf3558b7ebb…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.8] - 2026-12-16

### Changed

- **`langgenius/dify-plugin-daemon:0.6.17-local` moved to `langgenius/dify-plugin-daemon:0.6.18-local`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.2.7] - 2026-12-15

### Security

- **`busybox:1.37` was rebuilt upstream**; the pin moved from `sha256:a7dbc319b143…` to `sha256:adfef5f4800c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.6] - 2026-12-11

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:e7db1d52872c…` to `sha256:dfa0119fead6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.5] - 2026-12-09

### Changed

- **`langgenius/dify-plugin-daemon:0.6.16-local` moved to `langgenius/dify-plugin-daemon:0.6.17-local`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`langgenius/dify-web:1.20.0` was rebuilt upstream**; the pin moved from `sha256:70bfcf68a607…` to `sha256:a233595dd8af…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`langgenius/dify-agent-local-sandbox:1.20.0` was rebuilt upstream**; the pin moved from `sha256:06647550dd4c…` to `sha256:4dfb00dd18f3…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`langgenius/dify-api:1.20.0` was rebuilt upstream**; the pin moved from `sha256:9acb839cd797…` to `sha256:215b4d4cd78a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`langgenius/dify-agent-backend:1.20.0` was rebuilt upstream**; the pin moved from `sha256:16bb6ccb40e6…` to `sha256:fac2593d4526…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.4] - 2026-12-09

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:00c9734983e7…` to `sha256:e7db1d52872c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:15-alpine` was rebuilt upstream**; the pin moved from `sha256:e18480a22d6e…` to `sha256:4d19eae3dfa4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.3] - 2026-12-06

### Changed

- **Traefik 3.7 moved to 3.8.** Traefik 3.7 left support on 2026-11-23; 3.8.0 is the supported line. The pin moved from `3.7` to `3.8@sha256:00c9734983e7…` (the multi-arch index digest, checked against Docker Hub). Nothing in this template's Traefik configuration is on the 3.8 migration list: the changes are to the Kubernetes Gateway API and Ingress-NGINX providers, wildcard ACME hosts, BasicAuth passwords over 1024 bytes and path-sanitising edge cases. Deployment Verification runs the stack on it.

### Fixed

- **ShellCheck 0.12.0 no longer fails this template's CI.** The test scripts had `grep -q` at the end of a pipe under `pipefail`. `grep -q` quits at the first match, the producer can then die of SIGPIPE, and the pipeline's exit code becomes a race: a check could fail or pass by timing. They now read the whole stream (`grep PATTERN >/dev/null`), which keeps the same meaning without the race (ShellCheck SC2337). The lint job runs ShellCheck 0.12.0 pinned by digest instead of `:stable`, so a new ShellCheck arrives as a refresh on a branch and not as a red main.

## [1.2.2] - 2026-12-01

### Changed

- **`langgenius/dify-plugin-daemon:0.6.15-local` moved to `langgenius/dify-plugin-daemon:0.6.16-local`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.2.1] - 2026-11-24

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:649c6476d4c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.0] - 2026-11-22

### Changed

- **Dify 1.19.0 → 1.20.0**: the api, web, Agent backend and Local sandbox images move together (`langgenius/dify-api`, `dify-web`, `dify-agent-backend`, `dify-agent-local-sandbox`, all `1.20.0`); the plugin daemon was already on the `0.6.15-local` this release bundles. Read by hand: the [1.20.0 release notes](https://github.com/langgenius/dify/releases/tag/1.20.0) and the compose file and entrypoint at the `1.20.0` tag. What they mean here:
  - **Six database migrations** (head `53c10126d551` → `f8b6e2c4a901`: personal access tokens, file scanning, the Evaluation tables, which Community Edition gets too). The api applies them on start, as `DIFY_MIGRATION_ENABLED` defaults to true; none needs a manual backfill.
  - **`shared.env` is no longer loaded, and public URLs move to `urls.defaults`/`urls.env`.** Neither applies: this compose file passes `.env` and sets every public URL from `DIFY_HOSTNAME` itself.
  - **The new IM callback route** `/callbacks/human-input/v2/im/` → `api:5001` is already in the vendored nginx configuration, which is byte for byte Dify's `1.20.0` copy, as are the squid files.
  - **The two new Celery queues**, `human_input_delivery` and `human_input_contact_sync`, are in the image's default worker list, which this stack uses (it sets no `CELERY_QUEUES`); 1.20.0 also adds `evaluation` there.
  - **Dify's own `init_permissions` now also chowns the plugin daemon's storage to uid 1001.** That is for its bind-mounted `./volumes/plugin_daemon`; here the daemon's storage is a named volume, and the daemon image runs as the same `dify` user in 0.6.14 and 0.6.15.
- **`OPENAPI_ENABLED` and `NEXT_PUBLIC_ENABLE_HITL_IM` are written out in `.env.example`, both `true`.** 1.20.0 turned both on by default: `/openapi/v1/*` for personal access tokens and `difyctl` (each call still needs a token), and New HITL, approvals and contacts in messaging tools. A deployment without the lines gets the same defaults; the lines are there so the switch is in sight. Set either to `false` to turn it off.

### Removed

- **`EXPERIMENTAL_ENABLE_VINEXT`** from `.env.example`: Dify 1.20.0 removed the setting from the web image, so the line no longer did anything.

## [1.1.22] - 2026-11-19

### Security

- **`postgres:15-alpine` was rebuilt upstream**; the pin moved from `sha256:fc41cfa8a90c…` to `sha256:e18480a22d6e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.21] - 2026-11-19

### Security

- **`ubuntu/squid:6.6-24.04_edge` was rebuilt upstream**; the pin moved from `sha256:8a3baed477e2…` to `sha256:d9c34c5ab74c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.20] - 2026-11-14

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:180aa0fae8ca…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.19] - 2026-11-14

### Security

- **`postgres:15-alpine` was rebuilt upstream**; the pin moved from `sha256:aae6554de426…` to `sha256:fc41cfa8a90c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.18] - 2026-11-11

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:180aa0fae8ca…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.17] - 2026-11-11

### Security

- **`redis:7.4-alpine` was rebuilt upstream**; the pin moved from `sha256:c5d34a98396a…` to `sha256:7b1753b4c5ad…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [1.1.16] - 2026-11-08

### Changed

- **`semitechnologies/weaviate:1.27.0` moved to `semitechnologies/weaviate:1.27.27`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`langgenius/dify-plugin-daemon:0.6.14-local` moved to `langgenius/dify-plugin-daemon:0.6.15-local`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.1.15] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`redis:7.4-alpine` was rebuilt upstream**; the pin moved from `sha256:8da19c7399dc…` to `sha256:c5d34a98396a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:15-alpine` was rebuilt upstream**; the pin moved from `sha256:54e0dd8e8cdd…` to `sha256:aae6554de426…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.14] - 2026-11-05

### Fixed

- **The Dify 1.19.0 upgrade in 1.1.13 was half done; this finishes it.** 1.1.13 moved the api, web, Agent Backend and Local sandbox images to 1.19.0 and left two things at 1.18.0. Dify's upgrade guide says to move the components together.
  - **The plugin daemon moves from `0.6.10-local` to `0.6.14-local`**, the version 1.19.0 ships with.
  - **`nginx/nginx.conf.template`, `nginx/proxy.conf.template` and `nginx/conf.d/default.conf.template` are re-vendored from Dify 1.19.0.** The routing table gains `/callbacks/human-input/v2/im/` to the api, which 1.1.13 sent to the web frontend instead.
  - **nginx forwards the `Host` header the client sent, and its port only when it carries one.** On 1.1.13 nginx sent its own internal port as `X-Forwarded-Port`.
  - Upgrading from 1.1.13 needs no data step: the database already migrated to 1.19.0 when 1.1.13 started. Do not go back to 1.1.12 after running 1.1.13, because Dify does not support downgrading a migrated database.

## [1.1.13] - 2026-11-05

### Changed

- **`langgenius/dify-web:1.18.0` moved to `langgenius/dify-web:1.19.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`langgenius/dify-agent-local-sandbox:1.18.0` moved to `langgenius/dify-agent-local-sandbox:1.19.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`langgenius/dify-api:1.18.0` moved to `langgenius/dify-api:1.19.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`langgenius/dify-agent-backend:1.18.0` moved to `langgenius/dify-agent-backend:1.19.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.1.12] - 2026-11-04

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.11] - 2026-10-31

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.10] - 2026-10-29

### Security

- **`redis:7.4-alpine` was rebuilt upstream**; the pin moved from `sha256:6ba19c50b567…` to `sha256:8da19c7399dc…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`busybox:1.37` was rebuilt upstream**; the pin moved from `sha256:bdf57e528e45…` to `sha256:a7dbc319b143…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.9] - 2026-10-27

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`redis:7.4-alpine` was rebuilt upstream**; the pin moved from `sha256:57e4255cc971…` to `sha256:6ba19c50b567…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.8] - 2026-10-26

### Security

- **`postgres:15-alpine` was rebuilt upstream**; the pin moved from `sha256:a8e042598834…` to `sha256:54e0dd8e8cdd…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`nginx/proxy.conf.template` re-vendored from Dify 1.18.0.** Dify's own now sends `X-Forwarded-For` as the address nginx took the request from (`$remote_addr`), no longer the chain the client sent with it (langgenius/dify 8ac58b0, 2026-10-12). The images moved to 1.18.0 in 1.1.7 and this file did not; the freshness check found it. Nothing changes for a deployment from this template: Dify reads the header only with `RESPECT_XFORWARD_HEADERS_ENABLED`, which is off by default and not set here, and with it on, its ProxyFix trusts one hop, Traefik's, before and after.

## [1.1.7] - 2026-10-24

### Changed

- **`langgenius/dify-web:1.17.1` moved to `langgenius/dify-web:1.18.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`langgenius/dify-agent-local-sandbox:1.17.1` moved to `langgenius/dify-agent-local-sandbox:1.18.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`langgenius/dify-api:1.17.1` moved to `langgenius/dify-api:1.18.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`langgenius/dify-agent-backend:1.17.1` moved to `langgenius/dify-agent-backend:1.18.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.1.6] - 2026-10-23

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:22a759fb803a…` to `sha256:c8a121e4bb13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`redis:7.4-alpine` was rebuilt upstream**; the pin moved from `sha256:892022f9f18c…` to `sha256:57e4255cc971…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:15-alpine` was rebuilt upstream**; the pin moved from `sha256:d2c2ced0372e…` to `sha256:a8e042598834…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.5] - 2026-10-22

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:6d3e069ee484…` to `sha256:22a759fb803a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`redis:7.4-alpine` was rebuilt upstream**; the pin moved from `sha256:858f009f9709…` to `sha256:892022f9f18c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:15-alpine` was rebuilt upstream**; the pin moved from `sha256:f7d23353e1b1…` to `sha256:d2c2ced0372e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.4] - 2026-10-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:0f6150202bc1…` to `sha256:6d3e069ee484…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.3] - 2026-10-16

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:575fa15b1350…` to `sha256:0f6150202bc1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

## [1.1.2] - 2026-10-09

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b588cb566045…` to `sha256:575fa15b1350…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.1] - 2026-10-07

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:24841fe2de73…` to `sha256:b588cb566045…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [1.1.0] - 2026-09-26

### Added

- **Traefik's timeouts also answer to the fleet-wide names.**
  `TRAEFIK_READ_TIMEOUT`, `TRAEFIK_WRITE_TIMEOUT` and `TRAEFIK_IDLE_TIMEOUT` now
  set the HTTPS entry point's timeouts here as in every other Traefik template
  in the fleet. When set they win; `DIFY_REQUEST_TIMEOUT` keep working exactly as before,
  and a deployment that sets neither gets the same defaults.

## [1.0.5] - 2026-09-23

### Fixed

- **CI had never run the restore scripts.** The test restored with its own
  copy of the commands. The scripts read their database name, user, backup
  directory and data paths from the shell that ran them rather than from
  `.env` or the stack, so a value set in `.env` was not the one they used, they
  could only be run by hand, and a failed step left the stopped services
  stopped. The data restore cleared with `rm -rf dir/*`, which leaves every
  dotfile of the newer state in place. They now take every value from the running backups container,
  accept the backup file name as an argument, start the services again
  whatever happens, and CI runs both.

### Changed

- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.

### Security

- **`busybox:1.37` was rebuilt upstream**; the pin moved from `sha256:9db7b59979c3…` to `sha256:bdf57e528e45…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.4] - 2026-09-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1c32e7c36820…` to `sha256:24841fe2de73…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`redis:7.4-alpine` was rebuilt upstream**; the pin moved from `sha256:520775a41a63…` to `sha256:858f009f9709…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:15-alpine` was rebuilt upstream**; the pin moved from `sha256:a46e076249ce…` to `sha256:f7d23353e1b1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.3] - 2026-09-18

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f86a2cab1b5c…` to `sha256:1c32e7c36820…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`redis:7.4-alpine` was rebuilt upstream**; the pin moved from `sha256:ff02b58f971e…` to `sha256:520775a41a63…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:15-alpine` was rebuilt upstream**; the pin moved from `sha256:fe0737ba566a…` to `sha256:a46e076249ce…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.2] - 2026-09-10

### Fixed

- **The vendored-configuration check compared the wrong thing.** It captured
  each upstream file in a shell variable, and `$(...)` strips trailing
  newlines, so every file differed from its own byte-identical copy by exactly
  its last byte. The job runs only on the schedule, so its first real run was
  the morning after it shipped, and it failed on all ten files. It downloads to
  a file and diffs files now.

### Changed

- **Re-vendored `ssrf_proxy/squid-agent.conf.template` and
  `ssrf_proxy/docker-agent-entrypoint.sh` at Dify 1.17.1**, and gave
  `agent_ssrf_proxy` the two variables that release added to it. 1.17.1 gives
  the agent's proxy the same optional private-network allowlist the other
  proxy already had: `DIFY_SSRF_PROXY_ALLOW_PRIVATE_IPS` and
  `DIFY_SSRF_PROXY_ALLOW_PRIVATE_DOMAINS`, both empty by default, which is the
  containment. This is the change the check exists to catch, and the first one
  it caught.

## [1.0.1] - 2026-09-10

### Changed

- **`langgenius/dify-web:1.17.0` moved to `langgenius/dify-web:1.17.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`langgenius/dify-agent-local-sandbox:1.17.0` moved to `langgenius/dify-agent-local-sandbox:1.17.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`langgenius/dify-api:1.17.0` moved to `langgenius/dify-api:1.17.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`langgenius/dify-agent-backend:1.17.0` moved to `langgenius/dify-agent-backend:1.17.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.0.0] - 2026-09-09

First release. A production deployment of Dify behind Traefik, built to the
fleet standard established in
[keycloak-traefik-letsencrypt-docker-compose](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose).

### Added

- **Dify 1.17.0, eighteen containers, thirteen images pinned by digest.**
  Everything Dify's own compose file starts without a profile, plus PostgreSQL,
  Weaviate and the websocket worker, plus Traefik and a backups sidecar. Five
  of the pins name a version where upstream says `:latest`.
- **One hostname instead of nine URLs.** Dify reads nine separate URL variables
  and ships them all empty, and empty means "guess from the request" — which is
  what breaks e-mail links, the Human Input node and signed file URLs behind a
  reverse proxy. `DIFY_HOSTNAME` derives all nine; the two that must stay
  internal keep their internal addresses.
- **Twelve secrets that are yours.** Every published default in Dify's compose
  file — the database and Redis passwords, the sandbox key, the plugin daemon
  key, the inner API key, the agent token named "for-dev-only", the Weaviate
  API key — is required here, with the command that generates it in
  `.env.example`, and the stack refuses to start without one.
- **Dify's own nginx, with Traefik in front.** Its eleven-entry routing table
  stays upstream's, including the `/e/` rule that builds the public webhook URL
  per request — something a static Traefik label cannot express. The ten
  configuration files it and the two squid proxies read are vendored here, and
  CI diffs each of them against Dify at the pinned version, so a routing change
  upstream is a red build rather than a deployment quietly serving the old table.
- **Backups of both databases and the application data**, each written to a
  `.partial` name and renamed only on success, with a `.failed` rename that
  keeps the evidence. The plugin daemon's database is created on first use, so
  a stack that has never run a plugin reports a skip rather than a failure.
- **Two restore scripts**, database (either one) and application data, each of
  which validates the archive it was handed before it stops anything.
- **Deployment Verification workflow.** Trivy scans of all thirteen images, a
  daily freshness check that also diffs the vendored configuration, and a deploy
  job that boots from `.env.example` itself and requires the console API to
  answer its setup state through Traefik, the Celery worker to complete a
  scheduled task rather than merely run, the code sandbox to answer the api
  while being on no routable network, a dump and an archive to be produced and
  readable, the eight backup and restore scenarios to pass, and Dify to come
  back up on the database the restore test replaced underneath it.
- **`update.sh`**, container hardening on every service, resource limits and
  reservations on all eighteen, and a sixty-second `stop_grace_period` on the
  database, the cache and the vector store.

### Notes for anyone adapting this from Dify's own compose file

Five things that only running it finds, each of which cost a deploy here so it
does not cost one there:

- **`DIFY_AGENT_SERVER_SECRET_KEY` is not free-form.** The agent backend
  refuses to start unless it is unpadded base64url decoding to exactly 32
  bytes. `openssl rand -base64 42` produces something that looks fine and is
  rejected.
- **nginx needs the Debian image, not alpine.** Dify's nginx entrypoint is a
  bash script and the alpine image has no bash: the container restarts forever
  on `/docker-entrypoint.sh: not found`.
- **`conf.d` cannot be mounted read-only.** The entrypoint renders the routing
  table into `/etc/nginx/conf.d/default.conf` at boot. A read-only directory
  mount makes that write fail silently, and nginx comes up listening on nothing
  while its log shows worker processes starting normally. Mount the template
  file, not the directory.
- **Dify's `.env` is not a shell script.** `LOG_DATEFORMAT=%Y-%m-%d %H:%M:%S`
  is a perfectly good compose value and a syntax error for anything that reads
  the file with `source`. It is quoted here, and the end-to-end test assigns
  each line rather than executing it.
- **The plugin debugging port is not published.** Upstream's compose file
  publishes 5003; a production deployment has no use for it.

[Unreleased]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.2.12...HEAD
[1.2.12]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.2.11...v1.2.12
[1.2.11]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.2.10...v1.2.11
[1.2.10]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.2.9...v1.2.10
[1.2.9]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.2.8...v1.2.9
[1.2.8]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.2.7...v1.2.8
[1.2.7]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.2.6...v1.2.7
[1.2.6]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.2.5...v1.2.6
[1.2.5]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.2.4...v1.2.5
[1.2.4]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.2.3...v1.2.4
[1.2.3]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.1.22...v1.2.0
[1.1.22]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.1.21...v1.1.22
[1.1.21]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.1.20...v1.1.21
[1.1.20]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.1.19...v1.1.20
[1.1.19]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.1.18...v1.1.19
[1.1.18]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.1.17...v1.1.18
[1.1.17]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.1.16...v1.1.17
[1.1.16]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.1.15...v1.1.16
[1.1.15]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.1.14...v1.1.15
[1.1.14]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.1.13...v1.1.14
[1.1.13]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.1.12...v1.1.13
[1.1.12]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.1.11...v1.1.12
[1.1.11]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.1.10...v1.1.11
[1.1.10]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.1.9...v1.1.10
[1.1.9]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.1.8...v1.1.9
[1.1.8]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.1.7...v1.1.8
[1.1.7]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.1.6...v1.1.7
[1.1.6]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.1.5...v1.1.6
[1.1.5]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.1.4...v1.1.5
[1.1.4]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.0.5...v1.1.0
[1.0.4]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/heyvaldemar/dify-traefik-letsencrypt-docker-compose/releases/tag/v1.0.0
