# AI Governance

This repository is an **AI system operated within the scope of an AI Management System
(AIMS)** aligned with **ISO/IEC 42001**. This document is the system-side link back to that
management system: it identifies the system, names the governing AIMS, and points to where
the supporting evidence lives in this repository.

For **security vulnerability reporting**, see [`SECURITY.md`](SECURITY.md) — that process is
separate from AI governance and is not duplicated here.

## Governing management system

- **AIMS:** `Obsidian757/ai-governance-framework` (ISO/IEC 42001-aligned)
- **Relationship:** this repository is listed as a *system in scope* in the AIMS "systems in
  scope" register. This document is the corresponding back-link.
- **Change to scope:** material changes to this system's purpose, data, or risk profile
  should be reflected in the AIMS register entry.

## System identification

| Field | Value |
|---|---|
| System name | NVIDIA RAG Blueprint (fork) |
| Purpose | Retrieval-Augmented Generation pipeline — answers queries grounded in ingested documents |
| System owner | `TODO: confirm owner / accountable role` |
| Lifecycle stage | `TODO: confirm (e.g., development / pilot / production)` |
| Risk classification | `TODO: confirm against the AIMS risk methodology` |

## Applicable controls → evidence in this repository

Control IDs are left as `TODO` until mapped onto the AIMS Statement of Applicability; the
evidence links below are concrete and maintained in this repo.

| Governance area | Evidence in this repository | AIMS control |
|---|---|---|
| Guardrails / safe & responsible use | [`deploy/compose/docker-compose-nemo-guardrails.yaml`](deploy/compose/docker-compose-nemo-guardrails.yaml) | `TODO` |
| Monitoring, logging & transparency | [`deploy/compose/observability.yaml`](deploy/compose/observability.yaml), [`src/nvidia_rag/utils/observability/`](src/nvidia_rag/utils/observability/) | `TODO` |
| System testing & lifecycle | [`.github/workflows/ci-pipeline.yml`](.github/workflows/ci-pipeline.yml), [`tests/`](tests/) | `TODO` |
| Change control & accountability | [`CONTRIBUTING.md`](CONTRIBUTING.md) (DCO sign-off + GPG signing), branch protection on `develop` | `TODO` |
| Vulnerability management | [`SECURITY.md`](SECURITY.md) | `TODO` |
| Governance of AI-assisted development | [`.github/copilot-instructions.md`](.github/copilot-instructions.md) | `TODO` |

## Notes

- This file records **which** management system governs this system and **where** the
  evidence is; the AIMS repository remains the source of truth for policy, roles, the risk
  register, and the Statement of Applicability.
- Keep controls product-agnostic in the AIMS; this system is one example in scope, not the
  definition of scope.
