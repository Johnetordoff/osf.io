# AGENTS.md — OSF server fork

## First read

- [README.md](README.md) for fork context and repository map.
- [README-docker-compose.md](README-docker-compose.md) for the branch's development stack and ARM64 limitations.
- [CONTRIBUTING.md](CONTRIBUTING.md) for upstream contribution and responsible reporting conventions.
- [LICENSE](LICENSE) and [NOTICE](NOTICE): retain attribution.

## Repository map

- `osf/`: Django core, models and application logic; `osf_tests/`: corresponding tests.
- `api/` and `api_tests/`: API implementation and regression tests.
- `website/`, `addons/`, `admin/`, `admin_tests/`: web, provider integrations, administrative functionality and tests.
- `tasks/`, `scripts/`, `notifications/`: supporting workflows.
- `Dockerfile`, `docker-compose.yml`, `pyproject.toml`, `poetry.lock`, `package.json`, `yarn.lock`: runtime/build inputs. `pytest.ini` and `conftest.py`: tests.

## Development and verification

Work on an isolated branch from this fork's designated base. Check upstream differences before proposing changes. Do not assume upstream release badges describe this checkout.

Follow the Docker guide with disposable local services and synthetic data. Inspect configuration before running privileged host setup, migrations, or commands that remove files. Never point tests at production, use real user credentials, or deploy services on the maintainer's behalf without authorization.

Use the test targets and service configuration in [the CI workflow](.github/workflows/test-build.yml) and [pytest.ini](pytest.ini) rather than inventing a green test claim. Start with focused tests in the corresponding test area. Record exact commands, observed results, commit and unsupported services. On ARM64, follow the documented service compatibility caveats.

## Changes and handoff

Keep fork-specific modifications narrow and documented. Preserve upstream notices, avoid unrelated dependency churn, and never modify public records as a test. Do not present this fork as the official OSF service. Independent research clients live in [OSF Open](https://github.com/Johnetordoff/osf-open), not here. Include reproduction steps, changed files, evidence, and known limitations in each handoff.
