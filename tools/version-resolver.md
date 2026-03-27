# Version Resolver Tool Specification

> Used by the Phase 0 Research Agent to establish ground-truth version data.
> All version claims in the audit pipeline originate from these resolution methods.
> Results are stored in `deliverables/phase-0/ecosystem_baseline.json`.

---

## Resolution Methods by Ecosystem

### npm Packages

```bash
# Get latest version
curl -s "https://registry.npmjs.org/{package}/latest" | jq '.version'

# Get specific version metadata
curl -s "https://registry.npmjs.org/{package}/{version}" | jq '{version: .version, deprecated: .deprecated, engines: .engines}'

# Get all versions (for range analysis)
curl -s "https://registry.npmjs.org/{package}" | jq '.versions | keys'

# Get publish date for a version
curl -s "https://registry.npmjs.org/{package}" | jq '.time["{version}"]'
```

**Rate Limits:** No authentication required. No strict rate limit, but aggressive polling may trigger temporary blocks. Use 100ms delay between sequential requests.

**Notes:** The `latest` dist-tag may not be the highest semver — some packages use `next`, `canary`, or `rc` tags for newer versions. Always check the `dist-tags` object.

---

### PyPI Packages

```bash
# Get latest version
curl -s "https://pypi.org/pypi/{package}/json" | jq '.info.version'

# Get specific version metadata
curl -s "https://pypi.org/pypi/{package}/{version}/json" | jq '{version: .info.version, requires_python: .info.requires_python}'

# Get all versions
curl -s "https://pypi.org/pypi/{package}/json" | jq '.releases | keys'
```

**Rate Limits:** No authentication required. No documented rate limit, but be respectful — 200ms delay recommended.

**Notes:** PyPI's `info.version` reflects the latest stable release. Pre-releases are listed in `releases` but not promoted to `info.version`.

---

### Go Modules

```bash
# Get latest version
curl -s "https://proxy.golang.org/{module}/@latest" | jq '.Version'

# List all versions
curl -s "https://proxy.golang.org/{module}/@v/list"

# Get specific version info
curl -s "https://proxy.golang.org/{module}/@v/{version}.info" | jq '.'
```

**Rate Limits:** No authentication required. Google-operated proxy has generous limits.

**Notes:** Module paths must be properly escaped (`/` becomes `!/`). For example, `github.com/Org/Repo` becomes `github.com/!org/!repo` (lowercase with `!` prefix for uppercase).

---

### Rust Crates

```bash
# Get latest version
curl -s "https://crates.io/api/v1/crates/{crate}" | jq '.crate.max_version'

# Get specific version metadata
curl -s "https://crates.io/api/v1/crates/{crate}/{version}" | jq '{version: .version.num, yanked: .version.yanked, rust_version: .version.rust_version}'

# Get all versions
curl -s "https://crates.io/api/v1/crates/{crate}/versions" | jq '[.versions[] | {num: .num, yanked: .yanked}]'
```

**Rate Limits:** Requires `User-Agent` header. Rate limited to 1 request per second. Use:
```bash
curl -s -H "User-Agent: comerzio-sentry-audit (audit@example.com)" "https://crates.io/api/v1/crates/{crate}"
```

---

### Maven / Gradle (Java/Kotlin)

```bash
# Get latest version
curl -s "https://search.maven.org/solrsearch/select?q=g:{group}+AND+a:{artifact}&rows=1&wt=json" | jq '.response.docs[0].latestVersion'

# Get all versions
curl -s "https://search.maven.org/solrsearch/select?q=g:{group}+AND+a:{artifact}&core=gav&rows=50&wt=json" | jq '[.response.docs[] | .v]'
```

**Rate Limits:** No authentication required. Generous limits but use 200ms delay.

**Notes:** Group and artifact IDs use `.` separators (e.g., `g:org.springframework.boot+AND+a:spring-boot-starter-web`).

---

### NuGet (.NET)

```bash
# Get latest version
curl -s "https://api.nuget.org/v3-flatcontainer/{package-lowercase}/index.json" | jq '.versions[-1]'

# Get package metadata
curl -s "https://api.nuget.org/v3/registration5-gz-semver2/{package-lowercase}/index.json" | jq '.'
```

**Rate Limits:** No authentication required. Package ID must be lowercase in URL.

---

## Security Database Lookups

### GitHub Advisory Database

```bash
# Search advisories for a package
curl -s -H "Accept: application/vnd.github+json" \
  -H "Authorization: Bearer {GITHUB_TOKEN}" \
  "https://api.github.com/advisories?ecosystem={ecosystem}&package={name}&per_page=100"
```

**Ecosystems:** `npm`, `pip`, `go`, `maven`, `nuget`, `rubygems`, `rust`

**Rate Limits:** Requires GitHub token. 5,000 requests/hour with token, 60/hour without.

**Response Fields:**
- `ghsa_id` — GitHub Security Advisory ID
- `cve_id` — Associated CVE identifier
- `severity` — `critical`, `high`, `medium`, `low`
- `vulnerabilities[].vulnerable_version_range` — Affected version range
- `vulnerabilities[].first_patched_version` — Fix version

---

### NVD CVE Lookup

```bash
# Search CVEs by keyword
curl -s "https://services.nvd.nist.gov/rest/json/cves/2.0?keywordSearch={package}"

# Search by CPE (more precise)
curl -s "https://services.nvd.nist.gov/rest/json/cves/2.0?cpeName=cpe:2.3:a:{vendor}:{product}:*:*:*:*:*:*:*:*"

# Search by CVE ID
curl -s "https://services.nvd.nist.gov/rest/json/cves/2.0?cveId={CVE-YYYY-NNNNN}"
```

**Rate Limits:** Without API key: 5 requests per 30-second window. With API key: 50 requests per 30-second window. Register at https://nvd.nist.gov/developers/request-an-api-key.

**Notes:** NVD responses are large. Use `resultsPerPage=5` for initial searches. The `keywordSearch` parameter can produce false positives — always validate that returned CVEs apply to the exact package.

---

### MITRE CVE (Fallback)

```bash
# Lookup a specific CVE
curl -s "https://cveawg.mitre.org/api/cve/{CVE-YYYY-NNNNN}"
```

**Notes:** Use as fallback when NVD data is incomplete or delayed. MITRE is the CVE Numbering Authority — data may be available here before NVD.

---

## GitHub Releases (General Fallback)

```bash
# Get latest release
curl -s -H "Authorization: Bearer {GITHUB_TOKEN}" \
  "https://api.github.com/repos/{owner}/{repo}/releases/latest" | jq '.tag_name'

# Get all releases
curl -s -H "Authorization: Bearer {GITHUB_TOKEN}" \
  "https://api.github.com/repos/{owner}/{repo}/releases?per_page=30" | jq '[.[] | {tag: .tag_name, date: .published_at, prerelease: .prerelease}]'

# Get tags (if no formal releases)
curl -s -H "Authorization: Bearer {GITHUB_TOKEN}" \
  "https://api.github.com/repos/{owner}/{repo}/tags?per_page=30" | jq '[.[] | .name]'
```

**Use When:** The package is not published to a registry (e.g., self-hosted tools, Go modules hosted privately, or projects that only use GitHub releases).

---

## Authentication

### GitHub Token

Required for GitHub API calls (advisories, releases, repo metadata). Set as environment variable:

```bash
export GITHUB_TOKEN="ghp_..."
```

The token requires NO special scopes for public repository access. For private repositories, `repo` scope is needed.

### NVD API Key (Optional)

Increases NVD rate limits from 5 to 50 requests per 30 seconds:

```bash
export NVD_API_KEY="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
# Add to requests:
curl -s -H "apiKey: ${NVD_API_KEY}" "https://services.nvd.nist.gov/rest/json/cves/2.0?..."
```

---

## Error Handling

| Scenario | Action |
|----------|--------|
| HTTP 404 | Package does not exist in this registry — try alternative registries or GitHub fallback |
| HTTP 429 (Rate Limited) | Wait for `Retry-After` header duration, then retry once. If still 429, skip and note in limitations |
| HTTP 5xx | Retry once after 5 seconds. If still failing, skip and note in limitations |
| Network timeout | Retry once. If still failing, fall back to `[training-estimate]` and flag for Phase 6 |
| Invalid JSON response | Do not parse — log the raw response and flag as anomalous |
| Version not found in registry | Package may use different naming. Check: scoped names (`@org/pkg`), hyphenation variants, GitHub releases |

---

## Fallback Chain

When the primary resolution method fails, follow this fallback chain in order:

1. **Package Registry** (npm, PyPI, etc.) — authoritative, produces `[npm-registry]` etc.
2. **GitHub Releases** — secondary authoritative, produces `[github-api]`
3. **GitHub Tags** — tertiary, produces `[github-api]`
4. **Package lockfile in target repo** — produces `[source-code]` (version used, not necessarily latest)
5. **Training data knowledge** — last resort, produces `[training-estimate]` with `confidence: low`

Every version claim must record which step in the fallback chain produced it.
