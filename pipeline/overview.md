# Pipeline Overview

Comerzio-Sentry executes an 8-phase pipeline. Each phase produces deliverables consumed by downstream phases. Phase 0 (Internet Research) is the critical innovation that prevents the training-data-as-truth failure mode.

## Phase Diagram

```
Phase 0: Internet Research (MANDATORY)
    │ ecosystem_baseline.json
    ▼
Phase 1: Pre-Reconnaissance (Code Analysis)
    │ code_inventory.json, tech_stack.md
    ▼
Phase 2: Reconnaissance (Web/Surface Analysis)
    │ recon_report.md, attack_surface.json
    ▼
Phase 3: Vulnerability Analysis (5 parallel agents)
    │ ├── injection_findings.json
    │ ├── xss_findings.json
    │ ├── auth_findings.json
    │ ├── ssrf_findings.json
    │ └── authz_findings.json
    ▼
Phase 4: Exploitation (5 parallel agents, one per vuln domain)
    │ exploit_results.json (per domain)
    ▼
Phase 5: Extended Analysis (6 parallel agents)
    │ ├── performance.md
    │ ├── accessibility.md
    │ ├── devops.md
    │ ├── tech_debt.md
    │ ├── legal_compliance.md
    │ └── testing_coverage.md
    ▼
Phase 6: Cross-Validation (MANDATORY)
    │ validation_report.json, drift_log.json
    ▼
Phase 7: Final Report
    │ AUDIT_REPORT.md
    ▼
    Done
```

## Phase Dependencies

| Phase | Requires | Produces |
|-------|----------|----------|
| 0 — Research | Target URL/repo | `ecosystem_baseline.json` |
| 1 — Pre-Recon | Phase 0 output, target source code | `code_inventory.json`, `tech_stack.md` |
| 2 — Recon | Phase 0+1 outputs, target URL | `recon_report.md`, `attack_surface.json` |
| 3 — Vuln Analysis | Phase 0+1+2 outputs | 5× `*_findings.json` |
| 4 — Exploitation | Phase 3 findings | 5× `exploit_results.json` |
| 5 — Extended | Phase 0+1 outputs | 6× analysis reports |
| 6 — Validation | ALL prior outputs | `validation_report.json`, `drift_log.json` |
| 7 — Report | ALL prior outputs | `AUDIT_REPORT.md` |

## Agent Count

| Phase | Agents | Parallelism |
|-------|--------|-------------|
| 0 | 1 (Research Agent) | Sequential |
| 1 | 1 (Pre-Recon Agent) | Sequential |
| 2 | 1 (Recon Agent) | Sequential |
| 3 | 5 (one per vuln domain) | Parallel |
| 4 | 5 (one per vuln domain) | Parallel |
| 5 | 6 (one per extended domain) | Parallel |
| 6 | 1 (Cross-Validator) | Sequential |
| 7 | 1 (Report Writer) | Sequential |
| Watcher | 1 (runs continuously) | Background |
| **Total** | **22 agents** | |

## Execution Instructions (Agent-Agnostic)

### For VS Code Copilot (Claude Opus / Sonnet)
```
1. Read POLICY.md — this is binding for the entire session
2. Read pipeline/phase-0-research.md → execute → save deliverables
3. Read pipeline/phase-1-prerecon.md → execute → save deliverables
4. Read pipeline/phase-2-recon.md → execute → save deliverables
5. Spawn 5 sub-agents with prompts/core/vuln-*.md → execute in parallel
6. Spawn 5 sub-agents with prompts/core/exploit-*.md → execute in parallel
7. Spawn 6 sub-agents with prompts/extended/*.md → execute in parallel
8. Read pipeline/phase-6-validation.md → execute → save deliverables
9. Read pipeline/phase-7-report.md → execute → produce final report
```

### For OpenAI Codex
```
1. Read POLICY.md
2. Execute phases sequentially (Codex may not support sub-agent spawning)
3. For each phase, read the corresponding pipeline/*.md file
4. Follow [CODEX-NOTE] annotations in prompts for Codex-specific adjustments
```

### For Any Other Agent
```
1. Read POLICY.md
2. Read this file (pipeline/overview.md) for execution order
3. Execute phases in order, spawning sub-agents where your platform supports it
4. If sub-agent spawning is unavailable, execute each agent's prompt sequentially
5. Save all deliverables to <target>/deliverables/
```

## Watcher Integration

The Watcher Agent runs alongside all phases (see watcher/protocol.md). After each phase completes:
1. Watcher reviews all new deliverables
2. Watcher checks for POLICY.md compliance
3. Watcher flags issues with `[WATCHER-FLAG]` tags
4. Flagged issues must be resolved before next phase starts

## Deliverables Directory Structure

```
<target>/deliverables/
├── phase-0/
│   ├── ecosystem_baseline.json
│   └── version_matrix.md
├── phase-1/
│   ├── code_inventory.json
│   └── tech_stack.md
├── phase-2/
│   ├── recon_report.md
│   └── attack_surface.json
├── phase-3/
│   ├── injection_findings.json
│   ├── xss_findings.json
│   ├── auth_findings.json
│   ├── ssrf_findings.json
│   └── authz_findings.json
├── phase-4/
│   ├── injection_exploits.json
│   ├── xss_exploits.json
│   ├── auth_exploits.json
│   ├── ssrf_exploits.json
│   └── authz_exploits.json
├── phase-5/
│   ├── performance.md
│   ├── accessibility.md
│   ├── devops.md
│   ├── tech_debt.md
│   ├── legal_compliance.md
│   └── testing_coverage.md
├── phase-6/
│   ├── validation_report.json
│   └── drift_log.json
├── watcher/
│   └── compliance_log.json
└── AUDIT_REPORT.md
```
