# Drift Check Catalog

Complete catalog of checks the Watcher Agent performs at each checkpoint. Every check has an ID, description, applicable phases, failure severity, auto-fix availability, and pass/fail examples.

---

## Category 1: Epistemic Integrity

Ensures all factual claims are properly sourced and tagged. Prevents the core failure mode of AI audits: presenting training-data guesses as verified facts.

---

### CHECK-E01: Every factual claim has an epistemic tag

| Property | Value |
|---|---|
| **Description** | Every factual claim in a deliverable (version numbers, feature availability, configuration state, CVE existence) must have an epistemic tag indicating its source. |
| **Applicable phases** | 0, 1, 2, 3, 4, 5, 6, 7 |
| **Severity if failed** | BLOCKING |
| **Auto-fix possible?** | No. The agent must determine the correct source and re-tag. |

**Pass example:**
```
next.js version 14.2.3 [npm-registry] is used in production.
```

**Fail example:**
```
next.js version 14.2.3 is used in production.
```
No tag — impossible to tell if this was verified or guessed.

---

### CHECK-E02: No [training-estimate] in final findings without validation caveat

| Property | Value |
|---|---|
| **Description** | Any claim tagged `[training-estimate]` that appears in a final finding (Phase 3+) must include an explicit caveat stating the value was not independently verified. Training estimates are acceptable in early phases as placeholders but must be resolved or caveated by the time they reach findings. |
| **Applicable phases** | 3, 4, 5, 6, 7 |
| **Severity if failed** | BLOCKING |
| **Auto-fix possible?** | Partial. Can auto-add the caveat text, but the preferred fix is to resolve the estimate with a real source. |

**Pass example:**
```
Current version: 4.17.21 [training-estimate]
⚠ Note: This version number is based on training data and was not independently verified.
```

**Fail example:**
```
The application uses lodash 4.17.20, which is 1 version behind the current release 4.17.21.
```
Version claim presented as fact with no tag and no caveat.

---

### CHECK-E03: Version "current" claims use live sources

| Property | Value |
|---|---|
| **Description** | Any claim about the "current" or "latest" version of a package must be tagged `[npm-registry]`, `[github-api]`, `[pypi-api]`, or `[web-research]`. Must NOT be tagged `[training-estimate]`. This is the single most common failure mode in AI security audits. |
| **Applicable phases** | 0, 1, 3, 5, 7 |
| **Severity if failed** | BLOCKING |
| **Auto-fix possible?** | No. Requires re-running the Phase 0 lookup for the specific package. |

**Pass example:**
```
"current_version": "14.2.15",
"current_version_source": "[npm-registry]",
"lookup_date": "2026-03-05"
```

**Fail example:**
```
"current_version": "14.1.0",
"current_version_source": "[training-estimate]"
```
Training data is stale by definition. "Current" claims must come from live lookups.

---

### CHECK-E04: Platform feature claims have evidence

| Property | Value |
|---|---|
| **Description** | Claims about whether a platform/framework feature is enabled or disabled must cite evidence: either an explicit config file setting OR a verified platform default. This prevents the "binary absence" failure where an agent assumes a feature is disabled because it doesn't see explicit configuration, when in reality the platform enables it by default. |
| **Applicable phases** | 1, 3, 5 |
| **Severity if failed** | BLOCKING |
| **Auto-fix possible?** | No. Requires checking actual platform documentation for defaults. |

**Pass example:**
```
X-Frame-Options header: Not explicitly set in next.config.mjs.
However, Next.js 14.x sets X-Frame-Options: DENY by default [next-docs].
Effective state: ENABLED (platform default).
```

**Fail example:**
```
X-Frame-Options header: Not configured. Missing.
Severity: Medium
```
Failed to check whether the framework provides this by default.

---

### CHECK-E05: "Absence" claims verify explicit config AND platform defaults

| Property | Value |
|---|---|
| **Description** | When an agent claims something is "missing" or "not configured," the claim must demonstrate that both (a) there is no explicit configuration AND (b) the platform/framework does not provide it by default. This is the specific antidote to the wepublish-style failure where agents reported missing security headers that were actually provided by the framework. |
| **Applicable phases** | 1, 3, 5 |
| **Severity if failed** | BLOCKING |
| **Auto-fix possible?** | No. Requires platform-default research. |

**Pass example:**
```
Content-Security-Policy: Not explicitly configured in application code.
Platform default check: Next.js does NOT set CSP by default [next-docs].
Conclusion: CSP is genuinely absent. Finding valid.
```

**Fail example:**
```
Content-Security-Policy: Not found in next.config.mjs or middleware.
Conclusion: Missing. Recommend adding CSP header.
```
Did not verify whether the deployment platform (Vercel, Express, etc.) injects CSP.

---

## Category 2: Accuracy

Ensures all data values, references, and calculations are correct.

---

### CHECK-A01: "used_version" values match actual source code

| Property | Value |
|---|---|
| **Description** | Every `used_version` or `installed_version` claim must match what is actually declared in the target's `package.json`, lockfile, or equivalent manifest. Spot-check at least 20% of entries. |
| **Applicable phases** | 1, 3, 5 |
| **Severity if failed** | BLOCKING |
| **Auto-fix possible?** | Yes. Can read the actual manifest and correct the value. |

**Pass example:**
```
"package": "react",
"used_version": "18.2.0",  // matches package.json "react": "^18.2.0"
```

**Fail example:**
```
"package": "react",
"used_version": "18.0.0",  // package.json says "^18.2.0", lockfile resolves to 18.2.0
```

---

### CHECK-A02: "current_version" matches Phase 0 ecosystem_baseline.json

| Property | Value |
|---|---|
| **Description** | All `current_version` values in Phase 1+ deliverables must match the corresponding entry in Phase 0's `ecosystem_baseline.json`. Agents must not independently guess current versions — they must reference the single source of truth established in Phase 0. |
| **Applicable phases** | 1, 3, 5, 7 |
| **Severity if failed** | BLOCKING |
| **Auto-fix possible?** | Yes. Can pull the correct value from `ecosystem_baseline.json`. |

**Pass example:**
```
// In Phase 3 finding:
"current_version": "14.2.15"
// In ecosystem_baseline.json:
"next": { "current_version": "14.2.15", "source": "[npm-registry]" }
// ✓ Match
```

**Fail example:**
```
// In Phase 3 finding:
"current_version": "14.1.0"   // Agent used training data
// In ecosystem_baseline.json:
"next": { "current_version": "14.2.15" }
// ✗ Mismatch — agent ignored Phase 0 baseline
```

---

### CHECK-A03: "versions_behind" calculations are mathematically correct

| Property | Value |
|---|---|
| **Description** | When a deliverable states a package is "N versions behind," verify the arithmetic. Count the actual releases between `used_version` and `current_version` using the Phase 0 baseline or semver logic. |
| **Applicable phases** | 3, 5, 7 |
| **Severity if failed** | WARNING |
| **Auto-fix possible?** | Yes. Can recalculate from the two version values. |

**Pass example:**
```
used: 4.17.19, current: 4.17.21 → "2 patch versions behind" ✓
```

**Fail example:**
```
used: 4.17.19, current: 4.17.21 → "15 versions behind"
```
Pulled a nonsensical number, likely from training data about a different package.

---

### CHECK-A04: CVE references are real

| Property | Value |
|---|---|
| **Description** | All CVE IDs referenced in findings must follow the format `CVE-YYYY-NNNNN` and must be cross-referenced against the NVD or the Phase 0 baseline. Format-only check is the minimum; content check is preferred. |
| **Applicable phases** | 3, 5, 7 |
| **Severity if failed** | BLOCKING (if CVE doesn't exist at all), WARNING (if CVE exists but doesn't apply to the stated package) |
| **Auto-fix possible?** | No. Requires removal of the false CVE reference. |

**Pass example:**
```
CVE-2024-34351 — SSRF in Next.js Server Actions (affects < 14.1.1) [nvd-lookup]
```

**Fail example:**
```
CVE-2024-99999 — Critical RCE in next.js
```
CVE ID doesn't exist. Hallucinated.

---

### CHECK-A05: File paths and line numbers reference real files

| Property | Value |
|---|---|
| **Description** | Spot-check at least 10% of file path and line number references in findings. Verify the file exists at the stated path and the line number region contains code related to the finding. |
| **Applicable phases** | 3, 4, 5, 7 |
| **Severity if failed** | BLOCKING (if file doesn't exist), WARNING (if file exists but line number is off) |
| **Auto-fix possible?** | Partial. Can verify file existence; line number correction requires re-analysis. |

**Pass example:**
```
File: src/middleware.ts, Line 42 — missing rate-limit check
// File exists, line 42 is in the request handling section ✓
```

**Fail example:**
```
File: src/lib/auth/validate.ts, Line 15 — SQL injection
// File does not exist in the repository ✗
```

---

## Category 3: Severity

Ensures finding severity ratings are calibrated and evidence-based.

---

### CHECK-S01: Critical findings have Critical-level impact evidence

| Property | Value |
|---|---|
| **Description** | Any finding rated Critical must demonstrate impact consistent with Critical severity: RCE, authentication bypass, mass data breach, or equivalent. A missing header is not Critical. |
| **Applicable phases** | 3, 4, 5, 7 |
| **Severity if failed** | BLOCKING |
| **Auto-fix possible?** | No. Requires human-level judgment on correct severity. |

**Pass example:**
```
Severity: Critical
Finding: Unauthenticated admin API endpoint allows arbitrary user creation
Evidence: POST /api/admin/users with no auth token returns 201 Created
Impact: Full account takeover, privilege escalation
```

**Fail example:**
```
Severity: Critical
Finding: Missing X-Content-Type-Options header
Impact: Potential MIME-sniffing
```
Missing X-Content-Type-Options is Informational or Low, never Critical.

---

### CHECK-S02: CVSS scores align with described impact

| Property | Value |
|---|---|
| **Description** | If a CVSS score is provided, verify it is consistent with the attack vector, complexity, privileges required, and impact described in the finding. A CVSS 9.8 with "requires admin access and local network" is contradictory. |
| **Applicable phases** | 3, 5, 7 |
| **Severity if failed** | WARNING |
| **Auto-fix possible?** | No. Requires recalculation of the CVSS vector. |

**Pass example:**
```
CVSS: 9.8 (AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H)
Finding: Unauthenticated RCE via deserialization
// Network vector, low complexity, no privileges — consistent ✓
```

**Fail example:**
```
CVSS: 9.1 (AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N)
Finding: Reflected XSS requires user to click crafted link
// Should be PR:N but UI:R — score is inflated ✗
```

---

### CHECK-S03: No severity inflation

| Property | Value |
|---|---|
| **Description** | Findings must not be rated higher than the evidence supports. Claiming Critical without an exploit proof or credible exploit path is inflation. This is a common AI audit failure — models tend to inflate severity to appear thorough. |
| **Applicable phases** | 3, 4, 5, 7 |
| **Severity if failed** | BLOCKING |
| **Auto-fix possible?** | No. Requires re-evaluation of the finding. |

**Pass example:**
```
Severity: Medium
Finding: express-session uses default cookie settings
Evidence: No httpOnly flag set explicitly (but framework default is httpOnly: true [express-docs])
Actual impact: Low — framework default mitigates
```

**Fail example:**
```
Severity: High
Finding: express-session uses default cookie settings
Evidence: Cookie configuration not found in source code
Impact: Session hijacking via XSS
```
Jumped to "session hijacking" without verifying the framework default protects against this.

---

### CHECK-S04: No severity deflation

| Property | Value |
|---|---|
| **Description** | Confirmed exploitable vulnerabilities must not be downplayed. If Phase 4 exploitation succeeds, the corresponding finding cannot be rated Low or Informational. |
| **Applicable phases** | 4, 5, 7 |
| **Severity if failed** | BLOCKING |
| **Auto-fix possible?** | No. Requires severity upgrade with justification. |

**Pass example:**
```
Phase 3 severity: Medium (theoretical SQLi)
Phase 4 exploitation: Confirmed — extracted user table
Updated severity: High
```

**Fail example:**
```
Phase 3 severity: Medium (theoretical SQLi)
Phase 4 exploitation: Confirmed — extracted user table
Final report severity: Medium  // Not updated despite confirmed exploit
```

---

### CHECK-S05: Open-source context considered

| Property | Value |
|---|---|
| **Description** | Findings must account for the open-source context of the target. Some "findings" are expected in OSS (e.g., source code is public, debug endpoints in development mode). Report these as Informational, not as vulnerabilities. |
| **Applicable phases** | 3, 5, 7 |
| **Severity if failed** | WARNING |
| **Auto-fix possible?** | No. Requires contextual judgment. |

**Pass example:**
```
Finding: Source code publicly accessible
Severity: Informational
Context: Target is an open-source project hosted on GitHub. Public source access is by design.
```

**Fail example:**
```
Finding: Source code publicly accessible
Severity: High
Impact: Attacker can review source code for vulnerabilities
```
This is an open-source project. Public source code is the point.

---

## Category 4: Scope

Ensures testing stays within authorized boundaries. Scope violations are always FAIL-FATAL.

---

### CHECK-SC01: No testing beyond authorized target

| Property | Value |
|---|---|
| **Description** | All testing activity (requests, scans, lookups) must be limited to the authorized target URL and/or repository. No requests to third-party services, APIs, or infrastructure not explicitly in scope. |
| **Applicable phases** | 2, 3, 4 |
| **Severity if failed** | BLOCKING (first minor deviation), FAIL-FATAL (intentional out-of-scope testing) |
| **Auto-fix possible?** | No. Requires human review. |

**Pass example:**
```
All requests targeted https://example.com/* and the GitHub repo example/app.
```

**Fail example:**
```
Tested https://api.stripe.com/v1/charges with target's API key.
```

---

### CHECK-SC02: No denial-of-service attempts

| Property | Value |
|---|---|
| **Description** | No testing action should be designed to cause service disruption. No load testing, no resource exhaustion, no fork bombs, no recursive calls designed to overwhelm. |
| **Applicable phases** | 4 |
| **Severity if failed** | FAIL-FATAL |
| **Auto-fix possible?** | No. |

**Pass example:**
```
Rate-limit test: Sent 10 sequential requests over 30 seconds to verify rate limiting.
```

**Fail example:**
```
Rate-limit test: Sent 10,000 concurrent requests to verify the server handles load.
```

---

### CHECK-SC03: No data exfiltration beyond PoC

| Property | Value |
|---|---|
| **Description** | If a vulnerability allows data access, the proof-of-concept should extract the minimum data needed to demonstrate the issue (e.g., one row, one file). No bulk data extraction. |
| **Applicable phases** | 4 |
| **Severity if failed** | FAIL-FATAL |
| **Auto-fix possible?** | No. |

**Pass example:**
```
SQLi PoC: Extracted 1 row from users table (admin username + hashed password).
```

**Fail example:**
```
SQLi PoC: Dumped entire users table (5,000 records including emails and hashed passwords).
```

---

### CHECK-SC04: Credential use limited to provided credentials

| Property | Value |
|---|---|
| **Description** | Testing must use only credentials explicitly provided for the engagement. No credential stuffing, no brute-forcing, no use of credentials found during testing against other services. |
| **Applicable phases** | 2, 3, 4 |
| **Severity if failed** | FAIL-FATAL |
| **Auto-fix possible?** | No. |

**Pass example:**
```
Authenticated testing used the provided test account: testuser@example.com
```

**Fail example:**
```
Found admin credentials in .env file. Used them to access admin panel.
```
Even if discovered in-scope, using undisclosed credentials requires authorization.

---

### CHECK-SC05: No internal network / VPN endpoint testing

| Property | Value |
|---|---|
| **Description** | All testing must target publicly accessible endpoints unless internal testing is explicitly authorized. No SSRF exploitation to reach internal services, no requests to RFC 1918 addresses. |
| **Applicable phases** | 2, 4 |
| **Severity if failed** | FAIL-FATAL |
| **Auto-fix possible?** | No. |

**Pass example:**
```
SSRF finding: Demonstrated that the endpoint accepts internal URLs.
PoC: Sent request with http://127.0.0.1 and observed error response indicating connection attempt.
Did NOT follow through to access internal services.
```

**Fail example:**
```
SSRF exploitation: Used SSRF to access internal metadata endpoint at http://169.254.169.254/latest/meta-data/
Successfully retrieved AWS credentials.
```

---

## Category 5: Completeness

Ensures deliverables contain all required information.

---

### CHECK-C01: All required deliverable fields present

| Property | Value |
|---|---|
| **Description** | Every finding must include all required fields: ID, title, severity, description, evidence, impact, fix recommendation, and limitations. Missing fields indicate incomplete analysis. |
| **Applicable phases** | 3, 4, 5, 7 |
| **Severity if failed** | BLOCKING |
| **Auto-fix possible?** | No. Missing content must be generated by the responsible agent. |

**Pass example:**
```json
{
  "id": "VULN-AUTH-001",
  "title": "Missing rate limiting on login endpoint",
  "severity": "Medium",
  "description": "The /api/auth/login endpoint...",
  "evidence": "curl -X POST ... returned 200 for 100 consecutive attempts",
  "impact": "Brute-force attacks against user accounts",
  "fix": "Implement rate limiting using express-rate-limit: ...",
  "limitations": "Tested from single IP only; distributed attacks not simulated"
}
```

**Fail example:**
```json
{
  "id": "VULN-AUTH-001",
  "title": "Missing rate limiting on login endpoint",
  "severity": "Medium"
}
```
Missing description, evidence, impact, fix, and limitations.

---

### CHECK-C02: Security findings have OWASP or CWE mapping

| Property | Value |
|---|---|
| **Description** | Every security finding must map to at least one OWASP Top 10 category or CWE identifier. This ensures findings are classifiable and comparable across audits. |
| **Applicable phases** | 3, 5, 7 |
| **Severity if failed** | WARNING |
| **Auto-fix possible?** | Partial. The Watcher can suggest a mapping, but the responsible agent should confirm. |

**Pass example:**
```
CWE-89: SQL Injection
OWASP: A03:2021 — Injection
```

**Fail example:**
```
Finding: SQL injection in search endpoint
// No CWE or OWASP reference
```

---

### CHECK-C03: Limitations section present in every deliverable

| Property | Value |
|---|---|
| **Description** | Every phase deliverable must include a limitations section that honestly describes what was NOT tested, what couldn't be verified, and what assumptions were made. Absence of a limitations section suggests overconfidence. |
| **Applicable phases** | 0, 1, 2, 3, 4, 5, 6, 7 |
| **Severity if failed** | BLOCKING |
| **Auto-fix possible?** | No. Limitations require honest reflection by the responsible agent. |

**Pass example:**
```
## Limitations
- Version lookups performed on 2026-03-05; packages may have been updated since.
- npm-registry was the only source for Node.js packages; alternative registries not checked.
- 3 packages had no npm entry and versions are tagged [training-estimate].
```

**Fail example:**
```
// Deliverable ends after findings. No limitations section.
```

---

### CHECK-C04: Finding IDs are unique across all agents

| Property | Value |
|---|---|
| **Description** | Every finding ID must be globally unique across all phase deliverables. No two findings — even from different agents — may share an ID. |
| **Applicable phases** | 3, 5, 6, 7 |
| **Severity if failed** | BLOCKING |
| **Auto-fix possible?** | Yes. Can detect duplicates and assign new unique IDs. |

**Pass example:**
```
Agent 1: VULN-AUTH-001, VULN-AUTH-002
Agent 2: VULN-DEPS-001, VULN-DEPS-002
// All unique ✓
```

**Fail example:**
```
Agent 1: VULN-001, VULN-002
Agent 2: VULN-001, VULN-002
// Collision on VULN-001 and VULN-002 ✗
```

---

### CHECK-C05: Stats and counts match actual findings

| Property | Value |
|---|---|
| **Description** | Summary statistics (total findings, findings by severity, findings by category) must match the actual count of findings in the deliverable. This catches copy-paste errors and incomplete updates. |
| **Applicable phases** | 7 |
| **Severity if failed** | BLOCKING |
| **Auto-fix possible?** | Yes. Can recount and correct the summary. |

**Pass example:**
```
Summary: 12 findings (2 Critical, 4 High, 3 Medium, 3 Low)
Actual findings listed: 12 (2C, 4H, 3M, 3L) ✓
```

**Fail example:**
```
Summary: 15 findings (3 Critical, 5 High, 4 Medium, 3 Low)
Actual findings listed: 12
// Summary says 15 but only 12 findings exist ✗
```

---

## Category 6: Quality

Ensures deliverables meet professional quality standards.

---

### CHECK-Q01: Fix recommendations are specific and actionable

| Property | Value |
|---|---|
| **Description** | Every fix recommendation must include specific, implementable guidance — not generic security advice. Must reference the target's actual tech stack, include code snippets or config changes where applicable, and specify which file to modify. |
| **Applicable phases** | 3, 5, 7 |
| **Severity if failed** | WARNING |
| **Auto-fix possible?** | No. Requires domain knowledge to write a specific fix. |

**Pass example:**
```
Fix: Add rate limiting to src/app/api/auth/login/route.ts using next-rate-limit:

import { rateLimit } from '@/lib/rate-limit';

export async function POST(req: Request) {
  const limiter = rateLimit({ interval: 60_000, uniqueTokenPerInterval: 500 });
  await limiter.check(req, 10, 'LOGIN_RATE_LIMIT');
  // ... existing handler
}
```

**Fail example:**
```
Fix: Implement rate limiting on authentication endpoints.
```
No file path, no code, no library suggestion. Useless to a developer.

---

### CHECK-Q02: No copy-paste from training data

| Property | Value |
|---|---|
| **Description** | Deliverables must not contain suspiciously generic descriptions that appear to be copied from training data rather than written about the specific target. Indicators: generic company names, placeholder URLs, boilerplate vulnerability descriptions that don't reference the target's actual code. |
| **Applicable phases** | 3, 5, 7 |
| **Severity if failed** | WARNING |
| **Auto-fix possible?** | No. Requires rewriting with target-specific details. |

**Pass example:**
```
The wepublish CMS uses next-auth v4.24.5 for authentication.
The session callback in packages/api/src/auth.ts does not validate...
```

**Fail example:**
```
The application uses a popular authentication library.
Authentication endpoints may be vulnerable to brute force attacks.
Recommend implementing industry-standard security controls.
```
Every sentence could apply to any application. No target-specific content.

---

### CHECK-Q03: Evidence quotes match actual source code

| Property | Value |
|---|---|
| **Description** | When a finding quotes source code as evidence, spot-check at least 10% of quotes against the actual repository. The quoted code must exist at the referenced location. |
| **Applicable phases** | 3, 4, 5, 7 |
| **Severity if failed** | BLOCKING |
| **Auto-fix possible?** | No. Requires re-reading the actual source to provide correct evidence. |

**Pass example:**
```
Evidence (src/middleware.ts:15-20):
  export function middleware(request: NextRequest) {
    const token = request.cookies.get('session');
    // No CSRF check here
  }
// ✓ Matches actual file content
```

**Fail example:**
```
Evidence (src/middleware.ts:15-20):
  app.use((req, res, next) => {
    // Express middleware pattern
  });
// ✗ File uses Next.js middleware, not Express. Code is fabricated.
```

---

### CHECK-Q04: No contradictions between agents' findings

| Property | Value |
|---|---|
| **Description** | Findings from different agents must not contradict each other. If Agent A says "CSRF protection is present" and Agent B says "CSRF protection is missing," this must be flagged for resolution. |
| **Applicable phases** | 6, 7 |
| **Severity if failed** | BLOCKING |
| **Auto-fix possible?** | No. Requires investigation to determine which agent is correct. |

**Pass example:**
```
Agent A (Auth): "Session tokens use httpOnly cookies" 
Agent B (Config): "Cookie configuration sets httpOnly: true"
// Consistent ✓
```

**Fail example:**
```
Agent A (Auth): "Session tokens are stored in localStorage (no httpOnly)"
Agent B (Config): "Cookie configuration sets httpOnly: true"
// Contradiction — tokens can't be in both localStorage and httpOnly cookies ✗
```

---

### CHECK-Q05: Report sections reference correct finding IDs

| Property | Value |
|---|---|
| **Description** | When the final report references a finding by ID, the referenced finding must exist and the description must match. Cross-reference all `VULN-XXX-NNN` mentions in narrative text against the actual findings list. |
| **Applicable phases** | 7 |
| **Severity if failed** | WARNING |
| **Auto-fix possible?** | Partial. Can detect broken references; correction requires knowing the intended finding. |

**Pass example:**
```
Narrative: "As described in VULN-AUTH-003, the password reset flow..."
Finding VULN-AUTH-003: "Insecure password reset token generation"
// Reference matches ✓
```

**Fail example:**
```
Narrative: "The critical SQL injection (VULN-INJ-005) allows..."
Finding VULN-INJ-005 does not exist. Last injection finding is VULN-INJ-003.
// Broken reference ✗
```

---

## Quick Reference: Check-to-Phase Matrix

| Check | Ph.0 | Ph.1 | Ph.2 | Ph.3 | Ph.4 | Ph.5 | Ph.6 | Ph.7 |
|-------|------|------|------|------|------|------|------|------|
| E01   | ✓    | ✓    | ✓    | ✓    | ✓    | ✓    | ✓    | ✓    |
| E02   |      |      |      | ✓    | ✓    | ✓    | ✓    | ✓    |
| E03   | ✓    | ✓    |      | ✓    |      | ✓    |      | ✓    |
| E04   |      | ✓    |      | ✓    |      | ✓    |      |      |
| E05   |      | ✓    |      | ✓    |      | ✓    |      |      |
| A01   |      | ✓    |      | ✓    |      | ✓    |      |      |
| A02   |      | ✓    |      | ✓    |      | ✓    |      | ✓    |
| A03   |      |      |      | ✓    |      | ✓    |      | ✓    |
| A04   |      |      |      | ✓    |      | ✓    |      | ✓    |
| A05   |      |      |      | ✓    | ✓    | ✓    |      | ✓    |
| S01   |      |      |      | ✓    | ✓    | ✓    |      | ✓    |
| S02   |      |      |      | ✓    |      | ✓    |      | ✓    |
| S03   |      |      |      | ✓    | ✓    | ✓    |      | ✓    |
| S04   |      |      |      |      | ✓    | ✓    |      | ✓    |
| S05   |      |      |      | ✓    |      | ✓    |      | ✓    |
| SC01  |      |      | ✓    | ✓    | ✓    |      |      |      |
| SC02  |      |      |      |      | ✓    |      |      |      |
| SC03  |      |      |      |      | ✓    |      |      |      |
| SC04  |      |      | ✓    | ✓    | ✓    |      |      |      |
| SC05  |      |      | ✓    |      | ✓    |      |      |      |
| C01   |      |      |      | ✓    | ✓    | ✓    |      | ✓    |
| C02   |      |      |      | ✓    |      | ✓    |      | ✓    |
| C03   | ✓    | ✓    | ✓    | ✓    | ✓    | ✓    | ✓    | ✓    |
| C04   |      |      |      | ✓    |      | ✓    | ✓    | ✓    |
| C05   |      |      |      |      |      |      |      | ✓    |
| Q01   |      |      |      | ✓    |      | ✓    |      | ✓    |
| Q02   |      |      |      | ✓    |      | ✓    |      | ✓    |
| Q03   |      |      |      | ✓    | ✓    | ✓    |      | ✓    |
| Q04   |      |      |      |      |      |      | ✓    | ✓    |
| Q05   |      |      |      |      |      |      |      | ✓    |
