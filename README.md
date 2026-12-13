<p align="center">
  <img src="docs/img/logo.svg" width="76" height="76" alt="PHP Platform logo">
</p>

<h1 align="center">PHP Platform</h1>

<p align="center">
  Shared <strong>FrankenPHP / PHP 8.5 &amp; 8.6</strong> Docker base images, GitHub <strong>Reusable Workflows</strong>, and a shared <strong>Renovate preset</strong> for all applications created from <a href="https://github.com/rdurica/php-starter-kit"><strong>rdurica/php-starter-kit</strong></a>.
</p>

<p align="center">
  <a href="https://www.php.net/"><img src="https://img.shields.io/badge/PHP-8.5%20%7C%208.6-777BB4?style=flat&amp;logo=php&amp;logoColor=white" alt="PHP 8.5 | 8.6"></a>
  <a href="https://frankenphp.dev/"><img src="https://img.shields.io/badge/FrankenPHP-1.14-0EA5E9?style=flat" alt="FrankenPHP 1.14"></a>
  <a href="https://github.com/rdurica/php-platform/actions/workflows/ci.yaml"><img src="https://github.com/rdurica/php-platform/actions/workflows/ci.yaml/badge.svg" alt="Platform CI"></a>
  <a href="https://github.com/rdurica/php-platform/actions/workflows/publish-images.yaml"><img src="https://github.com/rdurica/php-platform/actions/workflows/publish-images.yaml/badge.svg" alt="Publish Images"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-22C55E?style=flat" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#architecture">Architecture</a> &nbsp;·&nbsp;
  <a href="#base-docker-images-ghcr">Base Images</a> &nbsp;·&nbsp;
  <a href="#tagging-policy">Tagging Policy</a> &nbsp;·&nbsp;
  <a href="#reusable-workflows">Reusable Workflows</a> &nbsp;·&nbsp;
  <a href="#renovate-preset-renovate-presetjson">Renovate Preset</a> &nbsp;·&nbsp;
  <a href="#releasing-a-platform-update">Releasing</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/img/banner-light.svg">
    <img src="docs/img/banner-dark.svg" width="100%" alt="PHP Platform — Centralized PHP runtime, maintained in one place">
  </picture>
</p>

> [!TIP]
> **Looking to start a new PHP project?**
> Use the **[rdurica/php-starter-kit](https://github.com/rdurica/php-starter-kit)** template repository — it consumes these base images, reusable workflows, and Renovate preset out of the box.

---

## Architecture

Instead of copying Dockerfiles, Caddy configs, PHP INI settings, and CI pipelines into every application repository, shared infrastructure lives here and is consumed via versioned tags:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/img/architecture-light.svg">
    <img src="docs/img/architecture-dark.svg" width="100%" alt="Architecture between rdurica/php-platform and downstream applications">
  </picture>
</p>

---

## Base Docker Images (GHCR)

Published on every `v*.*.*` tag via [publish-images.yaml](.github/workflows/publish-images.yaml):

| Image | Base / Contents | Intended Use |
| --- | --- | --- |
| `ghcr.io/rdurica/php-platform/prod:<ver>` | FrankenPHP 1.14 (`php8.5-alpine` / `php8.6-alpine`), production `php.ini` (`expose_php = Off`, `post_max_size = 8M`, `upload_max_filesize = 2M`), OPcache (`256M`) + tracing JIT (`128M`), hardened `Caddyfile` (`admin off`, security headers, Zstd/Brotli/Gzip, 8 MiB request body limit matching `post_max_size`), `docker-entrypoint.sh` (`APP_NAME` aware, DB/Redis wait, Laravel/Symfony auto-migrations), `robbyte` user, `/up` `HEALTHCHECK` (no Composer) | Final runtime stage in app `build/prod/Dockerfile` |
| `ghcr.io/rdurica/php-platform/ci:<ver>` | FrankenPHP 1.14 (`php8.5-alpine` / `php8.6-alpine`), PHP extensions (`pdo`, `pdo_mysql`, `mysqli`, `pdo_pgsql`, `pgsql`, `zip`, `intl`, `bcmath`, `gd`, `sockets`), `git`, Composer 2 | `vendor` build stage in prod Dockerfiles & fast CI tests |
| `ghcr.io/rdurica/php-platform/dev:<ver>` | Everything in `ci` + Xdebug 3, Node.js/npm, OpenSSH, Symfony CLI, Laravel installer (`/usr/local/bin/laravel`), baked dev `Caddyfile` (auto HTTPS + Vite HMR proxy, same 8 MiB request body limit and PHP upload limits as `prod`), `entrypoint.sh` (auto-starts `npm run dev` when `node_modules` exists) | Local development via `compose.yaml` |

### Tagging Policy

Docker base images combine the platform SemVer version with a `-php<major>.<minor>` compatibility suffix (`1.3.1-php8.6`), while git tags and reusable workflow refs stay pure SemVer (`@v1.3.1`).

| Tag format | Example | Behavior |
| --- | --- | --- |
| Exact SemVer + PHP | `1.3.1-php8.6` | Immutable pin (recommended in apps for reproducible builds + Renovate PRs) |
| Minor + PHP | `1.3-php8.6` | Moves with patch releases (`1.3.x-php8.6`) |
| Major + PHP | `1-php8.6` | Moves with minor & patch releases (`1.x.x-php8.6`) |
| PHP branch | `php8.6` | Rolling latest for a PHP minor branch |
| Latest | `latest` | Latest published build of the default PHP version (`8.6`) |

Because Renovate's default Docker versioning splits tags at the first `-` (treating `php8.5` as a compatibility suffix), Renovate automatically proposes and auto-merges `1.2.0-php8.5` → `1.3.1-php8.5`, while **never** silently jumping from `-php8.5` to `-php8.6`. Upgrading an app to a newer PHP minor branch is always an explicit change (`-php8.5` → `-php8.6`).

> [!NOTE]
> **Adding a new PHP minor branch (e.g. `8.7`):** add `'8.7'` to `strategy.matrix.php` in both [.github/workflows/ci.yaml](.github/workflows/ci.yaml) and [.github/workflows/publish-images.yaml](.github/workflows/publish-images.yaml), release a new SemVer tag, and opt applications in explicitly by updating `-php8.6` → `-php8.7`.

### Exact Upstream Versions (OCI Labels)

Every published image records the exact upstream patch versions detected at build time:

```bash
docker inspect --format '{{ index .Config.Labels "dev.php-platform.php-version" }} / {{ index .Config.Labels "dev.php-platform.frankenphp-version" }}' ghcr.io/rdurica/php-platform/prod:1.3.1-php8.6
```

- `dev.php-platform.php-version` (e.g. `8.6.0`)
- `dev.php-platform.php-minor` (e.g. `8.6`)
- `dev.php-platform.frankenphp-version`

---

## Reusable Workflows

All workflows support exact version pinning (`@v1.3.1`, recommended with Renovate) or rolling major pinning (`@v1`).

### 1. Code Quality ([reusable-code-quality.yaml](.github/workflows/reusable-code-quality.yaml))

Validates Compose files, runs frontend checks (`typecheck`, `lint`, `format:check` when `src/package.json` exists), and runs backend checks (`composer validate --strict`, PHPStan, PHP CS Fixer, `composer audit` when `src/composer.json` exists).

```yaml
jobs:
  quality:
    uses: rdurica/php-platform/.github/workflows/reusable-code-quality.yaml@v1.3.1
```

| Input | Default | Description |
| --- | --- | --- |
| `node-version` | `'26'` | Node.js version for frontend checks |
| `compose-ci-file` | `'compose.ci.yaml'` | CI Compose file path |
| `run-compose-config` | `true` | Validate `compose.yaml` and CI Compose file |
| `run-frontend` | `true` | Run npm checks if `src/package.json` exists |
| `run-backend` | `true` | Run Composer/PHPStan/CS Fixer checks |

### 2. CI Checks ([reusable-ci-checks.yaml](.github/workflows/reusable-ci-checks.yaml))

Handles boilerplate CI validation (`docker compose config` and Hadolint on `build/prod/Dockerfile`) while leaving your app's `tests` job directly inside `.github/workflows/ci.yaml` so you can freely customize database services, fixtures, or test commands per app.

```yaml
jobs:
  checks:
    uses: rdurica/php-platform/.github/workflows/reusable-ci-checks.yaml@v1.3.1
```

| Input | Default | Description |
| --- | --- | --- |
| `dockerfile` | `'build/prod/Dockerfile'` | Dockerfile path to lint with Hadolint |
| `compose-ci-file` | `'compose.ci.yaml'` | CI Compose file path |
| `hadolint-ignore` | `'DL3018,DL3066,DL4006,SC2028'` | Comma-separated Hadolint rules to ignore |

### 3. Production Image Build ([reusable-build.yaml](.github/workflows/reusable-build.yaml))

Multi-stage production build, GHCR push, and Trivy vulnerability scan with SARIF upload. Private repositories without GitHub Advanced Security cannot upload SARIF; set `trivy-sarif-upload: false` there.

```yaml
jobs:
  build:
    permissions:
      contents: read
      packages: write
      security-events: write
    uses: rdurica/php-platform/.github/workflows/reusable-build.yaml@v1.3.1
```

| Input | Default | Description |
| --- | --- | --- |
| `dockerfile` | `'build/prod/Dockerfile'` | Production Dockerfile path |
| `context` | `'.'` | Docker build context |
| `registry` | `'ghcr.io'` | Target container registry |
| `push-latest` | `true` | Also push `:latest` tag |
| `trivy-scan` | `true` | Scan built digest with Trivy |
| `trivy-sarif-upload` | `true` | Upload results to GitHub code scanning; when `false`, print a table and fail on fixable `CRITICAL` vulnerabilities |

---

## Renovate Preset ([renovate-preset.json](renovate-preset.json))

Applications inherit the shared preset via `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>rdurica/php-platform//renovate-preset"]
}
```

Behavior:

- Groups `ghcr.io/rdurica/php-platform/*` Docker image updates and `rdurica/php-platform` reusable workflow tag updates into a single **`php-platform`** PR per release.
- Enables `automerge` (when CI passes) for **`minor`**, **`patch`**, and **`digest`** updates.
- Keeps **`major`** updates (e.g., `v1` → `v2`) manual for explicit review; `-php<minor>` suffixes stay locked to their chosen PHP branch.

---

## Releasing a Platform Update

1. Make changes in `docker/` or `.github/workflows/`.
2. Open a PR or push to `main` — [Platform CI](.github/workflows/ci.yaml) lints and smoke-tests all variants across configured PHP versions.
3. Create and push a SemVer tag (e.g., `git tag -a v1.3.1 -m "v1.3.1" && git push origin v1.3.1`).
4. [Publish Base Images](.github/workflows/publish-images.yaml) builds and pushes `1.3.1-php8.5`, `1.3.1-php8.6`, `1.3-php8.5`, `1.3-php8.6`, `1-php8.5`, `1-php8.6`, `php8.5`, `php8.6`, and `latest` for `prod`, `ci`, and `dev` to GHCR, embeds exact PHP & FrankenPHP OCI labels, scans each image with Trivy, and updates the floating `v1` git tag.
5. Renovate propagates `1.3.1-php8.5` / `1.3.1-php8.6` and `@v1.3.1` across all connected application repositories.

---

## Related Repositories

- **[rdurica/php-starter-kit](https://github.com/rdurica/php-starter-kit)** — Template repository for starting new Laravel, Symfony, or Nette applications on top of `php-platform`.
- **[rdurica/php_starter_kit](https://github.com/rdurica/php_starter_kit)** — Legacy monolithic starter kit (unsupported).

---

## License

This project is licensed under the terms of the [MIT License](LICENSE).
