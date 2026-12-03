# Repository Agent Ledger — `ANOMALY-DETECTION`

> Single-file repository ledger for AI agents and developers connected via GitHub.

## 1. Repository & Contact Metadata
- **Repository Name:** `ANOMALY-DETECTION`
- **GitHub URL:** https://github.com/ayushkushwaha020/ANOMALY-DETECTION
- **Default Branch:** `main`
- **Visibility:** Public
- **Primary Language:** Python
- **Description:** No repository description set on GitHub.
- **GitHub Created At:** `2026-09-28T10:22:10Z`
- **Last Pushed At:** `2026-10-20T19:09:32Z`

### Maintainer & Contributor Contacts
- `Ayush kushwaha <ayushkush880@gmail.com>`

## 2. Creation Details & Commit History
- **Total Commits (on `main` prior to ledger commit):** `27`
- **Initial Commit:** `04c7235` on `2026-09-28 15:59:21 +0530` by `Ayush kushwaha <ayushkush880@gmail.com>` — *Add ALGOMIND anomaly detection app*

### Commit Log
  1. `04c7235` | `2026-09-28 15:59:21 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Add ALGOMIND anomaly detection app
  2. `4df4d6b` | `2026-09-28 15:59:28 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Add Python dependencies
  3. `a2a8f67` | `2026-09-28 15:59:31 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Add project documentation
  4. `09fb6b3` | `2026-09-28 15:59:34 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Add sample burn-in data
  5. `c0fe7d2` | `2026-09-28 16:19:13 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Update team name to CODE.KAISEN
  6. `a93977a` | `2026-09-28 16:19:15 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Update team name to CODE.KAISEN
  7. `e8c7ec8` | `2026-09-28 16:20:40 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Stabilize deployment dependencies
  8. `ca276e3` | `2026-10-03 22:21:07 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | docs: add working project links
  9. `24bdf68` | `2026-10-03 22:33:03 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | fix: use Python 3.14 compatible dependency versions
  10. `ec2c0ea` | `2026-10-03 23:29:47 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | docs: improve SIH details and project documentation
  11. `275a15a` | `2026-10-03 23:36:47 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | docs: add architecture and portfolio presentation details
  12. `9121aff` | `2026-10-21 00:26:02 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Add validated anomaly scoring engine
  13. `e5874dd` | `2026-10-21 00:26:23 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Harden dashboard validation and screening workflow
  14. `f4b5e86` | `2026-10-21 00:26:34 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Fix schema column selection
  15. `57283c5` | `2026-10-21 00:26:38 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Add anomaly engine regression tests
  16. `09c12e2` | `2026-10-21 00:26:57 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Add production-readiness support files
  17. `39258c5` | `2026-10-21 00:27:00 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Add production-readiness support files
  18. `3a0ff86` | `2026-10-21 00:27:02 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Add production-readiness support files
  19. `cf9a960` | `2026-10-21 00:27:05 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Add production-readiness support files
  20. `1b47721` | `2026-10-21 00:27:07 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Add production-readiness support files
  21. `59e48ad` | `2026-10-21 00:27:10 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Add production-readiness support files
  22. `5d6f560` | `2026-10-21 00:27:12 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Add production-readiness support files
  23. `d8b9cf7` | `2026-10-21 00:27:31 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Document hardened workflow and deployment limitations
  24. `528c54b` | `2026-10-21 00:28:04 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Expose feature-level anomaly score contributions
  25. `6cdcac0` | `2026-10-21 00:28:07 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Add score explanations and safer error messaging
  26. `f393ef1` | `2026-10-21 00:38:55 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Harden CODE.KAISEN anomaly screening
  27. `099dcd9` | `2026-10-21 00:39:31 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | Add Streamlit dashboard smoke test to CI

## 3. Commands & Scripts
```bash
pip install -r requirements.txt
streamlit run app.py
```

## 4. Repository Structure
- **Top-Level Entries:** `.github/`, `.streamlit/`, `tests/`, `.dockerignore`, `.gitignore`, `anomaly_engine.py`, `app.py`, `Dockerfile`, `MODEL_CARD.md`, `README.md`, `requirements-dev.txt`, `requirements.txt`, `sample_burnin_data.csv`
- `.github/`: `workflows/`
- `.streamlit/`: `config.toml`
- `tests/`: `test_anomaly_engine.py`, `test_app_smoke.py`

## 5. Architecture, Deployment & SEO Notes
- `requirements.txt` packages: `streamlit==1.64.0`, `pandas==2.3.3`, `numpy==2.3.4`
- Contains `Dockerfile` for containerized builds/deployment.

## 6. README Excerpt
```markdown
# CODE.KAISEN — Component Burn-in Anomaly Screening

An explainable screening-support prototype for **SIH Problem Statement 26170: AI Driven Anomaly Detection in Component Burn-In and Screening**.

## Links

- **Primary demo (Render):** https://anomaly-detection-xxmd.onrender.com/
- **Backup demo (Streamlit Community Cloud):** https://code-kaisen-anamoly-detection.streamlit.app/
- **Source code:** https://github.com/ayushkushwaha020/ANOMALY-DETECTION

Free hosting may sleep or cold-start after inactivity. The public demo has no user authentication; **use synthetic data only and do not upload confidential, customer, or production test data**.

## Current capabilities

- Deterministic synthetic demo dataset and CSV upload.
- Schema and numeric validation; rejects missing/non-finite values, duplicate component/time pairs, empty IDs and insufficient per-component readings.
- Sampling-gap and constant-channel warnings to help identify data-quality problems.
- Per-component trend, spread, peak-to-peak, change and maximum rate features.
- Robust, dataset-relative anomaly screening with configurable percentile cutoff.
- Optional user-supplied lower/upper engineering limits, kept separate from relative statistical flags. Only use limits approved for the specific component and test profile.
- Separate parameter charts with physical units, a review queue, top feature-contribution explanations and CSV exports.
- Reproducibility metadata JSON containing app/engine version, UTC timestamp, input SHA-256 fingerprint, row/component counts and screening settings.
- Regression tests, GitHub Actions CI, Docker support and a model/method card.

## Architecture
```
