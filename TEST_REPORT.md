# Test report (30 December 2026)
NOT RUN means the check was not executed, so it is neither passed nor failed. The package registries were unreachable, and FastAPI, SQLAlchemy, Docker and PostgreSQL were not installed.

| Test | Status |
|---|---|
| Backend startup | NOT RUN |
| API testing | NOT RUN |
| Admin login | NOT RUN |
| Database connection | NOT RUN |
| CRUD operations | NOT RUN |
| ML prediction (model function only, not the API) | PASSED |
| Frontend production build | NOT RUN |
| Mobile responsiveness | NOT RUN |
| Docker build | NOT RUN |
| Docker startup | NOT RUN |
| Render configuration (YAML syntax only checked; not validated by Render) | NOT RUN |

Also passed: Python and JSX syntax, package.json, render.yaml and test workflow YAML syntax. ML used the installed scikit-learn, not the pinned 1.6.0.

Fixed after code review (not runtime tested): attendance and marks ordering; stale data when switching students quickly; ADMIN_PASSWORD length is now enforced.

`.github/workflows/test.yml` runs the remaining checks except Render itself.

## Second run (final ZIP)
Extracted the v2 ZIP and retried both installs: pip and npm failed because the package registries could not be reached. Docker and PostgreSQL are not installed. The statuses above are unchanged.

Passed in this run: ML train/test split (675/225), confusion matrix total, better F1 than baseline, reproducible metrics, save and load, one prediction per category; Python and JSX syntax; render.yaml keys and health path; workflow YAML.
