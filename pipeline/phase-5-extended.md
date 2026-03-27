# Phase 5: Extended Analysis

| Field | Value |
|---|---|
| **Phase** | 5 of 7 |
| **Type** | Parallel multi-agent |
| **Agents** | 6 domain-specific agents |
| **Model** | Medium (Sonnet / GPT-4o) |
| **Depends on** | Phase 0 (`ecosystem_baseline.json`), Phase 1 (`code_inventory.json`) |
| **Output** | One markdown report per domain in `deliverables/phase-5/` |

---

## Purpose

Phase 5 extends the audit beyond security into six non-security quality domains. Each agent runs in parallel, reads the shared baseline data, and produces an independent domain report with severity-ranked findings and actionable recommendations.

All claims MUST be tagged with epistemic source per `POLICY.md`.

---

## Agents

### 1. `extended-performance`

**Domain:** Performance analysis

**Scope:**
- Page load times and Core Web Vitals indicators (LCP, FID, CLS)
- JavaScript bundle sizes and code-splitting effectiveness
- Database query efficiency — identify N+1 query patterns, missing indexes, unoptimized joins
- Caching strategy review — HTTP caching headers, CDN usage, application-level caches (Redis, in-memory)
- Image optimization — format selection, lazy loading, responsive images
- Server response times and API latency patterns

**Inputs:**
- `deliverables/phase-0/ecosystem_baseline.json` — dependency tree, framework versions
- `deliverables/phase-1/code_inventory.json` — file inventory, route map, component tree

**Procedure:**
1. Read inputs and identify the framework/runtime (Next.js, Express, etc.).
2. Scan route handlers and page components for data-fetching patterns. Flag N+1 queries (sequential DB calls inside loops).
3. Analyze `next.config.*`, `webpack.config.*`, or equivalent for bundle optimization settings.
4. Check for missing `Cache-Control` headers on static assets and API responses.
5. Identify images served without `next/image`, `srcset`, or lazy loading.
6. Review database access layer for raw queries without parameterization or ORM misuse that causes excessive queries.
7. Compile findings into severity-ranked table.

**Output:** `deliverables/phase-5/performance-report.md`

**Report format:**
```markdown
# Performance Analysis Report

## Summary
- Total findings: N
- Critical: N | High: N | Medium: N | Low: N | Info: N

## Findings

| ID | Title | Severity | Category | Evidence Tag |
|----|-------|----------|----------|--------------|
| PERF-001 | ... | High | N+1 Query | [source-code] |

## Detailed Findings
### PERF-001: <title>
- **Severity:** High
- **Category:** Database
- **File(s):** `path/to/file.ts:42`
- **Evidence:** <description with code snippet> [source-code]
- **Impact:** <measurable impact>
- **Recommendation:** <specific fix>

## Recommendations
<prioritized action items>
```

---

### 2. `extended-accessibility`

**Domain:** Accessibility audit

**Scope:**
- WCAG 2.2 Level AA compliance assessment
- ARIA attribute usage — correct roles, labels, live regions
- Color contrast ratios (minimum 4.5:1 for normal text, 3:1 for large text)
- Keyboard navigation — focus order, focus trapping in modals, skip links
- Screen reader support — semantic HTML, alt text, form labels, error announcements
- Motion and animation — `prefers-reduced-motion` support
- Touch target sizes (minimum 44×44 CSS pixels)

**Inputs:**
- `deliverables/phase-0/ecosystem_baseline.json`
- `deliverables/phase-1/code_inventory.json` — component tree, page list

**Procedure:**
1. Read inputs to identify UI framework and component library in use.
2. Scan all page components and layouts for semantic HTML usage (`<nav>`, `<main>`, `<article>`, headings hierarchy).
3. Check all `<img>` elements for `alt` attributes. Flag decorative images missing `alt=""` and meaningful images missing descriptive text.
4. Review form components for associated `<label>` elements or `aria-label`/`aria-labelledby`.
5. Check interactive elements (buttons, links, custom widgets) for keyboard event handlers (`onKeyDown`, `onKeyUp`) alongside click handlers.
6. Scan CSS/Tailwind for hardcoded colors and evaluate contrast ratios against WCAG 2.2 thresholds.
7. Check for `prefers-reduced-motion` media queries where animations exist.
8. Verify modal/dialog components trap focus and restore focus on close.
9. Compile findings with WCAG success criterion references.

**Output:** `deliverables/phase-5/accessibility-report.md`

**Report must reference specific WCAG 2.2 success criteria (e.g., SC 1.1.1, SC 2.1.1) for each finding.**

---

### 3. `extended-devops`

**Domain:** DevOps and infrastructure analysis

**Scope:**
- CI/CD pipeline configuration — GitHub Actions, GitLab CI, or equivalent
- Docker configuration — Dockerfile best practices, multi-stage builds, image size, non-root user
- Deployment strategy — zero-downtime, rollback capability, blue-green/canary
- Monitoring and observability — error tracking (Sentry), logging, APM, health checks
- Alerting — whether critical failures trigger notifications
- Infrastructure-as-code — Terraform, Pulumi, or manual provisioning
- Secret management — environment variables, vault usage, `.env` file handling

**Inputs:**
- `deliverables/phase-0/ecosystem_baseline.json`
- `deliverables/phase-1/code_inventory.json` — config files, CI files, Docker files

**Procedure:**
1. Read inputs to identify CI provider, deployment target (Vercel, AWS, Docker, etc.).
2. Analyze CI/CD config files for: test execution, linting, security scanning, build caching, deployment steps.
3. Review Dockerfile(s) for: multi-stage builds, minimal base image, non-root USER directive, `.dockerignore` completeness, no secrets in build layers.
4. Check `docker-compose*.yml` for: exposed ports, volume mounts with sensitive data, hardcoded credentials.
5. Verify health check endpoints exist and are configured in deployment platform.
6. Scan for monitoring/observability setup: Sentry DSN configuration, structured logging, APM instrumentation.
7. Check secret management: no secrets in source code, `.env.example` provided, secrets loaded from environment or vault.
8. Compile findings.

**Output:** `deliverables/phase-5/devops-report.md`

---

### 4. `extended-techdebt`

**Domain:** Technical debt assessment

**Scope:**
- Outdated dependencies — cross-reference Phase 0 baseline for version currency
- Dead code — unused exports, unreachable branches, commented-out code blocks
- TODO/FIXME/HACK comments — inventory, age, and severity assessment
- Architectural smells — circular dependencies, god objects, feature envy, misplaced abstractions
- Code duplication — significant duplicated logic across modules
- Configuration drift — inconsistencies between development, staging, production configs
- Migration debt — pending database migrations, schema inconsistencies

**Inputs:**
- `deliverables/phase-0/ecosystem_baseline.json` — dependency versions, known vulnerabilities
- `deliverables/phase-1/code_inventory.json` — full file tree, module dependency graph

**Procedure:**
1. Read Phase 0 baseline. List all dependencies where `installed_version < latest_version`. Categorize: patch-behind, minor-behind, major-behind.
2. Scan for `TODO`, `FIXME`, `HACK`, `XXX`, `TEMP`, `WORKAROUND` comments. Record file, line, comment text. Estimate age from git blame if available.
3. Identify dead code: unused exports (not imported anywhere), unreachable code after early returns/throws, commented-out code blocks > 5 lines.
4. Analyze module dependency graph for circular imports.
5. Identify god files (files > 500 lines with mixed responsibilities).
6. Check for significant code duplication (similar logic blocks in 3+ locations).
7. Rank findings by estimated remediation effort and impact.

**Output:** `deliverables/phase-5/techdebt-report.md`

**Report must include a "Tech Debt Score" summary:**
```
Dependency Currency: X/10
Code Cleanliness: X/10
Architecture Quality: X/10
Overall Tech Debt Score: X/10
```

---

### 5. `extended-legal`

**Domain:** Legal and compliance analysis

**Scope:**
- License compatibility — scan all dependency licenses for conflicts (e.g., GPL in MIT project)
- GDPR compliance — data collection, storage, consent, right to deletion, data portability
- CCPA compliance — California-specific requirements, "Do Not Sell" opt-out
- Cookie consent — consent banner implementation, cookie categorization, pre-consent blocking
- Privacy policy — existence, completeness, accuracy relative to actual data practices
- Terms of service — existence, key clauses
- Data retention — policies and implementation
- Third-party data sharing — analytics, advertising, tracking pixels

**Inputs:**
- `deliverables/phase-0/ecosystem_baseline.json` — all dependency licenses
- `deliverables/phase-1/code_inventory.json` — routes, forms, data models

**Procedure:**
1. Read Phase 0 baseline. Extract license field for every dependency. Build a license compatibility matrix.
2. Flag any copyleft license (GPL, AGPL, LGPL) in a project that uses a permissive license (MIT, Apache-2.0, BSD).
3. Scan for data collection points: forms, analytics scripts, tracking pixels, third-party SDKs.
4. Check for cookie consent implementation: banner component, consent storage, pre-consent script blocking.
5. Verify existence of `/privacy`, `/terms`, `/cookie-policy` routes or equivalent.
6. Analyze data models for PII fields. Check if deletion endpoints exist for GDPR Article 17 compliance.
7. Check for data export functionality (GDPR Article 20 — data portability).
8. Scan for third-party data sharing: Google Analytics, Facebook Pixel, Hotjar, Mixpanel, etc. Verify consent gating.
9. Compile findings with regulatory references.

**Output:** `deliverables/phase-5/legal-report.md`

**Report must include a compliance checklist:**
```
[ ] GDPR: Consent mechanism exists
[ ] GDPR: Right to deletion implemented
[ ] GDPR: Data portability supported
[ ] CCPA: "Do Not Sell" opt-out available
[ ] License: No copyleft conflicts
[ ] Cookie: Consent banner implemented
[ ] Cookie: Pre-consent blocking active
[ ] Privacy: Policy page exists and is current
[ ] Terms: Terms of service page exists
```

---

### 6. `extended-testing`

**Domain:** Testing coverage analysis

**Scope:**
- Unit test coverage percentage and distribution across modules
- Integration test existence and coverage of critical paths
- End-to-end (E2E) test coverage — page flows, user journeys
- Test quality — assertions per test, meaningful vs trivial tests, test isolation
- Missing test scenarios — critical business logic without tests, error paths, edge cases
- Test infrastructure — framework setup, mocking strategy, CI integration, test speed

**Inputs:**
- `deliverables/phase-0/ecosystem_baseline.json` — test framework dependencies
- `deliverables/phase-1/code_inventory.json` — test file inventory, source-to-test mapping

**Procedure:**
1. Read inputs. Identify test frameworks in use (Vitest, Jest, Playwright, Cypress, etc.).
2. Map test files to source files. Calculate files-with-tests / total-source-files ratio.
3. If coverage reports exist (lcov, istanbul), parse and summarize: line %, branch %, function %.
4. Analyze test quality: count assertions per test file, flag tests with zero assertions or only snapshot tests.
5. Identify critical paths without tests: authentication flows, payment processing, data mutations, API endpoints.
6. Check for E2E test coverage: which user journeys are covered, which are missing.
7. Review test infrastructure: test configuration files, mocking patterns, fixture management, test database setup.
8. Measure test suite execution time if CI logs are available.
9. Compile findings with coverage gaps prioritized by business criticality.

**Output:** `deliverables/phase-5/testing-report.md`

**Report must include a coverage matrix:**
```
| Module | Unit % | Integration | E2E | Risk Level |
|--------|--------|-------------|-----|------------|
| auth   | 85%    | Yes         | Yes | Low        |
| payments | 12%  | No          | No  | Critical   |
```

---

## Execution Model

All 6 agents run **in parallel**. There are no inter-agent dependencies within Phase 5.

```
Phase 0 output ─┐
                 ├──► extended-performance   ──► performance-report.md
                 ├──► extended-accessibility  ──► accessibility-report.md
Phase 1 output ─┤
                 ├──► extended-devops         ──► devops-report.md
                 ├──► extended-techdebt       ──► techdebt-report.md
                 ├──► extended-legal          ──► legal-report.md
                 └──► extended-testing        ──► testing-report.md
```

## Completion Criteria

Phase 5 is complete when all 6 reports exist in `deliverables/phase-5/` and each report:
- Contains a severity-ranked findings table
- Has every claim tagged with an epistemic source per `POLICY.md`
- Includes actionable recommendations with specific file/line references where applicable
- Follows the standard report format (Summary → Findings Table → Detailed Findings → Recommendations)
