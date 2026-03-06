# ClearScore Kubernetes SRE POC

A focused POC for the Scrumconnect Senior Site Reliability Engineer role (Greenhouse ClearScore), demonstrating:
- CI/CD blueprint coverage for GitHub Actions, Jenkins, and ArgoCD-aligned delivery workflows
- Terraform-driven platform baseline for Kubernetes/Cloud Run style deployment
- Observability profile checks for Prometheus, Grafana, and CloudWatch
- Authentication policy validation for OAuth/SAML readiness

## Features
- **Pipeline matrix engine**: Emits a normalized stage plan across 3 CI systems.
- **Infrastructure profile**: Produces a Terraform-first AWS EKS deployment profile.
- **Security/auth policy validator**: Verifies OAuth/SAML and mandatory controls.
- **Observability validator**: Checks required metrics/logs/traces/alerts coverage.
- **CLI demo**: One command to generate and validate an example platform profile.

## Quick Start
```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
pytest -q
python -m src.main --demo
```

## Project Layout
```text
clearscore-k8s-sre-platform-poc/
  README.md
  requirements.txt
  src/
    main.py
    pipeline_blueprint.py
    platform_profile.py
    policy_validator.py
  tests/
    test_pipeline_blueprint.py
    test_policy_validator.py
```

## Why this aligns to the JD
- Maps to **AWS + Kubernetes reliability engineering** requirement.
- Encodes **Terraform + Kubernetes/Cloud Run** platform concerns.
- Verifies **OAuth/SAML** policy presence.
- Ensures **Cloud Monitoring/Logging observability readiness** before release.

## License
POC for job application/demo use.

