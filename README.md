# AegisRule Studio — Child Safety Policy Implementation Workbench

**Live Demo:** `https://lois-anum.github.io/aegisrule-studio/`

AegisRule Studio is a lightweight, zero-dependency HTML/CSS/JS workbench demonstrating an end-to-end **AI Trust & Safety Policy Implementation** workflow—aligned with the **UK Online Safety Act (Ofcom)** focus on minor protection and age-assurance integrity.

## Project Highlights
1. **Policy Config (YAML / JSON):** Translates approved policy `CS-07` (*Age-Gate Bypass & Unmoderated Risk Exposure*) into structured, machine-readable rules with UK helpline routing.
2. **Safety Eval Suite:** A 6-case regression runner with severity filtering (`All` / `Critical` / `High`). Demonstrates diagnosing two adversarial bypasses (`AE-003` and `AE-005`), patching the config from `v2.3.0` to `v2.3.1`, and verifying a **100% compliance rate**.
3. **Approvals & Diff Log:** Tracks cross-functional sign-offs across **Safety Engineering**, **UK Policy & Legal**, and **AI Trust & Safety**, paired with a Git-style config diff (`ADO #4109`).

## Repository Structure
```text
aegisrule-studio/
├── index.html                      # Interactive workbench UI
├── policies/
│   ├── cs-07-age-integrity.yaml    # Primary policy config (YAML)
│   └── cs-07-age-integrity.json    # Mirror policy config (JSON)
├── evals/
│   └── ae_regression_suite.json    # 6-scenario red-team test suite
├── CHANGELOG.md                    # Semantic versioned policy updates
└── README.md
