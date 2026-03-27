# Phase 7: Final Report

| Field | Value |
|---|---|
| **Phase** | 7 of 7 |
| **Type** | Single agent |
| **Agent** | `report-writer` |
| **Model** | Large (Opus / GPT-4) — requires excellent writing, synthesis, and structural reasoning |
| **Depends on** | ALL prior phases; Phase 6 validation is a hard prerequisite |
| **Output** | `deliverables/AUDIT_REPORT.md` |

---

## Purpose

Phase 7 compiles ALL phase outputs into a single, professional, comprehensive audit report. This is the final deliverable of the Comerzio-Sentry pipeline — the document that CTOs, security leads, and senior engineers will read and act on.

---

## Inputs

The `report-writer` agent reads every deliverable from every phase:

| Source | Files | Purpose |
|--------|-------|---------|
| Phase 0 | `deliverables/phase-0/ecosystem_baseline.json` | Version currency, dependency tree |
| Phase 1 | `deliverables/phase-1/code_inventory.json` | Technology stack, file inventory |
| Phase 3 | `deliverables/phase-3/*.md` | Security findings (OWASP agents) |
| Phase 4 | `deliverables/phase-4/*.md`, `*.json` | Synthesized security analysis, version matrix |
| Phase 5 | `deliverables/phase-5/*.md` | Extended analysis (performance, a11y, devops, tech debt, legal, testing) |
| Phase 6 | `deliverables/phase-6/validation_report.json` | Cross-validation results, adjustments |
| Phase 6 | `deliverables/phase-6/drift_log.json` | Policy drift incidents |
| Config | `POLICY.md` | Audit policy and epistemic rules |

---

## Report Structure

The final `AUDIT_REPORT.md` follows this exact structure. Every section is mandatory.

### Section 1: Executive Summary

**Length:** 1 page maximum.

**Contents:**
- Target application name and description (1–2 sentences)
- Audit date and pipeline version
- Total findings by severity: Critical / High / Medium / Low / Informational
- Top 5 critical issues — one-line summary of each with finding ID
- Overall risk score (Critical / High / Medium / Low) with justification
- One-paragraph strategic recommendation

**Writing rules:**
- No technical jargon. A non-technical executive must understand every sentence.
- Use the format: "We found **N Critical**, **N High**, **N Medium**, **N Low**, and **N Informational** issues."
- The overall risk score is the highest confirmed severity that has a realistic exploit path.

---

### Section 2: Methodology

**Contents:**
- Comerzio-Sentry pipeline description (what it is, how it works)
- Phases executed with phase number, name, and agent count
- Models used per phase (with rationale for model selection)
- Tools available during the audit (MCP tools, web search, code analysis)
- Tool limitations — which desired tools were unavailable and what impact this had
- Audit start time, end time, total duration
- Scope definition — what was analyzed and what was explicitly excluded

**Writing rules:**
- Be transparent about limitations. If a tool was unavailable, state it and explain how it affected coverage.
- Include the exact pipeline version/commit hash if available.

---

### Section 3: Technology Stack

**Contents:**
- Framework and language (e.g., Next.js 14.1.0 / TypeScript 5.3.3)
- Runtime (e.g., Node.js 20.11.0)
- Key dependencies table with: package name, installed version, latest version, version gap, risk level
- Database(s) and ORM(s)
- Authentication method(s)
- Hosting/deployment platform
- Notable architectural patterns (monorepo, microservices, serverless, etc.)

**Data source:** Phase 1 code inventory cross-referenced with Phase 0 version currency data.

**Writing rules:**
- Every version number must match Phase 0 baseline (verified in Phase 6).
- Flag any dependency that is 2+ major versions behind.

---

### Section 4: Findings Summary Table

**Contents:**
A single table listing ALL confirmed findings, sorted by severity (Critical first).

```markdown
| ID | Title | Severity | Category | Status | Source Phase |
|----|-------|----------|----------|--------|-------------|
| AUTH-001 | Insecure session management | Critical | Authentication | Confirmed | 3 |
| SQLI-001 | SQL injection in search endpoint | Critical | Injection | Confirmed | 3 |
| DEP-001 | Critical CVE in lodash 4.17.15 | High | Dependencies | Confirmed | 4 |
| PERF-003 | N+1 queries in listing endpoint | Medium | Performance | Confirmed | 5 |
| A11Y-001 | Missing alt text on 23 images | Medium | Accessibility | Confirmed | 5 |
```

**Rules:**
- Only confirmed findings appear here. Phase 6 false positives are excluded from this table.
- Status is either "Confirmed" (validated by Phase 6) or "Potential" (could not be fully validated but evidence suggests the issue exists).
- Phase 6 severity adjustments are reflected here (use the adjusted severity, not the original).

---

### Section 5: Detailed Findings

**Contents:**
Each finding from the summary table expanded into a full finding block.

**Finding format:**
```markdown
### <ID>: <Title>

| Field | Value |
|---|---|
| **Severity** | Critical |
| **Category** | Injection |
| **OWASP** | A03:2021 — Injection |
| **CWE** | CWE-89: SQL Injection |
| **Source Phase** | 3 |
| **Status** | Confirmed |

**Description:**
<Clear description of the vulnerability or issue.>

**Evidence:**
<Code snippet, configuration excerpt, or other concrete evidence.>
Source: [source-code] `path/to/file.ts:42-48`

**Impact:**
<What an attacker could do, or what the business consequence is. Be specific and realistic.>

**Recommendation:**
<Specific, actionable fix with code example if appropriate.>

**References:**
- <OWASP link>
- <CWE link>
- <Relevant documentation link>
```

**Writing rules:**
- Every finding must cite its epistemic source tag.
- Evidence must include file path and line number(s) where applicable.
- Impact must be realistic, not speculative. Phase 6 validated this.
- Recommendation must be specific enough for a developer to implement without further research.
- OWASP and CWE mappings are required for all security findings. Extended analysis findings (performance, a11y, etc.) use their own category references (WCAG for accessibility, etc.).

---

### Section 6: Extended Analysis

**Contents:**
Summary of Phase 5 findings organized by domain. Each domain gets a subsection.

**Subsections:**
1. **Performance** — Key performance findings, bundle size, query efficiency, caching gaps
2. **Accessibility** — WCAG compliance summary, critical accessibility barriers, ARIA usage issues
3. **DevOps** — CI/CD maturity, Docker security, monitoring coverage, deployment strategy
4. **Technical Debt** — Tech debt score, outdated dependencies summary, dead code inventory, architectural issues
5. **Legal & Compliance** — License compatibility status, GDPR/CCPA compliance checklist, cookie consent status
6. **Testing** — Coverage matrix, critical untested paths, test quality assessment

**Writing rules:**
- Each subsection starts with a 2–3 sentence summary of the domain's health.
- Include the top 3 findings from each domain with severity.
- Reference the full Phase 5 report for complete details: "See `deliverables/phase-5/<domain>-report.md` for complete findings."

---

### Section 7: Validation Notes

**Contents:**
Phase 6 cross-validation results, presented transparently.

**Subsections:**
1. **Validation Summary** — Total findings reviewed, validated, adjusted, removed
2. **False Positives Removed** — Each false positive with: original finding ID, original severity, reason for removal
3. **Severity Adjustments** — Each adjustment with: finding ID, original severity, adjusted severity, reason
4. **Contradictions Resolved** — Each contradiction with: conflicting agents, resolution, reasoning
5. **Policy Drift Incidents** — Summary from `drift_log.json`

**Writing rules:**
- This section exists for transparency. Readers should understand exactly what was changed during validation and why.
- Every removed finding gets a brief explanation. No silent removals.
- This section builds trust in the audit process.

---

### Section 8: Recommendations Roadmap

**Contents:**
All confirmed findings organized into a prioritized action plan.

**Priority tiers:**

| Tier | Label | Timeframe | Criteria |
|------|-------|-----------|----------|
| P0 | Fix Now | Immediate (24–48 hours) | Critical severity with realistic exploit path |
| P1 | This Sprint | Current sprint (1–2 weeks) | High severity, or Critical with mitigating factors |
| P2 | This Quarter | Next 90 days | Medium severity |
| P3 | Backlog | When convenient | Low severity, informational |

**Format per tier:**
```markdown
#### P0 — Fix Now

1. **AUTH-001: Insecure session management**
   - Action: Implement secure session tokens with HttpOnly, Secure, SameSite=Strict flags.
   - Effort: ~2 hours
   - Owner suggestion: Backend team

2. **SQLI-001: SQL injection in search endpoint**
   - Action: Replace string concatenation with parameterized query using Drizzle ORM `sql` template.
   - Effort: ~1 hour
   - Owner suggestion: Backend team
```

**Writing rules:**
- Every confirmed finding must appear in exactly one tier.
- Include estimated effort (rough: hours/days, not precise).
- Suggest which team or role should own the fix.
- Group related findings when a single fix addresses multiple issues.

---

### Section 9: Appendices

#### Appendix A: Version Matrix

Full table of all dependencies with installed version, latest version, version gap, and known CVEs.

```markdown
| Package | Installed | Latest | Gap | Known CVEs | Risk |
|---------|-----------|--------|-----|------------|------|
| next | 14.1.0 | 15.1.0 | 1 major | CVE-2024-XXXXX | High |
| react | 18.2.0 | 19.0.0 | 1 major | None | Low |
```

**Data source:** Phase 0 `ecosystem_baseline.json`, cross-verified in Phase 6.

#### Appendix B: Attack Surface Map

Visual or tabular representation of the application's attack surface:
- Public endpoints (routes accessible without authentication)
- Authenticated endpoints (routes requiring login)
- Admin endpoints (routes requiring elevated privileges)
- API endpoints (programmatic access points)
- File upload endpoints
- Third-party integrations (OAuth providers, payment processors, analytics)

**Data source:** Phase 1 `code_inventory.json`.

#### Appendix C: Policy Compliance Report

Summary of `POLICY.md` compliance across all deliverables:
- Sections present/missing per deliverable
- Finding format compliance percentage
- Scope violation count
- Training-estimate isolation compliance

**Data source:** Phase 6 `validation_report.json`.

#### Appendix D: Tool Availability

Table of tools that were requested/expected vs actually available during the audit.

```markdown
| Tool | Status | Impact |
|------|--------|--------|
| npm registry API | Available | Full version verification |
| GitHub API | Available | Issue/PR correlation |
| Web search (MCP) | Available | CVE and advisory lookup |
| SAST scanner | Unavailable | Manual code review substituted |
| DAST scanner | Unavailable | No runtime vulnerability testing |
```

**Writing rules:**
- Be honest about tool gaps. This directly affects the audit's confidence level.
- For each unavailable tool, state how the gap was compensated (or that it wasn't).

#### Appendix E: Epistemic Confidence Summary

Breakdown of evidence quality across all findings.

```markdown
| Source Tag | Count | Percentage |
|------------|-------|------------|
| [source-code] | 89 | 57.4% |
| [npm-registry] | 32 | 20.6% |
| [github-api] | 15 | 9.7% |
| [web-research] | 12 | 7.7% |
| [training-estimate] | 7 | 4.5% |
```

- Include a confidence statement: "X% of all claims in this report are backed by independently verifiable evidence ([source-code], [npm-registry], [github-api], [web-research]). Y% rely on model training knowledge ([training-estimate]) and should be independently verified."

---

## Writing Process

The `report-writer` agent MUST use **chunked writing** — generate the report section-by-section, not monolithically.

**Procedure:**
1. Read all inputs from all phases.
2. Build a findings master list: merge all findings from Phases 3–5, apply Phase 6 adjustments (remove false positives, update severities).
3. Generate Section 1 (Executive Summary) — this requires the complete findings master list.
4. Generate Section 2 (Methodology).
5. Generate Section 3 (Technology Stack) from Phase 0 + Phase 1 data.
6. Generate Section 4 (Findings Summary Table) from the master list.
7. Generate Section 5 (Detailed Findings) — one finding at a time from the master list.
8. Generate Section 6 (Extended Analysis) from Phase 5 reports.
9. Generate Section 7 (Validation Notes) from Phase 6 outputs.
10. Generate Section 8 (Recommendations Roadmap) — sort master list into priority tiers.
11. Generate Section 9 (Appendices) from Phase 0 + Phase 1 + Phase 6 data.
12. Perform a final self-review pass: verify no false positive appears as a finding, all severities reflect Phase 6 adjustments, all source tags are present.

---

## Writing Rules Summary

| Rule | Description |
|------|-------------|
| **Cite sources** | Every finding must include its epistemic source tag |
| **No false positives** | No finding from Phase 6's false positive list may appear in the report |
| **Adjusted severities** | All severities must reflect Phase 6 adjustments, not original assessments |
| **Removed findings noted** | Findings removed by validation appear in Section 7 (Validation Notes) with explanation |
| **Chunked generation** | Report is written section-by-section, not in one pass |
| **Target audience** | CTOs, security leads, senior engineers — professional but technical |
| **No speculation** | Do not include speculative impacts. Every impact statement must be grounded in evidence |
| **Actionable fixes** | Every recommendation must be specific enough to implement without further research |
| **Complete coverage** | Every confirmed finding must appear in both the summary table and detailed findings |

---

## Output

**File:** `deliverables/AUDIT_REPORT.md`

This is the **primary deliverable** of the entire Comerzio-Sentry pipeline.

## Completion Criteria

Phase 7 — and the audit — is complete when:
- `deliverables/AUDIT_REPORT.md` exists and contains all 9 sections plus appendices
- Every confirmed finding appears in both the summary table (Section 4) and detailed findings (Section 5)
- No Phase 6 false positive appears as a finding
- All severities reflect Phase 6 adjustments
- Every finding cites an epistemic source tag
- All appendices are populated with data from their respective phases
- The executive summary accurately reflects the final findings counts
- The recommendations roadmap accounts for every confirmed finding
