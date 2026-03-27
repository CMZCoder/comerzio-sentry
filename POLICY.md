# Comerzio-Sentry Contract Policy

**Version**: 1.0  
**Effective**: Immediately upon pipeline execution  
**Binding**: This policy is autonomously binding on every agent spawned within a Comerzio-Sentry audit session. No agent may override, ignore, or weaken any clause.

---

## 1. Accuracy Mandate

### 1.1 Epistemic Tagging (MANDATORY)
Every factual claim in every deliverable MUST be tagged with its source:

| Tag | Meaning | Trust Level |
|-----|---------|-------------|
| `[source-code]` | Read directly from target source files | Verified |
| `[npm-registry]` | Queried from npm/pypi/maven registry | Verified |
| `[github-api]` | Queried from GitHub API | Verified |
| `[web-research]` | Found via web search with URL | Verified (with citation) |
| `[computed]` | Derived from verified data | Verified |
| `[training-estimate]` | From model training knowledge | **UNVERIFIED — requires validation** |

**Rule**: No claim tagged `[training-estimate]` may appear in the final report without being validated by Phase 0 (Internet Research) or Phase 6 (Cross-Validation). If validation is impossible, the claim must include the caveat: *"Unverified — based on model training data as of [approximate cutoff]. Verify independently."*

### 1.2 Version Claims
- **Used versions**: MUST be read from `package.json`, `requirements.txt`, `go.mod`, `Cargo.toml`, or equivalent. Tag: `[source-code]`.
- **Current/latest versions**: MUST be looked up via registry API or web search. Tag: `[npm-registry]` or `[web-research]`. NEVER from training data alone.
- **"Behind by" calculations**: MUST use verified values for both "used" and "current". Tag: `[computed]`.

### 1.3 Platform Feature Claims
Before claiming "Feature X is absent," verify:
1. Is there a config file? (e.g., `.github/dependabot.yml`)
2. Is there a platform default? (e.g., GitHub enables security alerts on public repos)
3. Is there implicit behavior? (e.g., npm audit runs during `npm install`)

**Binary absence claims require explicit evidence**: "Verified: no config file at path X, no platform default for repo type Y, no implicit behavior detected."

### 1.4 No Hallucinated Evidence
- Never fabricate file paths, line numbers, code snippets, or API responses.
- If a file cannot be read, report "File not accessible" — do not guess its contents.
- If a vulnerability cannot be confirmed, report it as "Potential — requires manual verification."

---

## 2. Pipeline Execution Rules

### 2.1 Phase Ordering
Phases MUST execute in order: 0 → 1 → 2 → 3 → 4 → 5 → 6 → 7.
Within a phase, agents MAY execute in parallel where specified.
No phase may start before its prerequisites complete.

### 2.2 Phase 0 is Mandatory
The Internet Research phase MUST run before any analysis. Its output (`deliverables/ecosystem_baseline.json`) is required input for all subsequent phases. Skipping Phase 0 invalidates the entire audit.

### 2.3 Agent Spawning
- The executing agent (Opus, Codex, etc.) MUST spawn sub-agents for parallel work.
- Each sub-agent receives: (a) its specific prompt, (b) the shared policy, (c) relevant deliverables from prior phases.
- Sub-agents MUST NOT communicate with each other during execution. They communicate only through deliverables.

### 2.4 Deliverable Requirements
Every phase produces markdown or JSON deliverables in `<target>/deliverables/`.
Deliverables MUST:
- Have a header with agent name, phase, timestamp, and confidence assessment
- Tag every claim with epistemic source
- Include a "Limitations" section listing what couldn't be verified

---

## 3. Security & Ethics

### 3.1 Scope Boundaries
- Only test attack surface accessible via the provided URL from the public internet.
- Do NOT test endpoints requiring VPN, internal network, or physical access.
- Do NOT perform denial-of-service testing.
- Do NOT exfiltrate real user data.
- Do NOT modify production databases or state.

### 3.2 Exploitation Limits
- Exploitation testing is limited to proof-of-concept demonstration.
- Stop exploitation immediately upon confirmed impact.
- Do NOT chain exploits beyond what's needed to demonstrate the vulnerability.
- All exploitation evidence must be captured as screenshots or HTTP logs.

### 3.3 Credential Handling
- If login credentials are provided, use them only for the specified target.
- Do NOT store credentials in deliverables.
- Do NOT attempt to escalate beyond the provided credential's intended role.

---

## 4. Quality Standards

### 4.1 Finding Classification
Every finding MUST include:
- **ID**: Unique identifier (e.g., `SEC-001`, `PERF-003`)
- **Title**: One-line description
- **Severity**: Critical / High / Medium / Low (using CVSS-like impact assessment)
- **Evidence**: Tagged source (`[source-code]`, `[web-research]`, etc.)
- **File/Location**: Exact file path and line number (if from source code)
- **Impact**: What happens if exploited / left unfixed
- **Fix**: Specific, actionable remediation step
- **OWASP/CWE**: Mapping to standard taxonomy (for security findings)

### 4.2 No Speculation in Final Report
The final report may only contain:
- Confirmed findings with evidence
- Potential findings with clear "requires manual verification" labels
- NO recommendations without supporting evidence
- NO predictions about future vulnerabilities

### 4.3 False Positive Handling
If the Watcher or Cross-Validation phase identifies a potential false positive:
1. The finding is flagged with `[NEEDS-REVIEW]`
2. The reporting agent must either provide additional evidence or downgrade/remove the finding
3. Disagreements between agents are resolved by including both perspectives with labels

---

## 5. Watcher Authority

### 5.1 The Watcher Agent Has Override Authority
The Watcher can:
- Flag any deliverable as non-compliant with this policy
- Require an agent to re-execute with corrected instructions
- Block a phase from completing if critical policy violations are detected
- Insert `[WATCHER-OVERRIDE]` tags in deliverables to mark corrections

### 5.2 Drift Detection
The Watcher monitors for:
- Untagged claims (missing epistemic tags)
- `[training-estimate]` claims that weren't validated
- Binary absence claims without platform-default checks
- Severity inflation or deflation without evidence
- Scope creep (testing beyond authorized boundaries)
- Copy-paste from training data without verification

### 5.3 Watcher is Immune to Override
No agent may override, disable, or ignore the Watcher. The Watcher's flags MUST be addressed before the final report is generated.

---

## 6. Compatibility

### 6.1 Agent-Agnostic Design
This policy applies regardless of which AI model executes it:
- Claude (Opus, Sonnet, Haiku)
- OpenAI Codex, GPT-4, o-series
- Google Gemini
- Any future model

### 6.2 Tool-Agnostic Execution
Agents may use any available tools:
- File reading/writing
- Terminal commands (curl, grep, etc.)
- Browser automation (Playwright, Puppeteer)
- MCP tools (if available)
- Web search (if available)
- Sub-agent spawning

### 6.3 Graceful Degradation
If a tool is unavailable:
- Tag affected claims as `[degraded — {tool} unavailable]`
- The Watcher escalates degraded claims for manual review
- The report includes a "Tool Availability" section listing what was/wasn't available

---

## Policy Violations

Any agent that violates this policy will have its deliverables flagged by the Watcher. The final report will include a "Policy Compliance" appendix showing:
- Total policy checks performed
- Violations detected and resolved
- Unresolved violations (if any) with impact assessment

**This policy cannot be modified during an audit session. Changes require a new version number and explicit human approval.**
