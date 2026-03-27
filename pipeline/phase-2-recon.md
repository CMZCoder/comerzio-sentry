# Phase 2: Reconnaissance (Web/Surface Analysis)

> **Pipeline position**: 2 (runs after Phase 0 and Phase 1)
> **Agent name**: `recon-agent`
> **Model recommendation**: Large (Opus / GPT-4 / Gemini Pro) — needs reasoning for attack surface classification and risk assessment
> **Estimated tokens**: 50k–150k depending on surface area
> **Internet required**: Yes (testing live endpoints)
> **Target URL required**: Yes

---

## Purpose

Map the **external attack surface** of the target application by analyzing publicly accessible endpoints, server configurations, and information disclosure points.

Phase 2 bridges the gap between static code understanding (Phase 1) and active security testing (Phase 4). It identifies what an external attacker can see and interact with — without modifying any data or causing service disruption.

---

## Inputs

| Input | Source | Required |
|-------|--------|----------|
| `ecosystem_baseline.json` | Phase 0 output | Yes |
| `code_inventory.json` | Phase 1 output | Yes |
| `tech_stack.md` | Phase 1 output | Recommended |
| Target URL (production or staging) | User-provided | Yes |
| Scope boundaries | `POLICY.md` or user-defined | Yes |

---

## Scope Enforcement

**MANDATORY**: Before executing ANY task in this phase, the agent MUST verify scope boundaries.

### Allowed:
- Requesting publicly accessible URLs (GET, HEAD, OPTIONS)
- Reading HTTP response headers
- Analyzing publicly served content (HTML, JS, CSS, images)
- Checking SSL/TLS certificate details
- Testing for the presence (not exploitation) of common misconfigurations
- Following links within the target domain

### NOT Allowed:
- Any POST/PUT/DELETE requests that modify data
- Denial-of-service testing (flood, slowloris, etc.)
- Brute-force attacks on login endpoints
- Credential stuffing or password spraying
- Data exfiltration attempts
- Testing endpoints outside the defined scope
- Accessing non-public endpoints discovered via Phase 1 code analysis (unless they're also publicly accessible)
- Social engineering

### Scope definition format:
```json
{
  "target_urls": ["https://example.com"],
  "in_scope_domains": ["example.com", "*.example.com"],
  "out_of_scope": ["api.stripe.com", "*.google.com", "any third-party domains"],
  "allowed_methods": ["GET", "HEAD", "OPTIONS"],
  "rate_limit": "max 10 requests per second",
  "testing_hours": "any (non-destructive only)"
}
```

> [CODEX-NOTE] Codex may have restricted network access. If curl fails against external URLs, document the limitation and produce whatever analysis is possible from Phase 1 source code alone. Mark findings as `[code-inferred]` instead of `[live-tested]`.

> [COPILOT-NOTE] Use browser tools (if available) for screenshots and DOM analysis. Use terminal for curl-based header checks. If running in a restricted environment, fall back to analyzing the codebase's response headers as configured in code.

> [GENERIC-NOTE] This phase requires network access to the target URL. If the target is not reachable (e.g., localhost-only, VPN-required), document the blocker and extract whatever surface information is available from Phase 1's code analysis. Tag all such findings as `[code-inferred]`.

---

## Tasks

### Task 2.1 — URL Discovery

Map all discoverable URLs and entry points on the target domain.

#### Methods (in order):

**1. Sitemap parsing**:
```bash
# Check for XML sitemap
curl -sI "${TARGET_URL}/sitemap.xml" | head -5
curl -s "${TARGET_URL}/sitemap.xml" | grep -oP '<loc>\K[^<]+' | head -50

# Sitemap index (may reference multiple sitemaps)
curl -s "${TARGET_URL}/sitemap.xml" | grep -oP '<sitemap>.*?<loc>\K[^<]+' | while read url; do
  curl -s "$url" | grep -oP '<loc>\K[^<]+'
done
```

**2. Robots.txt analysis**:
```bash
curl -s "${TARGET_URL}/robots.txt"
# Note: Disallowed paths are HIGH-VALUE targets — they indicate sensitive areas
# Record disallowed paths but DO NOT test them if out of scope
```

**3. Common path probing**:
```bash
# Check common paths — record status codes, don't attempt exploitation
PATHS=(
  "/admin" "/login" "/register" "/api" "/api/health" "/api/v1"
  "/graphql" "/.env" "/debug" "/status" "/health" "/metrics"
  "/.git/HEAD" "/.well-known/security.txt" "/swagger" "/docs/api"
  "/wp-admin" "/phpmyadmin"  # CMS detection
  "/favicon.ico" "/manifest.json" "/humans.txt"
)

for path in "${PATHS[@]}"; do
  status=$(curl -s -o /dev/null -w "%{http_code}" "${TARGET_URL}${path}")
  echo "${path}|${status}"
done
```

**4. Link extraction from pages**:
```bash
# Extract links from the homepage and key pages
curl -s "${TARGET_URL}" | grep -oP 'href="\K[^"]+' | sort -u | head -100

# Extract API endpoints from JavaScript bundles
curl -s "${TARGET_URL}" | grep -oP 'src="\K[^"]+\.js' | while read js; do
  curl -s "${TARGET_URL}${js}" | grep -oP '"/api/[^"]*"' | sort -u
done
```

**5. Cross-reference with Phase 1**:
Compare discovered URLs against the route definitions found in Phase 1. Any route defined in code but NOT accessible externally should be noted (may indicate misconfigured routing or intentionally internal endpoints).

#### Output:
```json
{
  "urls_discovered": [
    {
      "path": "/login",
      "status_code": 200,
      "method": "GET",
      "discovery_method": "common-path-probe",
      "source": "[live-tested]",
      "content_type": "text/html",
      "notes": ""
    },
    {
      "path": "/api/health",
      "status_code": 200,
      "method": "GET",
      "discovery_method": "common-path-probe",
      "source": "[live-tested]",
      "content_type": "application/json",
      "notes": "Returns server status — potential info disclosure"
    }
  ],
  "robots_txt": {
    "exists": true,
    "disallowed_paths": ["/admin", "/api/internal"],
    "sitemap_url": "https://example.com/sitemap.xml",
    "source": "[live-tested]"
  },
  "sitemap": {
    "exists": true,
    "url_count": 150,
    "source": "[live-tested]"
  },
  "code_defined_but_not_accessible": [
    {
      "route": "/api/internal/cron",
      "defined_in": "app/api/internal/cron/route.ts",
      "note": "Defined in code but returned 404 externally — likely middleware-protected"
    }
  ]
}
```

---

### Task 2.2 — Technology Fingerprinting

Identify technologies from the server's external responses without relying solely on Phase 1 code analysis.

#### HTTP response header analysis:
```bash
# Capture all response headers
curl -sI "${TARGET_URL}" | tee /tmp/headers.txt

# Key headers to examine:
# Server: (web server identity)
# X-Powered-By: (framework — should be removed in production)
# X-Runtime: (Rails indicator)
# X-Request-Id: (request tracing)
# Set-Cookie: (session mechanism, cookie flags)
# Via: (proxy/CDN indicators)
```

#### Cookie analysis:
```bash
# Extract Set-Cookie headers
curl -sI "${TARGET_URL}/login" | grep -i 'set-cookie'

# For each cookie, check:
# - HttpOnly flag (prevents JS access)
# - Secure flag (HTTPS-only)
# - SameSite attribute (CSRF protection)
# - Domain scope
# - Expiration (session vs. persistent)
```

#### Client-side technology detection:
```bash
# Extract JavaScript framework indicators
curl -s "${TARGET_URL}" | grep -oP '(react|vue|angular|svelte|next|nuxt|remix)' | sort -u

# Check for __NEXT_DATA__ (Next.js), __NUXT__ (Nuxt), etc.
curl -s "${TARGET_URL}" | grep -c '__NEXT_DATA__'  # Next.js
curl -s "${TARGET_URL}" | grep -c '__NUXT__'        # Nuxt

# Extract meta tags
curl -s "${TARGET_URL}" | grep -oP '<meta[^>]+>' | head -20
```

#### Cross-reference:
Compare externally detected technologies with Phase 1's tech stack analysis. Discrepancies may indicate:
- CDN/proxy layers not visible in source code
- Version differences between deployed and source code
- Additional services in front of the application

---

### Task 2.3 — API Endpoint Mapping

Systematically map accessible API endpoints.

#### Methods:

**From Phase 1 route definitions**:
```bash
# Test each API route found in Phase 1 code analysis
# Use only GET and OPTIONS methods
for endpoint in $(jq -r '.api_surface.endpoints[]' code_inventory.json); do
  # OPTIONS request to check CORS and allowed methods
  curl -s -X OPTIONS -I "${TARGET_URL}${endpoint}" \
    -H "Origin: https://evil.com" \
    -H "Access-Control-Request-Method: POST" 2>/dev/null | head -10

  # GET request to check response
  status=$(curl -s -o /dev/null -w "%{http_code}" "${TARGET_URL}${endpoint}")
  echo "${endpoint}|${status}"
done
```

**Authentication requirement detection**:
```bash
# For each endpoint, check if it requires auth
for endpoint in "${API_ENDPOINTS[@]}"; do
  # Unauthenticated request
  unauth_status=$(curl -s -o /dev/null -w "%{http_code}" "${TARGET_URL}${endpoint}")

  echo "${endpoint}|unauth=${unauth_status}"
  # 401/403 = requires auth (good)
  # 200 = no auth required (may be intentional or a finding)
  # 404 = not found externally
done
```

**GraphQL detection** (if applicable):
```bash
# Check for GraphQL endpoints
for path in "/graphql" "/api/graphql" "/gql"; do
  status=$(curl -s -o /dev/null -w "%{http_code}" \
    -X POST "${TARGET_URL}${path}" \
    -H "Content-Type: application/json" \
    -d '{"query": "{ __typename }"}')
  echo "${path}|${status}"
done

# If GraphQL found, check if introspection is enabled (finding if yes)
curl -s -X POST "${TARGET_URL}/graphql" \
  -H "Content-Type: application/json" \
  -d '{"query": "{ __schema { types { name } } }"}' | jq '.data.__schema.types | length'
```

#### Output per endpoint:
```json
{
  "path": "/api/users",
  "methods_allowed": ["GET", "OPTIONS"],
  "auth_required": true,
  "unauth_response_code": 401,
  "cors_origin_reflected": false,
  "rate_limited": true,
  "content_type": "application/json",
  "source": "[live-tested]"
}
```

---

### Task 2.4 — SSL/TLS Analysis

Analyze the target's transport security.

#### Checks:
```bash
TARGET_HOST=$(echo "${TARGET_URL}" | sed 's|https\?://||' | sed 's|/.*||')

# Certificate details
echo | openssl s_client -connect "${TARGET_HOST}:443" -servername "${TARGET_HOST}" 2>/dev/null | \
  openssl x509 -noout -dates -subject -issuer -ext subjectAltName

# Certificate chain
echo | openssl s_client -connect "${TARGET_HOST}:443" -servername "${TARGET_HOST}" -showcerts 2>/dev/null | \
  grep -E 'subject=|issuer='

# Supported TLS versions
for version in tls1 tls1_1 tls1_2 tls1_3; do
  result=$(echo | openssl s_client -connect "${TARGET_HOST}:443" -"${version}" 2>&1)
  if echo "$result" | grep -q "Protocol.*TLS"; then
    echo "${version}: SUPPORTED"
  else
    echo "${version}: NOT SUPPORTED"
  fi
done

# Cipher suite check (top ciphers)
echo | openssl s_client -connect "${TARGET_HOST}:443" -servername "${TARGET_HOST}" 2>/dev/null | \
  grep "Cipher is"

# HSTS header
curl -sI "https://${TARGET_HOST}" | grep -i 'strict-transport-security'

# HTTP → HTTPS redirect
curl -sI "http://${TARGET_HOST}" | head -3
```

#### What to flag:
- TLS 1.0 or 1.1 supported → **finding** (deprecated)
- Missing HSTS header → **finding**
- HSTS without `includeSubDomains` → **note**
- Short HSTS max-age (< 1 year) → **note**
- Certificate expiring within 30 days → **warning**
- Self-signed certificate → **finding** (unless staging)
- No HTTP → HTTPS redirect → **finding**
- Weak cipher suites → **finding**

---

### Task 2.5 — Security Headers

Analyze HTTP security headers on key pages.

#### Headers to check:
```bash
# Fetch headers from multiple pages (different pages may have different headers)
for page in "/" "/login" "/api/health"; do
  echo "=== ${TARGET_URL}${page} ==="
  curl -sI "${TARGET_URL}${page}" | grep -iE \
    'content-security-policy|x-frame-options|x-content-type-options|x-xss-protection|referrer-policy|permissions-policy|strict-transport-security|cross-origin-opener-policy|cross-origin-embedder-policy|cross-origin-resource-policy'
done
```

#### Header scoring matrix:

| Header | Present & Correct | Present but Weak | Missing |
|--------|-------------------|------------------|---------|
| `Content-Security-Policy` | Pass | Note (evaluate directives) | Finding |
| `X-Frame-Options` | Pass | — | Finding |
| `X-Content-Type-Options: nosniff` | Pass | — | Finding |
| `Strict-Transport-Security` | Pass | Note (short max-age) | Finding |
| `Referrer-Policy` | Pass | Note (depends on value) | Note |
| `Permissions-Policy` | Pass | Note | Note |
| `X-XSS-Protection` | Note (deprecated) | — | Pass (removal is correct) |
| `Cross-Origin-Opener-Policy` | Pass | — | Note |

#### CSP deep analysis (if present):
```bash
# Extract and analyze CSP directives
csp=$(curl -sI "${TARGET_URL}" | grep -i 'content-security-policy' | sed 's/.*: //')
echo "$csp" | tr ';' '\n' | sed 's/^ //'

# Flag concerning directives:
# - 'unsafe-inline' in script-src → finding
# - 'unsafe-eval' in script-src → finding
# - '*' in any directive → finding
# - Missing default-src → finding
# - data: in script-src → finding
```

---

### Task 2.6 — Information Disclosure

Check for unintentional information leakage.

#### Checks:

**Error page analysis**:
```bash
# Trigger 404
curl -s "${TARGET_URL}/this-page-definitely-does-not-exist-$(date +%s)"
# Check: Does it reveal framework, version, stack traces, file paths?

# Trigger 500 (carefully — malformed but non-destructive)
curl -s "${TARGET_URL}/api/health?format=invalid_$(date +%s)"
# Check: Does it reveal stack traces, internal paths, debug info?
```

**Debug/development endpoints**:
```bash
# Common debug endpoints
for path in "/_debug" "/_profiler" "/debug" "/debug/vars" "/server-status" \
  "/server-info" "/.env" "/config" "/phpinfo.php" "/elmah.axd" \
  "/trace.axd" "/api/debug" "/graphiql" "/playground"; do
  status=$(curl -s -o /dev/null -w "%{http_code}" "${TARGET_URL}${path}")
  [ "$status" != "404" ] && [ "$status" != "000" ] && echo "[ACCESSIBLE] ${path} → ${status}"
done
```

**Source map exposure**:
```bash
# Check if JavaScript source maps are publicly accessible
curl -s "${TARGET_URL}" | grep -oP 'src="(/[^"]+\.js)"' | while read js; do
  map_status=$(curl -s -o /dev/null -w "%{http_code}" "${TARGET_URL}${js}.map")
  [ "$map_status" = "200" ] && echo "[EXPOSED] Source map: ${js}.map"
done
```

**Version disclosure**:
```bash
# Check for version info in headers, meta tags, comments
curl -s "${TARGET_URL}" | grep -iP '(version|v\d+\.\d+|build[:-]\s*\w+)'
curl -sI "${TARGET_URL}" | grep -iP '(x-powered-by|server|x-version|x-build)'
```

**Git/VCS exposure**:
```bash
# Check for exposed .git directory
git_status=$(curl -s -o /dev/null -w "%{http_code}" "${TARGET_URL}/.git/HEAD")
[ "$git_status" = "200" ] && echo "[CRITICAL] .git directory exposed!"

# Check for .svn, .hg
for vcs in ".svn/entries" ".hg/store"; do
  status=$(curl -s -o /dev/null -w "%{http_code}" "${TARGET_URL}/${vcs}")
  [ "$status" = "200" ] && echo "[CRITICAL] VCS directory exposed: ${vcs}"
done
```

**Sensitive file exposure**:
```bash
for file in ".env" ".env.local" "wp-config.php" "config.php" "database.yml" \
  "application.yml" ".htaccess" "web.config" "crossdomain.xml"; do
  status=$(curl -s -o /dev/null -w "%{http_code}" "${TARGET_URL}/${file}")
  [ "$status" = "200" ] && echo "[FINDING] Sensitive file accessible: ${file}"
done
```

---

## Outputs

### Primary output: `recon_report.md`

Human-readable reconnaissance report:

```markdown
# Reconnaissance Report: {target}

## Executive Summary
- Target: https://example.com
- Scan date: 2026-03-05
- Pages discovered: 150
- API endpoints mapped: 45
- Security headers: 4/7 present
- SSL/TLS: Grade A (TLS 1.2+, HSTS enabled)
- Information disclosure: 2 findings

## URL Discovery
[Sitemap, robots.txt analysis, discovered paths]

## Technology Fingerprint
[Server headers, client-side frameworks, comparison with Phase 1]

## API Surface
[Endpoint map, auth requirements, CORS configuration]

## SSL/TLS
[Certificate details, protocol support, cipher suites]

## Security Headers
| Header | Status | Value | Assessment |
|--------|--------|-------|------------|
| CSP | Present | script-src 'self' ... | Pass — no unsafe-inline |
| X-Frame-Options | Missing | — | Finding |

## Information Disclosure
[Error pages, debug endpoints, source maps, version info]

## Findings Summary
| # | Finding | Severity | Category |
|---|---------|----------|----------|
| R-001 | Missing X-Frame-Options | Medium | Headers |
| R-002 | Source maps publicly accessible | Low | Info Disclosure |
| R-003 | GraphQL introspection enabled | Medium | API |
```

### Secondary output: `attack_surface.json`

Structured attack surface map for downstream phases:

```json
{
  "audit_phase": 2,
  "target": "https://example.com",
  "recon_agent": "model-name",
  "scan_date": "ISO-8601",
  "scope": {
    "in_scope_domains": ["example.com"],
    "tested_urls": 200,
    "rate_limit_respected": true
  },
  "surface": {
    "urls": {
      "total_discovered": 150,
      "authenticated_required": 85,
      "publicly_accessible": 65,
      "api_endpoints": 45,
      "static_assets": 40,
      "pages": 60
    },
    "technologies": {
      "server": "Vercel",
      "cdn": "Vercel Edge Network",
      "framework": "Next.js",
      "client_frameworks": ["React"],
      "detection_source": "[live-tested]",
      "matches_phase_1": true
    },
    "tls": {
      "grade": "A",
      "min_version": "TLS 1.2",
      "max_version": "TLS 1.3",
      "hsts": true,
      "hsts_max_age": 31536000,
      "hsts_include_subdomains": true,
      "certificate_expiry": "2026-09-15",
      "certificate_issuer": "Let's Encrypt"
    },
    "security_headers": {
      "csp": {"present": true, "assessment": "pass", "details": "..."},
      "x_frame_options": {"present": false, "assessment": "finding"},
      "x_content_type_options": {"present": true, "assessment": "pass"},
      "hsts": {"present": true, "assessment": "pass"},
      "referrer_policy": {"present": true, "assessment": "pass"},
      "permissions_policy": {"present": false, "assessment": "note"}
    },
    "information_disclosure": [
      {
        "id": "R-002",
        "type": "source-map-exposure",
        "path": "/_next/static/chunks/main.js.map",
        "severity": "low",
        "source": "[live-tested]",
        "remediation": "Disable source maps in production or restrict access"
      }
    ],
    "api_endpoints": [
      {
        "path": "/api/users",
        "methods": ["GET"],
        "auth_required": true,
        "cors": "same-origin",
        "rate_limited": true,
        "source": "[live-tested]"
      }
    ]
  },
  "findings": [
    {
      "id": "R-001",
      "title": "Missing X-Frame-Options header",
      "severity": "medium",
      "category": "security-headers",
      "description": "The X-Frame-Options header is not set, allowing the page to be embedded in iframes on other domains.",
      "evidence": "curl -sI https://example.com | grep -i x-frame → no match",
      "source": "[live-tested]",
      "remediation": "Add X-Frame-Options: DENY or SAMEORIGIN header, or use CSP frame-ancestors directive.",
      "references": ["https://owasp.org/www-project-secure-headers/"]
    }
  ],
  "limitations": [
    "Rate limited to 10 req/sec — some paths may have been missed",
    "Authenticated endpoints not tested (no credentials provided)"
  ]
}
```

---

## Epistemic Tags for Phase 2

| Tag | Meaning |
|-----|---------|
| `[live-tested]` | Observed by making an HTTP request to the target at scan time |
| `[code-inferred]` | Derived from Phase 1 source code analysis, NOT verified externally |
| `[phase-0]` | Data from Phase 0 ecosystem baseline |
| `[phase-1]` | Data from Phase 1 code inventory |
| `[computed]` | Calculated from multiple verified inputs |

---

## Fallback If Target Not Reachable

If the target URL is not accessible:

1. Document the failure: connection refused, timeout, DNS failure, authentication wall
2. Produce a `recon_report.md` clearly marked as `[code-inferred-only]`
3. Extract whatever surface information is available from Phase 1:
   - Route definitions → expected URL paths
   - Header configuration in code → expected headers
   - CORS configuration in code → expected CORS policy
   - SSL configuration (if in deployment config)
4. Mark the overall phase as `incomplete` and note what could not be tested

---

## Tool Requirements

| Tool | Required | Used for |
|------|----------|----------|
| Terminal / shell access | Yes | `curl`, `openssl` commands |
| Internet access to target URL | Yes (degraded mode without) |
| File reading | Yes | Phase 0 and Phase 1 outputs |
| Browser tools | Recommended | JavaScript rendering, screenshots, DOM analysis |
| `jq` | Recommended | JSON parsing |
| `openssl` | Recommended | TLS analysis |

---

## Completion Criteria

Phase 2 is complete when:
- [ ] Scope boundaries verified before any requests made
- [ ] URL discovery performed (sitemap, robots.txt, common paths, link extraction)
- [ ] Technology fingerprinting done (headers, cookies, client-side detection)
- [ ] API endpoints mapped with auth requirements and CORS status
- [ ] SSL/TLS analyzed (certificate, protocols, ciphers, HSTS)
- [ ] Security headers checked on key pages
- [ ] Information disclosure checks performed (error pages, debug endpoints, source maps, VCS)
- [ ] `recon_report.md` written with findings summary
- [ ] `attack_surface.json` written with structured data
- [ ] All findings include evidence, severity, and remediation
- [ ] All data tagged with epistemic sources
- [ ] Rate limits respected throughout
- [ ] No out-of-scope requests made

Phase 2 output is consumed by: **Phase 3 (Static Analysis)**, **Phase 4 (Dynamic Testing)**, **Phase 7 (Report Generation)**.
