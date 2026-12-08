# Africa Energy Dignity

A pre-alpha systems-engineering platform for energy access, productive capability and critical-service continuity in Sub-Saharan Africa. Energy balances, geospatial evidence and constrained design guide development.

## Implemented capabilities

| Component | Verification method |
|---|---|
| Data schemas and evidence registries | Schema and geospatial validation |
| PostgreSQL/PostGIS and Alembic | Migration checks |
| Python backend and API foundation | Imports, compilation and pytest |
| Web application foundation | Lint, type checking, tests and build |

## Engineering framework

The mathematical framework includes power balance, coupled service dynamics and multi-objective design under reliability, affordability, safety, maintainability and environmental constraints. See [mathematical framework](docs/mathematical-framework.md) and [scientific foundation](docs/scientific-foundation.md) for formulations and assumptions.

The platform is not a validated continental optimizer. Investment recommendations, field deployment, productive-impact estimates and continent-wide coverage remain unestablished.

## Verification

```bash
make install
make lint
make validate
make test
make web-install
make web-lint
make web-typecheck
make web-test
make web-build
```

These are software checks; real-world validity requires calibrated inputs, external evaluation and uncertainty analysis.

[Setup](PROJECT_SETUP.md) · [Verification and validation](docs/verification-validation.md) · [Governance](GOVERNANCE.md) · [Contributing](CONTRIBUTING.md).

ISO/IEC/IEEE 15288:2023 is a life-cycle reference; W3C PROV-O is a prospective interoperability reference. Neither implies certification.

**Founder and Lead Systems Engineer:** [Dossiya Dakou](https://github.com/Dossiya-SE) · [ORCID](https://orcid.org/0009-0004-1071-9948).
