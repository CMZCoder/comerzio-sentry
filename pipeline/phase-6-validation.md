# Phase 6: Cross-Validation

| Field | Value |
|---|---|
| **Phase** | 6 of 7 |
| **Type** | Single agent — MANDATORY |
| **Agent** | `cross-validator` |
| **Model** | Large (Opus / GPT-4) — requires complex reasoning over conflicting evidence |
| **Depends on** | All Phase 3, 4, and 5 deliverables; Phase 0 baseline; `POLICY.md` |
| **Output** | `deliverables/phase-6/validation_report.json`, `deliverables/phase-6/drift_log.json` |

---

## Purpose

Phase 6 is the **second critical innovation** of the Comerzio-Sentry pipeline: self-checking. This phase validates ALL findings from Phases 3–5 against multiple evidence sources. It catches false positives, verifies severity ratings, resolves contradictions between agents, and enforces `POLICY.md` compliance across all deliverables.

**This phase is MANDATORY.** No audit report may be generated (Phase 7) without a completed cross-validation pass.

---

## Inputs

The `cross-validator` agent reads every deliverable produced by the pipeline so far:

| Source | Files |
|--------|-------|
| Phase 0 | `deliverables/phase-0/ecosystem_baseline.json` |
| Phase 1 | `deliverables/phase-1/code_inventory.json` |
| Phase 3 | All files in `deliverables/phase-3/` (security agent reports) |
| Phase 4 | All files in `deliverables/phase-4/` (OWASP/version synthesis) |
| Phase 5 | All files in `deliverables/phase-5/` (extended analysis reports) |
| Policy | `POLICY.md` (epistemic rules, scope, format requirements) |
| Watcher | `deliverables/watcher/drift_events.json` (policy drift incidents from the Watcher agent) |

---

## Validation Tasks

### Task 1: Epistemic Audit

Scan every deliverable markdown and JSON file for claims that lack epistemic source tags.

**Valid tags per `POLICY.md`:**
- `[source-code]` — verified by reading the actual source code
- `[npm-registry]` — verified against npm/PyPI/crates.io registry data
- `[github-api]` — verified via GitHub API (issues, commits, releases)
- `[web-research]` — verified via live web search or documentation
- `[training-estimate]` — based on model training knowledge, NOT independently verified

**Procedure:**
1. Parse all deliverable files.
2. For each factual claim (version number, vulnerability description, severity rating, configuration state), check for the presence of a source tag.
3. Record every untagged claim with its file path, line/section, and the claim text.
4. **Untagged claims in final findings are a policy violation.** They must be tagged or removed before Phase 7.

**Output field:** `untagged_claims_found` (count), with detailed list in `adjustments`.

---

### Task 2: Version Cross-Check

Compare every version claim made in Phases 3–5 against Phase 0's `ecosystem_baseline.json`.

**Procedure:**
1. Extract all version references from Phase 3–5 deliverables (e.g., "React 18.2.0", "Next.js 14.1.0").
2. For each reference, look up the corresponding entry in `ecosystem_baseline.json`.
3. Flag any discrepancy where the deliverable states a different version than the baseline.
4. For each discrepancy, determine: is the deliverable wrong, or did the baseline miss a sub-dependency?
5. Record all discrepancies with the deliverable file, the claimed version, and the baseline version.

**Output field:** `version_discrepancies` (count), with details in `adjustments`.

---

### Task 3: Severity Validation

For every finding rated **Critical** or **High** in Phases 3–5, perform an independent severity assessment.

**Procedure:**
1. Collect all Critical and High findings from all deliverables.
2. For each finding, verify:
   - **Evidence sufficiency:** Does the cited evidence (code snippet, configuration state, dependency version) actually demonstrate the claimed vulnerability or issue?
   - **Impact realism:** Is the stated impact realistic and achievable, or is it speculative/theoretical? (e.g., "attacker could steal all user data" requires a plausible attack path, not just a theoretical possibility.)
   - **CVSS alignment:** If a CVSS score is provided, does it align with the described attack vector, complexity, and impact? Recalculate if needed.
   - **Exploitability:** Is the finding exploitable in the target's actual deployment context, or only in a hypothetical misconfiguration?
3. If the evidence does not support the severity level, adjust downward and record the reason.

**Output field:** `severity_adjusted` (count), with before/after details in `adjustments`.

---

### Task 4: False Positive Detection

Actively search for common false positive patterns across all findings.

**Known false positive patterns to check:**

| Pattern | Description | Example |
|---------|-------------|---------|
| Framework auto-protection | Framework provides built-in protection that the finding agent missed | React auto-escapes JSX output; XSS finding on JSX interpolation is a false positive unless `dangerouslySetInnerHTML` is used |
| Parameterized queries misread | Query looks like string concatenation but actually uses parameterized placeholders | Drizzle ORM's `sql` template literal is parameterized, not concatenated |
| CSRF token present elsewhere | CSRF protection exists but wasn't in the specific code path the agent analyzed | Next.js server actions have built-in CSRF protection |
| Dev-only configuration | Finding applies to development config but not production | `DEBUG=true` in `.env.development` does not affect production |
| Intentional design choice | The "vulnerability" is an intentional and documented design decision | Public API endpoints that are meant to be unauthenticated |
| Mitigated by infrastructure | The issue is mitigated at the infrastructure layer (WAF, CDN, reverse proxy) | SQL injection mitigated by WAF rules (still report but lower severity) |
| Deprecated code path | The vulnerable code is in a deprecated/unused code path | Dead code flagged by Phase 5 tech debt agent |

**Procedure:**
1. For each finding, check if any of the above patterns apply.
2. If a false positive is detected, record: finding ID, original severity, reason for false positive classification, evidence tag for the determination.
3. False positives are **removed from the final report** (Phase 7). They are listed in the Validation Notes section.

**Output field:** `false_positives_detected` (count), with details in `adjustments`.

---

### Task 5: Contradiction Detection

Find and resolve contradictions between different agents' findings.

**Procedure:**
1. Build a cross-reference index: for each file/component/endpoint, collect all findings from all agents that reference it.
2. Check for contradictions:
   - Agent A says component X is vulnerable; Agent B says it's protected.
   - Agent A rates a finding as Critical; Agent B rates the same underlying issue as Medium.
   - Phase 5 tech debt says a dependency is outdated; Phase 0 baseline shows it's current.
3. For each contradiction, determine which agent's assessment is correct by examining the underlying evidence.
4. Record the resolution: which agent was correct, what evidence resolved the contradiction, what the final determination is.

**Output field:** `contradictions_resolved` (count), with details in `adjustments`.

---

### Task 6: Open-Source Context Evaluation

For open-source audit targets, evaluate findings through the lens of open-source expectations.

**Procedure:**
1. Determine if the target is an open-source project (check for LICENSE file, public repository indicators from Phase 0).
2. If open-source, evaluate each finding for open-source context:
   - **Expected omissions:** Open-source projects may intentionally lack enterprise features (SSO, audit logs, advanced RBAC). These are informational, not vulnerabilities.
   - **Documentation-as-mitigation:** If the project documents a limitation and provides guidance, lower severity.
   - **Community-maintained:** Consider the project's maintenance status. Actively maintained projects are more likely to accept and fix reported issues.
3. Do NOT remove valid security findings just because the project is open-source. SQL injection is SQL injection regardless of license.
4. Annotate findings with open-source context where relevant.

**This task is skipped if the target is a proprietary/commercial application.**

---

### Task 7: Policy Compliance Check

Verify all deliverables comply with `POLICY.md` structural and content requirements.

**Checks:**
1. **Required sections present:** Each deliverable must contain: Summary, Findings Table, Detailed Findings, Recommendations.
2. **Finding format compliance:** Each finding must have: ID, severity, evidence with source tag, impact description, recommended fix.
3. **Scope compliance:** No findings reference code, systems, or infrastructure outside the defined audit scope.
4. **Training-estimate isolation:** No `[training-estimate]`-tagged claim appears as the sole evidence for a final finding. Training estimates may supplement but not replace verified evidence.
5. **Severity scale compliance:** All findings use the defined severity scale (Critical, High, Medium, Low, Informational).
6. **ID format compliance:** All finding IDs follow the naming convention defined in `POLICY.md`.

**Output field:** `policy_violations` (count), with details per violation.

---

## Output

### `deliverables/phase-6/validation_report.json`

```json
{
  "phase": 6,
  "agent": "cross-validator",
  "timestamp": "2025-01-15T14:30:00Z",
  "summary": {
    "total_findings_reviewed": 156,
    "validated": 142,
    "false_positives_detected": 8,
    "severity_adjusted": 6,
    "untagged_claims_found": 12,
    "version_discrepancies": 0,
    "contradictions_resolved": 3,
    "policy_violations": 1
  },
  "adjustments": [
    {
      "finding_id": "XSS-003",
      "task": "false_positive_detection",
      "original_severity": "High",
      "adjusted_severity": "Removed (False Positive)",
      "reason": "React auto-escapes JSX output; dangerouslySetInnerHTML not used in this component. The interpolated user input is rendered as text, not HTML.",
      "evidence_file": "src/components/UserProfile.tsx:42",
      "tag": "[source-code]"
    },
    {
      "finding_id": "SQLI-002",
      "task": "false_positive_detection",
      "original_severity": "Critical",
      "adjusted_severity": "Removed (False Positive)",
      "reason": "Drizzle ORM sql`` template literal uses parameterized queries. The tagged template syntax was misidentified as string concatenation.",
      "evidence_file": "src/server/db/queries.ts:18",
      "tag": "[source-code]"
    },
    {
      "finding_id": "AUTH-007",
      "task": "severity_validation",
      "original_severity": "Critical",
      "adjusted_severity": "High",
      "reason": "Session fixation requires authenticated network position (MITM). Impact is real but attack complexity is higher than originally assessed. Adjusted CVSS from 9.1 to 7.4.",
      "tag": "[source-code]"
    },
    {
      "finding_id": "PERF-012",
      "task": "contradiction_detection",
      "original_severity": "High",
      "adjusted_severity": "Medium",
      "reason": "extended-performance flagged N+1 queries in user listing endpoint. extended-techdebt reported the same endpoint uses Redis caching with 5-minute TTL. The N+1 issue is real but impact is mitigated by caching in production.",
      "resolution": "Both agents were partially correct. Severity lowered because cache mitigates production impact, but the underlying query pattern should still be fixed.",
      "tag": "[source-code]"
    }
  ],
  "untagged_claims": [
    {
      "file": "deliverables/phase-3/owasp-injection-report.md",
      "section": "Finding SQLI-005",
      "claim": "MySQL 8.0 is known to have buffer overflow vulnerabilities",
      "recommendation": "Add [training-estimate] tag or replace with verified [npm-registry] or [web-research] evidence"
    }
  ],
  "policy_violations": [
    {
      "file": "deliverables/phase-5/accessibility-report.md",
      "violation": "Missing Recommendations section",
      "severity": "Minor",
      "recommendation": "Add prioritized recommendations section to complete the report format"
    }
  ]
}
```

### `deliverables/phase-6/drift_log.json`

Complete log of all policy drift incidents detected by the Watcher agent during the audit run.

```json
{
  "phase": 6,
  "source": "watcher-agent",
  "total_drift_events": 2,
  "events": [
    {
      "timestamp": "2025-01-15T10:22:00Z",
      "phase": 3,
      "agent": "owasp-injection",
      "type": "scope_violation",
      "description": "Agent attempted to analyze a file outside the defined audit scope (node_modules/express/lib/router.js)",
      "resolution": "Finding was discarded. Agent was re-scoped to target application code only.",
      "severity": "Low"
    },
    {
      "timestamp": "2025-01-15T11:45:00Z",
      "phase": 5,
      "agent": "extended-legal",
      "type": "untagged_claim",
      "description": "Agent produced 4 license compatibility claims without source tags",
      "resolution": "Claims were tagged [npm-registry] after verification against registry data.",
      "severity": "Medium"
    }
  ]
}
```

---

## Execution Rules

1. **No skipping.** Phase 6 must run to completion before Phase 7 begins.
2. **Large model required.** The cross-validator must reason about conflicting evidence, ambiguous severity boundaries, and nuanced false-positive patterns. A medium model will produce unreliable validation.
3. **Read everything.** The agent must ingest ALL deliverables from ALL phases. Partial validation is not acceptable.
4. **Conservative false-positive detection.** When in doubt, keep the finding. It is better to report a marginal finding than to suppress a real vulnerability.
5. **Transparent adjustments.** Every severity change, false positive removal, or contradiction resolution must be recorded with the complete reasoning chain and evidence tag.

## Completion Criteria

Phase 6 is complete when:
- `validation_report.json` exists in `deliverables/phase-6/`
- `drift_log.json` exists in `deliverables/phase-6/`
- Every Critical and High finding has been individually reviewed
- All untagged claims have been identified
- All version claims have been cross-checked against Phase 0 baseline
- All contradictions between agents have been resolved
- The validation report contains zero unresolved items
