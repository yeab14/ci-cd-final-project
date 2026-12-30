# CI/CD Tools and Practices Final Project

**Project name:** `ci-cd-final-project`

A CI/CD pipeline for the Hit Counter Service, a small Flask REST API. This is the final project for the IBM Coursera course **Continuous Integration and Continuous Delivery (CI/CD)**, built from the Skills Network template.

## What it does

| Stage | Tool | File |
|---|---|---|
| Continuous integration | GitHub Actions: flake8 lint, nose unit tests | [`.github/workflows/workflow.yml`](.github/workflows/workflow.yml) |
| Pipeline tasks | Tekton: `cleanup` and `nose` | [`.tekton/tasks.yml`](.tekton/tasks.yml) |
| Continuous delivery | OpenShift Pipelines: cleanup, clone, lint, test, build, deploy | [`.tekton/pipeline.yml`](.tekton/pipeline.yml) |
| Shared storage | PersistentVolumeClaim | [`.tekton/pvc.yml`](.tekton/pvc.yml) |

## Run locally

Requires Python 3.9.

```bash
pip install -r requirements.txt
flake8 service tests --max-complexity=10 --max-line-length=127
nosetests -v --with-spec --spec-color
gunicorn service:app --bind 0.0.0.0:8000
```

## API

| Method | Path | Description |
|---|---|---|
| GET | `/health` | Health check |
| GET | `/` | Service information |
| GET | `/counters` | List counters |
| POST | `/counters/<name>` | Create a counter |
| GET | `/counters/<name>` | Read a counter |
| PUT | `/counters/<name>` | Increment a counter |
| DELETE | `/counters/<name>` | Delete a counter |

## License

Licensed under the Apache License. See [LICENSE](LICENSE).
