# Contributing to Tracewick

Thank you for your interest in Tracewick! This guide explains how to propose changes.

## Before you start

- For anything larger than a small fix, open an issue first so we can agree on the approach.
- Architecture decisions are recorded in [`docs/adr/`](docs/adr/). A change that contradicts an
  accepted ADR needs a new ADR.

## Development setup

You need PHP 8.2+ and Composer. Install [ext-excimer](https://www.mediawiki.org/wiki/Excimer) to run
the integration tests; without it they are skipped. Prefer
[PIE](https://php.github.io/pie/) (`pie install wikimedia/excimer`); PECL is deprecated — see
[docs/install-excimer.md](docs/install-excimer.md).

```bash
composer install
make help   # list available targets
make ci     # run every check CI runs on a pull request
```

| Target                  | What it does                                              |
|-------------------------|-----------------------------------------------------------|
| `make lint`             | `composer validate`, `composer normalize`, PHP-CS-Fixer    |
| `make cs-fix`           | Fix coding style and normalize `composer.json`            |
| `make stan`             | PHPStan at level `max` with strict and deprecation rules  |
| `make rector`           | Check for pending Rector refactorings                     |
| `make deps`             | Detect unused and undeclared Composer dependencies        |
| `make test`             | Run the unit and integration test suites                  |
| `make coverage`         | Run the tests with coverage reports in `build/coverage/`  |
| `make infection`        | Mutation testing with [Infection](https://infection.github.io/) |

Coverage needs [pcov](https://github.com/krakjoe/pcov) or Xdebug. Infection is not a Composer
dependency because recent versions need PHP 8.3 or newer; install its
[PHAR](https://infection.github.io/guide/installation.html) (CI uses the version in
`.github/workflows/ci.yml`).

Every entry under `mutators` in `infection.json5` must say why the mutant is equivalent (or only
observable across processes / extension versions). Prefer a real test—often with `pcntl_fork`—over
a new ignore. Never lower `minMsi` / `minCoveredMsi` to silence escapes.

## Development stand

The stand in [`compose.yaml`](compose.yaml) gives you PHP with ext-excimer and the backends Tracewick
talks to, so you need only Docker with Compose v2 on your machine:

```bash
make stand-up      # start the backends and wait until they are ready
make stand-smoke   # check that the stand is wired correctly
make stand-test    # install dependencies and run all test suites with ext-excimer
make stand-ci      # run everything CI runs on a pull request
make stand-shell   # open a shell in the PHP container
make stand-down    # stop everything and remove volumes
```

Set `PHP_VERSION` (8.2–8.6 supported; 8.5 by default) to use another PHP version, for example
`make stand-test PHP_VERSION=8.2`. Each PHP version gets its own image (`tracewick-php:<version>`),
built on first use; after changing anything under `docker/php/`, rebuild it with
`make stand-build`. The PHP container runs as your user, so files it creates in the working copy
stay yours.

The PHP 8.6 job uses the stable Docker image (`php:8.6-cli-bookworm`):

```bash
make stand-build PHP_VERSION=8.6
make stand-test PHP_VERSION=8.6
```

PHP 8.6 uses released Excimer 1.2.8, published on 3 December 2026. The released package
passed the lowest/highest dependency jobs and the real-extension stand. Older PHP versions,
including the default 8.5 stand, retain Excimer 1.2.7. No dev source or platform bypass is used.
See [installation and validation evidence](docs/install-excimer.md#php-86).

The stand is for developing and testing Tracewick only. Neither `compose.yaml` nor `docker/` ships
in the Composer package. Its PHP image deliberately runs with strict development settings
(`docker/php/conf.d/zz-tracewick.ini`: all errors displayed, assertions on), so that tests fail on
any notice or deprecation; this says nothing about how applications should configure PHP.

To look at profiles, open Grafana at http://127.0.0.1:3000, choose Explore (or Drilldown →
Profiles) and the provisioned Pyroscope data source; or use the Pyroscope UI at
http://127.0.0.1:4040.

| Service        | URL from the host        | URL inside the stand        | Purpose                       |
|----------------|--------------------------|-----------------------------|-------------------------------|
| Pyroscope      | http://127.0.0.1:4040    | `http://pyroscope:4040`     | Profile storage and UI        |
| Grafana        | http://127.0.0.1:3000    | `http://grafana:3000`       | Profiles explorer, no login   |
| OTel Collector | 127.0.0.1:4317 (gRPC), http://127.0.0.1:4318 | `http://otel-collector:4318` | OTLP; forwards profiles to Pyroscope |
| Toxiproxy      | http://127.0.0.1:8474 (API) | `http://toxiproxy:14040` (to Pyroscope), `:14318` (to the Collector) | Latency and failure injection |

The PHP container gets these addresses as `PYROSCOPE_URL`, `PYROSCOPE_TOXIC_URL`,
`OTEL_EXPORTER_OTLP_ENDPOINT` and `TOXIPROXY_URL`. Ports listen on `127.0.0.1` only.

### Reference application

The stand includes the [Symfony Demo](https://github.com/symfony/demo) blog with PostgreSQL, served
two ways. Both variants are profiled by Tracewick built from the working tree (`make app-build`
picks up changes to `src/`):

| Variant              | URL                     | What it exercises                         |
|----------------------|-------------------------|-------------------------------------------|
| PHP-FPM behind nginx | http://127.0.0.1:8081   | Request-per-process lifecycle             |
| RoadRunner           | http://127.0.0.1:8082   | Long-running workers                      |

```bash
make app-up        # start the stand plus the reference app, load the demo fixtures
make app-smoke     # check that both variants answer
make app-profiles  # stacks, wall/ns units, route labels, no raw URLs in Pyroscope
make stand-down    # stop everything
```

`TracewickSubscriber` (in `docker/reference-app/overlay/src/EventSubscriber/`) wires the library by
hand: it starts a profile on every main request, labels it with the Symfony route (`route`), the
HTTP method (`method`) and the variant (`runtime`: `fpm` or `roadrunner`), and delivers it on
`kernel.terminate`, after the response has gone out.

| Variant    | Sink              | Path to Pyroscope                                                   |
|------------|-------------------|---------------------------------------------------------------------|
| PHP-FPM    | `SpoolSink` only  | Spool volume, then the `app-drain` service running `tracewick-drain` |
| RoadRunner | `PyroscopeSink`   | Straight from the worker, after each response                       |

Do not wire `PyroscopeSink` into PHP-FPM request handlers: even with short timeouts the worker
blocks on the network. Spool locally and let drain (or a future agent) send.

Besides the demo pages (for example `/en/blog/`), `/reference/external` reads from PostgreSQL and
calls an external HTTP service through Toxiproxy, so wall-time profiles show database and network
waits. The demo's code is downloaded at build time; only the files under `docker/reference-app/`
belong to this repository.

Profiles appear in Grafana as the `symfony-demo` service (Drilldown → Profiles, or Explore with
the Pyroscope data source). Group or filter by `route` or `runtime` to compare endpoints and
variants.

### Toxiproxy and chaos tests

[Toxiproxy](https://github.com/Shopify/toxiproxy) is a TCP proxy that can inject network faults on
demand. In the stand it sits between PHP and the backends: `http://toxiproxy:14040` is Pyroscope
and `http://toxiproxy:14318` is the Collector, but with whatever faults a test switches on through
the API at `TOXIPROXY_URL`. Integration chaos tests use it to check that **transports and sinks**
fail within their time budgets and that the circuit breaker opens (see
[ADR 5](docs/adr/0005-fail-open-policy.md)). They do not yet run a host application with
`UnitOfWorkProfiler` under load; that remains a separate gate.

Tests talk to the real backends through the plain URLs and to the faulty ones through the
`toxiproxy` URLs. A test that adds a toxic must remove it when it ends, for example:

```bash
# Add 10 s of latency to every response from Pyroscope, then remove it.
curl -X POST http://127.0.0.1:8474/proxies/pyroscope/toxics \
     -d '{"name":"slow","type":"latency","stream":"downstream","attributes":{"latency":10000}}'
curl -X DELETE http://127.0.0.1:8474/proxies/pyroscope/toxics/slow
```

Proxies are defined in [`docker/toxiproxy/toxiproxy.json`](docker/toxiproxy/toxiproxy.json).

### Updating the stand

Backend and Excimer versions are pinned; Dependabot proposes backend image updates in
`compose.yaml` into `develop`. PHP follows its minor tag (`php:8.5-cli-bookworm` by default), so
rebuilds pick up patch releases. Composer and PIE images also follow their tooling tags.
Excimer is installed with [PIE](https://php.github.io/pie/) (`EXCIMER_PIE_CONSTRAINT` in
`compose.yaml` / `docker/php/Dockerfile`): 1.2.7 for PHP 8.2–8.5 and 1.2.8 for 8.6.
`make alpine-php-build PHP_VERSION=8.6` selects the same released pin. Direct
`docker compose` / `docker build` calls must supply that override themselves; prefer Make.
The blocking `Stand` workflow checks PHP 8.6 on relevant PRs and the full configured PHP matrix
on `main`, `develop` and manual runs. When changing a pin, rebuild before running tests so
an old image containing a dev extension cannot give a misleading green result:

```bash
PHP_VERSION=8.6 EXCIMER_PIE_CONSTRAINT=1.2.8 docker compose build --pull --no-cache php
make stand-test PHP_VERSION=8.6
```

## Rules

- Classify every library type as `@api` or `@internal`. Review public member and named-argument
  compatibility using [the API policy](docs/compatibility.md); test seams are explicitly excluded.
- Before an RC, check the Symfony bridge against the proposed core source with its existing
  unit/functional tests, without adding an Excimer requirement. Record actual pins/results;
  its normal released `^0.2` dependency is not evidence about an unreleased 1.0 candidate.

- **Fail-open.** Library code must never throw into, block, or noticeably slow down the host
  application. Failures are swallowed, counted and reported through diagnostics.
- **Coding style** is [PER-CS 2.0](https://www.php-fig.org/per/coding-style/), enforced by
  PHP-CS-Fixer. Every file declares `strict_types=1`; classes are `final` unless designed for
  extension.
- **Static analysis** runs at PHPStan level `max`. Do not add baseline entries or `@phpstan-ignore`
  without a comment explaining why.
- **Tests** accompany every change. Never skip, disable or delete a test to make CI pass.
  Pull requests must keep line coverage at 90% or more (checked by Codecov) and the mutation
  score indicator (MSI) at 80% or more (checked by Infection).
- **Language.** Code, comments, commit messages, issues and documentation are written in English.

## Branching model

Tracewick follows [git flow](https://nvie.com/posts/a-successful-git-branching-model/):

- `main` holds released code only; every commit on it is a tagged release.
- `develop` is the integration branch. Feature pull requests target `develop`.
- `feature/<short-name>` branches start from `develop` and merge back into it.
- `release/<version>` branches start from `develop`, receive only stabilization fixes, and merge
  into both `main` (tagged) and `develop`.
- `hotfix/<version>` branches start from `main`, fix a released version, and merge into both
  `main` (tagged) and `develop`.

## Commits and pull requests

- Commit messages and PR titles follow [Conventional Commits](https://www.conventionalcommits.org/),
  for example `feat(encoder): add pprof encoder` or `fix(sampler): keep event type on reset`.
- Keep pull requests focused: one logical change per PR.
- Do not edit `CHANGELOG.md`: it is generated from commit messages at release time, so write the
  commit subject for the user who reads the changelog. `feat` lands under Added, `fix` under
  Fixed, `perf`, `deps` and `revert` under Changed; other types are left out.
- Heavy checks (style, analysis, coverage and mutation) run on PHP 8.5. The configured PHP 8.2–8.6
  lowest/highest dependency matrix runs on every PR, `main`, `develop` and nightly.

## Releasing

Releases follow git flow and are automated with
[release-please](https://github.com/googleapis/release-please):

1. Branch `release/<version>` from `develop`, stabilize it, and merge it into `main` with a merge
   commit (not a squash), so that release-please sees every Conventional Commit.
2. The `Release` workflow opens or updates a `chore: release <version>` pull request into `main`
   with the generated changelog. Review it and merge it.
3. Merging it tags `v<version>` and publishes the GitHub Release; Packagist picks up the tag.
4. The workflow opens a pull request merging `main` back into `develop`. Merge it with a merge
   commit.

The signed-asset job builds a package ZIP and package SBOM from the exact tag,
signs their checksums with keyless Cosign, and verifies the downloaded assets
with standard Cosign/SHA-256 tools. Normal Composer/Packagist installation
is unchanged and does not verify Cosign automatically. Existing releases remain
unsigned; first publication through this job must confirm the signing path.
See [verification, SBOM scope and recovery](docs/verify-release.md).

Before 1.0.0, `feat` bumps the minor version and `fix` the patch version. A breaking change
(`feat!:` or a `BREAKING CHANGE:` footer) bumps the minor version until 1.0.0 and the major
version after it.

release-please computes the version from the commits since the last release; the release pull
request shows it in its title. To choose another version, add a `Release-As: <version>` footer to a
commit that lands on `main`. Put it on a parseable Conventional Commit in the release branch;
GitHub's default `Merge pull request #N` subject is not parsed.

### Release candidates

The 1.0 candidate series uses `versioning: prerelease`, `prerelease-type: rc` and
`prerelease: true` in `release-please-config.json`. The first setting controls version bumps;
the last also marks the GitHub Release as a prerelease.

For the first candidate, include this footer on the preparation commit:

```text
chore: prepare 1.0.0-rc.1

Release-As: 1.0.0-rc.1
```

Follow the same two-PR procedure above: the maintainer merges the preparation branch with a
merge commit, then reviews and merges the generated `chore: release 1.0.0-rc.1` PR. The bot
creates `v1.0.0-rc.1`; do not create the tag or edit the generated manifest/changelog manually.
The candidate's README installation command becomes usable after publication to Packagist.

For later candidates, keep prerelease mode and update the documented candidate version;
release-please increments the RC suffix for fixes to this series. To select a particular
candidate explicitly, add a new `Release-As` footer. For the final release, switch `versioning`
to `default`, set `prerelease: false`, remove `prerelease-type`, and use `Release-As: 1.0.0` on
a Conventional Commit. Review the generated version and GitHub prerelease status before merging.

### Release automation setup (maintainers)

Tags `v*` are protected by a ruleset, so the workflow acts as a dedicated GitHub App that is on the
ruleset's bypass list. Pull requests opened by the App also trigger CI, which pull requests opened
with `GITHUB_TOKEN` do not.

1. Create a GitHub App owned by the `tracewick` organization (Settings → Developer settings →
   GitHub Apps), for example `tracewick-release`: no webhook; repository permissions Contents and
   Pull requests set to Read and write, Metadata Read-only. Install it on `tracewick/tracewick`.
2. In the repository settings, add the App ID as the Actions variable `RELEASE_APP_ID` and a
   generated private key as the Actions secret `RELEASE_APP_PRIVATE_KEY`.
3. Add the App to the bypass list of the tag ruleset (and of branch rulesets on `main` and
   `develop`, if the release pull requests must not wait for required reviews).

Until the variable is set, the workflow uses `GITHUB_TOKEN`, which needs "Allow GitHub Actions to
create and approve pull requests" enabled and cannot bypass rulesets.

## License

By contributing, you agree that your contributions are licensed under the
[Apache License 2.0](LICENSE).
