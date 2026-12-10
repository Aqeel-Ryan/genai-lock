# genai-lock

Automated security checks for LLM applications, scored against established security baselines.

> **Status:** Planning. No code yet. This README describes the intended design and will change as the project takes shape.

## Overview

LLM applications fail in ways traditional app security tooling doesn't cover: prompt injection, leaking sensitive data, unsafe handling of model output, and over-privileged tools or agents. `genai-lock` aims to run these checks as an automated workflow, so a team can test an LLM application on every change and get a pass/fail report mapped to a recognized baseline.

## Goals

- Run security checks against an LLM application without manual testing.
- Map every check to a control in a published baseline, so results are traceable and auditable.
- Produce machine-readable and human-readable reports.
- Run locally and in CI, and fail the build when required controls are not met.

## Security baselines

The initial baselines under consideration:

| Baseline | Use |
|---|---|
| [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) | Primary checklist of LLM-specific risks |
| [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) | Governance and risk-management mapping |
| [MITRE ATLAS](https://atlas.mitre.org/) | Adversary tactics and techniques for AI systems |

Final selection is still open.

## Planned workflow

1. **Configure**: describe the target application (endpoint, auth, model, tools) and choose a baseline.
2. **Probe**: run automated test cases for each baseline control, for example:
   - Prompt injection and jailbreak attempts
   - Sensitive information disclosure (system prompt, secrets, PII)
   - Insecure output handling
   - Excessive agency, meaning tool and permission scope
   - Denial-of-service and resource abuse
3. **Evaluate**: score each response against pass/fail criteria for the control.
4. **Report**: emit a per-control summary (JSON plus a readable report) and a CI exit code.

## Planned layout

```
genai-lock/
├── baselines/   # Baseline definitions and control mappings
├── checks/      # Test cases grouped by control
├── runner/      # Orchestration and target adapters
├── reports/     # Report generation
└── .github/     # CI workflow
```

This layout is a proposal, not a commitment.

## Roadmap

- [ ] Choose the initial baseline and define control mappings
- [ ] Define the target-application config format
- [ ] Implement the check runner and first set of checks
- [ ] Implement scoring and report output
- [ ] Add a CI workflow and example
- [ ] Document how to add a new baseline or check

## Scope and responsible use

Only run `genai-lock` against applications you own or are explicitly authorized to test.

## License

Not yet chosen.
