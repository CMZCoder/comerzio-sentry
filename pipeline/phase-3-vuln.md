# Phase 3: Vulnerability Analysis

| Field              | Value                                                        |
| ------------------ | ------------------------------------------------------------ |
| **Phase**          | 3                                                            |
| **Name**           | Vulnerability Analysis                                       |
| **Agents**         | 5 parallel: `vuln-injection`, `vuln-xss`, `vuln-auth`, `vuln-ssrf`, `vuln-authz` |
| **Model**          | Medium (Sonnet / GPT-4o) — focused, narrow-scope tasks       |
| **Input**          | Phase 0 + Phase 1 + Phase 2 outputs                         |
| **Output**         | `{domain}_findings.json` per agent (5 files total)           |
| **Parallelism**    | Full — all 5 agents run concurrently, zero cross-dependencies |

---

## Purpose

Systematically identify vulnerabilities across five OWASP-aligned security domains. Each agent owns exactly one domain, reads the same shared input (Phases 0–2), and produces an independent findings file. No agent may consume another Phase 3 agent's output.

---

## Shared Input Contract

Every Phase 3 agent receives:

| Source   | Artifact                        | Use                                      |
| -------- | ------------------------------- | ---------------------------------------- |
| Phase 0  | `repo_manifest.json`            | File inventory, tech stack, entry points |
| Phase 1  | `attack_surface.json`           | Endpoints, data flows, trust boundaries  |
| Phase 2  | `arch_analysis.json`            | Architecture patterns, framework config  |
| Phase 2  | `data_flow.json`                | Taint sources, sinks, sanitization nodes |

Agents MUST NOT fetch additional data beyond these artifacts and the source code itself.

---

## Agent Specifications

### 3.1 — Injection Agent (`vuln-injection`)

**Scope**: All injection classes where user-controlled input reaches an interpreter or query engine.

**Checks**:

| Category             | Specific Patterns                                                                 |
| -------------------- | --------------------------------------------------------------------------------- |
| SQL Injection        | Value slots, LIKE clauses, numeric coercion, enum slots, identifier (table/column) slots |
| Command Injection    | Argument injection, piped commands, backtick execution, `$()` subshell contexts   |
| NoSQL Injection      | MongoDB query operator injection (`$gt`, `$ne`), aggregation pipeline manipulation |
| LDAP Injection       | Filter string construction from user input                                        |
| XPath Injection      | XPath query concatenation with untrusted data                                     |
| Template Injection   | Server-Side Template Injection (SSTI) in Jinja2, Handlebars, EJS, Pug, Nunjucks  |
| ORM Injection        | Prisma raw queries, Drizzle `sql` tagged templates, Sequelize literal/replacements |

**Methodology** (for each check):

1. **Trace**: Identify user input source (request param, header, body field, file upload).
2. **Follow**: Walk the data flow from source through any sanitization or validation functions.
3. **Assess sink**: Determine the interpreter/engine the data reaches (SQL engine, shell, template engine).
4. **Match**: Verify that the sanitization applied matches the slot type at the sink. Parameterized queries protect SQL value slots but NOT identifier slots. `shellescape` protects arguments but NOT piped contexts.
5. **Record**: If sanitization is absent or mismatched, emit a finding.

**ID prefix**: `INJ-###`

---

### 3.2 — XSS Agent (`vuln-xss`)

**Scope**: All cross-site scripting vectors where user-controlled data is rendered in a browser context.

**Checks**:

| Category              | Specific Patterns                                                              |
| --------------------- | ------------------------------------------------------------------------------ |
| Reflected XSS         | URL parameters, form inputs, HTTP headers reflected in HTML response body      |
| Stored XSS            | Database-stored user content rendered without context-appropriate escaping      |
| DOM-based XSS         | Client-side JS using `document.location`, `innerHTML`, `outerHTML`, `document.write`, `eval()` |
| Context Mismatch      | Encoding that does not match the output context (HTML body vs. attribute vs. JS string vs. URL) |
| React/Next.js–specific | `dangerouslySetInnerHTML`, unescaped template literals in JSX, SSR hydration mismatches |

**Methodology**:

1. **Taint analysis**: For each user input, trace it to every rendering sink.
2. **Context identification**: Determine the output context at each sink (HTML element content, HTML attribute, JavaScript string, CSS value, URL parameter).
3. **Encoding verification**: Confirm that the encoding applied at the sink matches the context. HTML-entity encoding does NOT protect inside a `<script>` block. URL encoding does NOT protect inside an HTML attribute.
4. **Framework check**: In React/Next.js, JSX auto-escapes text children but does NOT escape `dangerouslySetInnerHTML`, `href` with `javascript:` protocol, or values passed through `style` props.
5. **Record**: Emit a finding for every context where encoding is absent or mismatched.

**ID prefix**: `XSS-###`

---

### 3.3 — Auth Agent (`vuln-auth`)

**Scope**: Authentication mechanisms, session management, and credential handling.

**Checks**:

| Category                | Specific Patterns                                                           |
| ----------------------- | --------------------------------------------------------------------------- |
| Authentication Bypass   | Default credentials, weak password policies, missing MFA enforcement        |
| Session Management      | Token entropy (< 128 bits), missing expiration, no rotation on privilege change, session fixation |
| JWT Vulnerabilities     | Algorithm confusion (`alg: none`, RS256→HS256), missing `exp` claim, weak signing keys (< 256 bits), `kid` injection |
| OAuth / OIDC Flaws      | Open redirect in `redirect_uri`, missing or predictable `state` parameter, missing PKCE for public clients |
| Password Storage        | Hashing algorithm (must be bcrypt/scrypt/argon2), salt presence, iteration count adequacy |
| Account Enumeration     | Timing differences between valid/invalid usernames, distinct error messages for "user not found" vs. "wrong password" |
| Brute Force Protection  | Rate limiting on login endpoints, account lockout thresholds, CAPTCHA triggers |
| Credential Stuffing     | Breached-password checking, IP-based velocity limits, device fingerprinting  |

**Methodology**:

1. Locate all authentication entry points (login, register, password reset, OAuth callbacks, API key validation).
2. For each entry point, verify that the full chain is secure: input validation → credential verification → session issuance → session storage → session termination.
3. Check session tokens for entropy using byte-length analysis and character-set diversity.
4. For JWT: decode header, verify `alg` is explicitly checked server-side (not just trusted from token), verify `exp` is present and enforced.
5. For password storage: locate the hashing call site, verify algorithm and parameters.

**ID prefix**: `AUTH-###`

---

### 3.4 — SSRF Agent (`vuln-ssrf`)

**Scope**: Server-Side Request Forgery — any path where user-controlled input influences an outbound HTTP request made by the server.

**Checks**:

| Category                  | Specific Patterns                                                        |
| ------------------------- | ------------------------------------------------------------------------ |
| Direct SSRF               | User input passed to `fetch()`, `axios`, `got`, `http.request()`, `urllib` |
| URL Validation Bypass     | Missing or weak allowlist, regex bypass via `@` in URL, URL encoding tricks |
| DNS Rebinding             | Time-of-check vs. time-of-use on DNS resolution allowing internal IP resolution |
| Cloud Metadata Access     | Requests to `169.254.169.254`, `metadata.google.internal`, Azure IMDS, ECS task metadata |
| Internal Service Access   | SSRF reaching internal APIs, databases, or admin panels not exposed externally |
| Protocol Smuggling        | `file://`, `gopher://`, `dict://`, `ftp://` handlers accepted by HTTP client |
| Redirect-based SSRF       | Server follows 3xx redirects from external URL to internal IP/hostname   |

**Methodology**:

1. From Phase 2 data-flow output, identify every sink where an outbound HTTP request is constructed.
2. Trace backward to determine if any component of the URL (scheme, host, port, path, query) is user-controlled.
3. Check for URL validation: Is there an allowlist? Does it validate after DNS resolution (not just string matching)?
4. Check redirect behavior: Does the HTTP client follow redirects? If so, does the redirect target get re-validated?
5. Check protocol restrictions: Does the HTTP client restrict to `http://` and `https://` only?
6. For cloud environments: Check if IMDS v2 (token-required) is enforced, or if v1 (open) is accessible.

**ID prefix**: `SSRF-###`

---

### 3.5 — AuthZ Agent (`vuln-authz`)

**Scope**: Authorization and access control — verifying that every operation enforces proper permission checks.

**Checks**:

| Category                        | Specific Patterns                                                       |
| ------------------------------- | ----------------------------------------------------------------------- |
| Horizontal Privilege Escalation | Accessing other users' resources by modifying IDs in requests           |
| Vertical Privilege Escalation   | Accessing admin or elevated functions as a regular user                  |
| Context-based Access Control    | Multi-tenancy isolation, organization boundary enforcement              |
| IDOR                            | Insecure Direct Object References — sequential IDs, predictable UUIDs, unhashed references |
| Missing Function-level AuthZ    | Admin endpoints callable without authentication or role verification    |
| API Authorization               | REST endpoints and GraphQL resolvers missing permission checks          |

**Methodology**:

1. From Phase 1 attack surface, enumerate every endpoint and the expected authorization level.
2. For each endpoint, trace the request handler to determine where (and whether) authorization is checked.
3. Verify that authorization uses the authenticated user's identity — not a user-supplied ID or role claim.
4. For IDOR: check if object references are predictable and if ownership is verified server-side before access.
5. For GraphQL: check every resolver and mutation for authorization middleware, not just the top-level query.
6. For multi-tenant: verify that all database queries are scoped to the authenticated tenant.

**ID prefix**: `AUTHZ-###`

---

## Output Format

Each agent produces a single file: `{domain}_findings.json`.

```json
{
  "agent": "vuln-{domain}",
  "phase": 3,
  "findings": [
    {
      "id": "INJ-001",
      "title": "SQL Injection in search endpoint",
      "severity": "Critical",
      "cvss_estimate": 9.8,
      "owasp": "A03:2021 Injection",
      "cwe": "CWE-89",
      "file": "src/api/search.ts",
      "line": 42,
      "evidence": "User input `req.query.q` passed directly to `db.query()` without parameterization",
      "evidence_tag": "[source-code]",
      "impact": "Full database read/write access",
      "fix": "Use parameterized queries: `db.query('SELECT * FROM items WHERE name = $1', [req.query.q])`",
      "confidence": "high",
      "needs_exploitation": true
    }
  ],
  "stats": {
    "total": 5,
    "critical": 1,
    "high": 2,
    "medium": 1,
    "low": 1
  },
  "limitations": [
    "Could not test runtime behavior without execution environment"
  ]
}
```

### Field definitions

| Field               | Type     | Required | Description                                                                 |
| ------------------- | -------- | -------- | --------------------------------------------------------------------------- |
| `id`                | string   | Yes      | Unique ID: `{PREFIX}-{###}` (e.g., `INJ-001`, `XSS-003`)                   |
| `title`             | string   | Yes      | One-line human-readable summary                                             |
| `severity`          | enum     | Yes      | `Critical` / `High` / `Medium` / `Low` / `Informational`                   |
| `cvss_estimate`     | float    | Yes      | CVSS v3.1 base score estimate (0.0–10.0)                                   |
| `owasp`             | string   | Yes      | OWASP Top 10 2021 category (e.g., `A03:2021 Injection`)                    |
| `cwe`               | string   | Yes      | CWE identifier (e.g., `CWE-89`)                                            |
| `file`              | string   | Yes      | Relative path to the affected source file                                   |
| `line`              | int      | Yes      | Line number of the vulnerable code                                          |
| `evidence`          | string   | Yes      | Detailed description of the vulnerability with code references              |
| `evidence_tag`      | string   | Yes      | Evidence provenance: `[source-code]`, `[config]`, `[dependency]`, `[inferred]` |
| `impact`            | string   | Yes      | Business/technical impact if exploited                                      |
| `fix`               | string   | Yes      | Specific remediation with code example where possible                       |
| `confidence`        | enum     | Yes      | `high` / `medium` / `low`                                                  |
| `needs_exploitation`| boolean  | Yes      | `true` if the finding should be verified in Phase 4                         |

---

## Agent Coordination Rules

1. **Full parallelism**: All 5 agents launch simultaneously. No agent waits for another Phase 3 agent.
2. **No cross-dependency**: No agent may read or reference another Phase 3 agent's output. Each agent operates on Phase 0+1+2 artifacts and source code only.
3. **Independent failure**: If one agent fails or times out, the remaining 4 continue. Failed agents are retried independently.
4. **Dedup at merge**: The orchestrator deduplicates findings across agents after all complete (e.g., an auth bypass found by both `vuln-auth` and `vuln-authz` is merged with the higher-confidence version retained).
5. **Exploitation queue**: Findings with `needs_exploitation: true` are forwarded to Phase 4 agents in the matching domain.

---

## Severity Classification Guide

| Severity       | CVSS Range | Criteria                                                        |
| -------------- | ---------- | --------------------------------------------------------------- |
| Critical       | 9.0–10.0   | Remote code execution, full database access, authentication bypass affecting all users |
| High           | 7.0–8.9    | Significant data exposure, privilege escalation, stored XSS in high-traffic areas |
| Medium         | 4.0–6.9    | Limited data exposure, reflected XSS requiring user interaction, IDOR with limited scope |
| Low            | 0.1–3.9    | Information disclosure with minimal impact, theoretical attacks with high prerequisites |
| Informational  | 0.0        | Best-practice deviations, defense-in-depth recommendations       |

---

## Agent-Specific Notes

- **`vuln-injection`**: Pay special attention to ORM-specific patterns. Prisma's `$queryRaw` and `$executeRaw` bypass the query builder's parameterization. Drizzle's `sql` template tag is safe, but string concatenation inside it is not.
- **`vuln-xss`**: In Next.js App Router, Server Components do not run client-side JS, so DOM-XSS only applies to Client Components (`"use client"`). Check `getServerSideProps` / `generateMetadata` return values that flow into HTML.
- **`vuln-auth`**: If the target uses NextAuth.js / Auth.js, check the provider configuration, callback functions, and session strategy specifically.
- **`vuln-ssrf`**: Image proxy endpoints, webhook URL configuration, and URL preview/unfurl features are the highest-priority sinks.
- **`vuln-authz`**: In tRPC or Next.js API routes, check that middleware-based auth is applied consistently — a single unprotected procedure is sufficient for escalation.
