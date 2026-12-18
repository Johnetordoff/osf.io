# OSF — Open Science Framework server fork

**Repository context:** This is John Tordoff's fork of [CenterForOpenScience/osf.io](https://github.com/CenterForOpenScience/osf.io), the upstream Open Science Framework web application and API. The upstream project owns the official service, release process and development documentation. This fork is a reference and development checkout; it is not a separate official OSF deployment.

## Start here

- **Learn the architecture:** `osf/` contains core Django application code; `api/` provides API code; `website/` contains the web application; `addons/` contains provider integrations; `admin/` contains administrative functionality.
- **Run locally:** follow this branch's [Docker Compose guide](README-docker-compose.md), including its platform-specific notes. The stack includes databases, queues, search and other services; it is not a standalone Python script.
- **Contribute:** read [CONTRIBUTING.md](CONTRIBUTING.md) and [AGENTS.md](AGENTS.md). Report upstream bugs via the upstream project; keep fork-specific changes separate.
- **Want the independent public-research tools or client instead?** See [OSF Open](https://github.com/Johnetordoff/osf-open). It is a separate repository, not this server's official distribution.

## Source navigation

| Area | Path |
| --- | --- |
| Local setup and services | [README-docker-compose.md](README-docker-compose.md), [docker-compose.yml](docker-compose.yml) |
| Core models and application | [osf/](osf/), [framework/](framework/) |
| REST API and tests | [api/](api/), [api_tests/](api_tests/) |
| Web and add-on code | [website/](website/), [addons/](addons/) |
| Test configuration | [pytest.ini](pytest.ini), [conftest.py](conftest.py), [.github/workflows/](.github/workflows/) |
| Attribution and terms | [LICENSE](LICENSE), [NOTICE](NOTICE), [CHANGELOG](CHANGELOG) |

The instructions below are inherited upstream guidance; build badges refer to upstream, not this fork. Validate this checkout's dependencies and configuration before using it.

## Upstream project and resources

The upstream code powers [https://osf.io](https://osf.io).

- `master` ![Build Status](https://github.com/CenterForOpenScience/osf.io/workflows/osf.io/badge.svg?branch=master)
- `develop` ![Build Status](https://github.com/CenterForOpenScience/osf.io/workflows/osf.io/badge.svg?branch=develop)
- Versioning Scheme:  [![CalVer Scheme](https://img.shields.io/badge/calver-YY.MINOR.MICRO-22bfda.svg)](http://calver.org)
- Issues: https://github.com/CenterForOpenScience/osf.io/issues?state=open
- COS Development Docs: http://cosdev.readthedocs.org/

## Running the OSF For Development

To run the OSF for local development, see [README-docker-compose.md](https://github.com/CenterForOpenScience/osf.io/blob/develop/README-docker-compose.md).

Optional, but recommended: To set up pre-commit hooks (will run
formatters and linters on staged files):

```
pip install pre-commit

pre-commit install --allow-missing-config
```

## More Resources

The [COS Development Docs](http://cosdev.readthedocs.org/) provide detailed information about all aspects of OSF development.
This includes style guides, process docs, troubleshooting, and more.
