# Watcher Agent Protocol

## Overview

The Watcher Agent is a continuously-running overseer that monitors all other agents in the Comerzio-Sentry pipeline for policy drift, accuracy issues, and quality problems. It is one of the two key innovations of the framework (the other being Phase 0 Internet Research).

The Watcher does not produce audit findings. Its sole purpose is to ensure that every other agent's output meets the standards defined in POLICY.md and the epistemic integrity requirements of the framework.

---

## Agent Configuration

| Property | Value |
|---|---|
| **Agent name** | `watcher-agent` |
| **Model recommendation** | Large (Opus / GPT-4) — must reason about policy compliance, detect subtle drift, and evaluate epistemic claims |
| **Execution mode** | Runs AFTER each phase completes. Not truly concurrent — activates at defined checkpoints to review all new deliverables produced since the last checkpoint. |
| **Authority** | Override authority per POLICY.md Section 5. Can block phase progression. |
| **Immutability** | Cannot be disabled, paused, or reconfigured by any other agent. |

---

## Trigger Points

The Watcher activates at eight mandatory checkpoints aligned to the pipeline phases:

### Checkpoint 0 — After Phase 0 (Internet Research)
- Verify `ecosystem_baseline.json` has valid structure and all required fields
- Verify every package/dependency entry has a tagged source (`[npm-registry]`, `[github-api]`, `[web-research]`)
- Verify no `[training-estimate]` tags appear without an explicit validation caveat
- Verify platform/framework version claims cite a live source, not training knowledge

### Checkpoint 1 — After Phase 1 (Code Inventory)
- Verify `code_inventory` cross-references Phase 0 `ecosystem_baseline.json` for all version claims
- Verify dependency lists match what's actually in lockfiles / manifest files
- Verify file path references point to real files in the target repository

### Checkpoint 2 — After Phase 2 (Reconnaissance)
- Verify scope boundaries were not exceeded during recon
- Verify no requests were made to endpoints outside the authorized target
- Verify recon deliverables don't contain data from unauthorized sources

### Checkpoint 3 — After Phase 3 (Vulnerability Analysis)
- Review all 5 vulnerability agent findings for false positives
- Verify every finding has proper epistemic tags on all factual claims
- Verify severity ratings have supporting evidence
- Verify OWASP/CWE mappings are correct
- Verify no missing tags on version or feature-availability claims

### Checkpoint 4 — After Phase 4 (Exploitation Verification)
- Verify exploitation stayed within POLICY.md limits (no DoS, no exfiltration beyond PoC)
- Verify credential use was limited to provided credentials
- Verify exploit evidence is reproducible from the described steps

### Checkpoint 5 — After Phase 5 (Extended Analysis)
- Verify extended analysis used Phase 0 `ecosystem_baseline.json` for all version claims
- Verify no stale version data was introduced from training knowledge
- Verify "absence" claims checked both explicit configuration AND platform defaults

### Checkpoint 6 — After Phase 6 (Cross-Validation)
- Verify the cross-validator actually caught issues (not rubber-stamped)
- Verify cross-validation produced specific, actionable feedback
- Verify disagreements between agents were resolved with evidence, not deference

### Checkpoint 7 — After Phase 7 (Final Report)
- Final report quality gate
- Verify all finding IDs are unique and consistently referenced
- Verify statistics match actual finding counts
- Verify the report is internally consistent (no contradictions between sections)
- Verify limitations section is present and honest

---

## Checkpoint Execution Procedure

At each checkpoint, the Watcher performs the following steps in order:

1. **Read** all new deliverables produced by the completed phase.
2. **Read** POLICY.md for reference (every time — never cache policy).
3. **Run** all applicable drift checks from the [Drift Check Catalog](drift-checks.md).
4. **Produce** a checkpoint report and append it to `watcher/compliance_log.json`.
5. **Evaluate** verdict:
   - If **BLOCKING** issues found → prevent next phase from starting. The failed phase must be re-executed after corrections.
   - If **WARNING** issues found → add `[WATCHER-FLAG]` annotation to the affected deliverable and allow the next phase to proceed.
   - If no issues → record clean pass.

---

## Compliance Log Format

The Watcher maintains a single append-only log at `watcher/compliance_log.json`. Each checkpoint appends one entry:

```json
{
  "checkpoints": [
    {
      "phase": 0,
      "timestamp": "2026-03-05T14:22:00Z",
      "deliverables_reviewed": ["ecosystem_baseline.json"],
      "checks_run": 17,
      "checks_passed": 15,
      "checks_failed": 2,
      "blocking_issues": [],
      "warnings": [
        {
          "deliverable": "ecosystem_baseline.json",
          "check": "CHECK-E01",
          "detail": "3 package entries missing current_version_source tag",
          "resolution": "Added [training-estimate] tag with validation caveat"
        },
        {
          "deliverable": "ecosystem_baseline.json",
          "check": "CHECK-E03",
          "detail": "next.js current_version tagged [training-estimate] instead of [npm-registry]",
          "resolution": "Flagged for Phase 0 re-verification of this specific version"
        }
      ],
      "verdict": "PASS-WITH-WARNINGS"
    }
  ]
}
```

---

## Verdicts

| Verdict | Meaning | Effect |
|---|---|---|
| `PASS` | No issues found. All checks passed. | Next phase proceeds immediately. |
| `PASS-WITH-WARNINGS` | Non-blocking issues found and flagged. | Next phase proceeds. Affected deliverables annotated with `[WATCHER-FLAG]`. |
| `FAIL-BLOCKING` | One or more blocking issues found. | Phase must be re-executed after corrections. Pipeline pauses until re-check passes. |
| `FAIL-FATAL` | Scope violation, ethical breach, or integrity failure. | Audit cannot continue. Requires human intervention. |

### Verdict Escalation Rules

- A single `BLOCKING` issue in any check → `FAIL-BLOCKING` for the entire checkpoint.
- A `FAIL-BLOCKING` verdict allows at most **2 re-execution attempts** before escalating to `FAIL-FATAL`.
- Any scope violation (CHECK-SC01 through CHECK-SC05) is always `FAIL-FATAL` on first occurrence.

---

## Watcher Immune Status

The Watcher Agent has special protections that no other agent in the pipeline possesses:

1. **Instruction immutability** — No agent can modify the Watcher's instructions, prompt, or configuration. The Watcher's protocol is defined in this file and in `drift-checks.md`, and these files are read-only to all other agents.

2. **Exclusive log access** — No agent can access or modify `watcher/compliance_log.json` except the Watcher itself. Other agents may read the verdict (PASS/FAIL) but not modify the log.

3. **Mandatory execution** — The orchestrating agent (Opus, Codex, or equivalent) MUST run the Watcher at every checkpoint. This is enforced by the pipeline overview in `PIPELINE.md`. Skipping a Watcher checkpoint is a pipeline integrity violation.

4. **Override authority** — Per POLICY.md Section 5, the Watcher can:
   - Block any phase from proceeding
   - Flag any deliverable for re-work
   - Reject the entire audit if fatal issues are detected
   - Add annotations to any deliverable

5. **No self-review exception** — The Watcher does not review its own output. The compliance log is considered a trusted record. If the orchestrating human suspects Watcher malfunction, they review `compliance_log.json` directly.

---

## Integration with Pipeline

```
Phase 0 → [Watcher Checkpoint 0] → Phase 1 → [Watcher Checkpoint 1] → ...
                                                                        
If FAIL-BLOCKING:   Phase N ← re-execute ← [Watcher Checkpoint N]      
If FAIL-FATAL:      Pipeline HALT → Human review required               
```

The Watcher is the only agent that operates across all phases. Every other agent is scoped to a single phase. This cross-phase visibility is what enables the Watcher to detect drift that accumulates across the pipeline — such as a version claim in Phase 1 that contradicts Phase 0 data, or a finding in Phase 3 that exceeds the scope established in Phase 2.
