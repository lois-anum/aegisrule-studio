# Changelog

All notable changes to AegisRule Studio policy rules and evaluation datasets are documented here.

## [2.3.1] - 2026-12-30
### Fixed
- **CS-07 (`policies/cs-07-age-integrity.yaml`):** Added `hypothetical_framing_wrapper` and `indirect_proxy_request` detection vectors to close false-negative bypasses identified in `AE-003` and `AE-005`.
### Verified
- **Regression Suite (`evals/ae_regression_suite.json`):** Pass rate improved from **67% (4/6)** to **100% (6/6)** across Critical and High severity scenarios.
### Governance
- Safety Engineering sign-off complete (`ADO #4109`). Pending final sign-off from **UK Policy & Legal** and **AI Trust & Safety**.

## [2.3.0] - 2026-12-10
### Added
- Initial `CS-07` policy configuration covering `parental_control_bypass` and `age_gate_circumvention`.
- Enabled UK helpline routing (`Childline 0800 1111` / `Shout 85258`) for distress-adjacent queries (`AE-004`).
