# Phase 0: Internet Research (Mandatory)

> **Pipeline position**: 0 (MUST run before all other phases)
> **Agent name**: `research-agent`
> **Model recommendation**: Large (Opus / GPT-5 / Gemini Pro) — requires reasoning for version comparisons and lifecycle analysis
> **Estimated tokens**: 50k–150k depending on dependency count
> **Internet required**: Yes (degraded mode available without — see [Fallback](#fallback-if-no-internet))

---

## Purpose

Establish **ground truth** for the current software ecosystem before any code analysis or security testing begins.

This phase exists to solve a critical failure mode in AI-driven audits: **training-data-as-truth**. Language models have stale knowledge cutoffs. Without real-time verification, an agent will confidently report "latest version is 14.2.1" when the actual latest is 15.1.0 — and every downstream finding built on that claim is wrong.

Phase 0 eliminates this by querying live sources and tagging every claim with its epistemic origin.

---

## Inputs

| Input | Source | Required |
|-------|--------|----------|
| Target repository source code | Local clone or GitHub URL | Yes |
| Package manifests (`package.json`, `requirements.txt`, `go.mod`, `Cargo.toml`, etc.) | Extracted from source | Yes |
| GitHub API token (via `gh` CLI or `GITHUB_TOKEN` env) | Environment | Recommended |
| Internet access | Network | Yes (degraded mode without) |

---

## Tasks

### Task 0.1 — Package Version Matrix

For **every** dependency found in the target's package manifests, look up the actual current version from the canonical registry.

#### Registry lookup commands by ecosystem:

**npm (Node.js)**:
```bash
# Single package
curl -s "https://registry.npmjs.org/{package}/latest" | jq '.version'

# Batch: extract all deps from package.json, query each
jq -r '.dependencies + .devDependencies | keys[]' package.json | while read pkg; do
  current=$(curl -s "https://registry.npmjs.org/${pkg}/latest" | jq -r '.version // "NOT_FOUND"')
  used=$(jq -r "(.dependencies[\"${pkg}\"] // .devDependencies[\"${pkg}\"])" package.json)
  echo "${pkg}|${used}|${current}"
done
```

**PyPI (Python)**:
```bash
curl -s "https://pypi.org/pypi/{package}/json" | jq '.info.version'
```

**Go modules**:
```bash
# Use Go proxy
curl -s "https://proxy.golang.org/{module}/@latest" | jq '.Version'
```

**Rust (crates.io)**:
```bash
curl -s "https://crates.io/api/v1/crates/{crate}" | jq '.crate.max_stable_version'
```

**Java (Maven Central)**:
```bash
curl -s "https://search.maven.org/solrsearch/select?q=g:{groupId}+AND+a:{artifactId}&rows=1&wt=json" \
  | jq '.response.docs[0].latestVersion'
```

**GitHub Releases (fallback for any ecosystem)**:
```bash
# Using gh CLI
gh release list --repo {owner}/{repo} --limit 1

# Using curl
curl -s "https://api.github.com/repos/{owner}/{repo}/releases/latest" | jq '.tag_name'
```

#### Version comparison logic:

After collecting used and current versions, compute:
- Major versions behind
- Minor versions behind
- Whether the used version is still receiving security patches
- Whether the used version has reached EOL

> [CODEX-NOTE] Codex runs in a sandboxed environment. Use `curl` for registry lookups. If `jq` is unavailable, parse JSON with Python: `python3 -c "import json,sys; print(json.load(sys.stdin)['version'])"`.

> [COPILOT-NOTE] If running inside VS Code with terminal access, prefer the `run_in_terminal` tool for curl commands. If terminal is unavailable, use web search tools to look up "latest version of {package}" from the official registry.

> [GENERIC-NOTE] Any agent executing this phase needs either terminal access (for curl) or web search capability. If neither is available, fall back to [degraded mode](#fallback-if-no-internet).

---

### Task 0.2 — Platform Feature Lookup

Check whether the target repository has standard security and maintenance infrastructure.

#### Files/features to check:

| Feature | Paths to check | Verification method |
|---------|----------------|---------------------|
| Dependabot | `.github/dependabot.yml`, `.github/dependabot.yaml` | File existence in source |
| Renovate | `.github/renovate.json`, `renovate.json`, `.renovaterc`, `.renovaterc.json` | File existence in source |
| CI/CD | `.github/workflows/*.yml`, `.gitlab-ci.yml`, `.circleci/config.yml`, `Jenkinsfile`, `.travis.yml` | File existence in source |
| Security policy | `SECURITY.md`, `.github/SECURITY.md` | File existence in source |
| Code scanning | `.github/workflows/` (look for `codeql-analysis.yml` or `codeql.yml`) | File content inspection |
| Branch protection | GitHub API: `GET /repos/{owner}/{repo}/branches/{branch}/protection` | API call (requires auth) |
| Default security alerts | GitHub enables by default for public repos | Web research / API |
| OSSF Scorecard | `https://api.securityscorecards.dev/projects/github.com/{owner}/{repo}` | API call |

#### Verification script:
```bash
#!/bin/bash
# platform-features.sh — Run from repository root

echo "=== Platform Feature Check ==="

check_file() {
  local label="$1"; shift
  for path in "$@"; do
    if [ -e "$path" ]; then
      echo "[FOUND] $label: $path"
      return 0
    fi
  done
  echo "[NOT FOUND] $label: checked $*"
  return 1
}

check_file "Dependabot" .github/dependabot.yml .github/dependabot.yaml
check_file "Renovate" .github/renovate.json renovate.json .renovaterc .renovaterc.json
check_file "Security Policy" SECURITY.md .github/SECURITY.md
check_file "CodeQL" .github/workflows/codeql-analysis.yml .github/workflows/codeql.yml

# CI/CD detection
for f in .github/workflows/*.yml .gitlab-ci.yml .circleci/config.yml Jenkinsfile .travis.yml; do
  [ -e "$f" ] && echo "[FOUND] CI/CD: $f"
done
```

---

### Task 0.3 — Framework Lifecycle Check

For each major framework detected in the codebase, verify:

1. **Current stable version** — from official docs or registry
2. **LTS status** — is the used version in an LTS track?
3. **EOL dates** — has the used version reached or is approaching end-of-life?
4. **Migration urgency** — how many breaking changes exist between used and current?

#### Key frameworks and their lifecycle sources:

| Framework | Lifecycle source |
|-----------|-----------------|
| Node.js | https://nodejs.org/en/about/previous-releases (or `curl -s https://nodejs.org/dist/index.json`) |
| Next.js | https://nextjs.org/blog (release announcements) |
| React | https://react.dev/blog |
| Django | https://www.djangoproject.com/download/#supported-versions |
| Rails | https://rubyonrails.org/maintenance |
| .NET | https://dotnet.microsoft.com/en-us/platform/support/policy |
| Spring Boot | https://spring.io/projects/spring-boot#support |
| Angular | https://angular.io/guide/releases#support-policy |

#### Verification approach:
```bash
# Example: Check Node.js LTS schedule
curl -s "https://nodejs.org/dist/index.json" | jq '[.[] | select(.lts != false)] | .[0]'

# Example: Check Next.js latest
curl -s "https://registry.npmjs.org/next/latest" | jq '.version'
```

---

### Task 0.4 — CVE/Advisory Lookup

Query vulnerability databases for known CVEs affecting the target's dependencies.

#### Data sources (in priority order):

1. **GitHub Advisory Database**:
```bash
# Using gh CLI
gh api graphql -f query='
{
  securityVulnerabilities(ecosystem: NPM, package: "{package}", first: 10) {
    nodes {
      advisory { ghsaId summary severity }
      vulnerableVersionRange
      firstPatchedVersion { identifier }
    }
  }
}'

# Using curl
curl -s "https://api.github.com/advisories?affects={package}" \
  -H "Accept: application/vnd.github+json"
```

2. **OSV (Open Source Vulnerabilities)**:
```bash
curl -s -X POST "https://api.osv.dev/v1/query" \
  -H "Content-Type: application/json" \
  -d '{"package": {"name": "{package}", "ecosystem": "npm"}, "version": "{version}"}'
```

3. **NVD (National Vulnerability Database)**:
```bash
curl -s "https://services.nvd.nist.gov/rest/json/cves/2.0?keywordSearch={package}" \
  -H "apiKey: {NVD_API_KEY}"
```

4. **npm audit** (if package-lock.json exists):
```bash
cd /path/to/target && npm audit --json 2>/dev/null
```

#### For each CVE found, record:
- CVE ID / GHSA ID
- Severity (CVSS score if available)
- Affected version range
- Fixed version
- Whether the target's used version is in the affected range

---

## Output Format

### Primary output: `ecosystem_baseline.json`

```json
{
  "audit_date": "2026-03-05T14:30:00Z",
  "target": "repo-name",
  "target_url": "https://github.com/owner/repo",
  "research_agent": "claude-opus-4-20250514",
  "research_mode": "full",
  "internet_available": true,
  "packages": [
    {
      "name": "next",
      "ecosystem": "npm",
      "used_version": "14.2.5",
      "used_version_source": "[source-code] from package.json",
      "current_version": "15.1.3",
      "current_version_source": "[npm-registry] queried 2026-03-05",
      "versions_behind": "1 major, 0 minors (from latest stable)",
      "eol": false,
      "eol_source": "[web-research] nextjs.org release blog",
      "lts": false,
      "known_cves": [
        {
          "id": "CVE-2025-XXXXX",
          "severity": "HIGH",
          "affects_used_version": true,
          "fixed_in": "14.2.10",
          "source": "[github-advisory]"
        }
      ]
    }
  ],
  "platform_features": {
    "dependabot_config": {
      "exists": false,
      "path_checked": ".github/dependabot.yml",
      "source": "[source-code]"
    },
    "renovate_config": {
      "exists": false,
      "paths_checked": [".github/renovate.json", "renovate.json", ".renovaterc"],
      "source": "[source-code]"
    },
    "default_security_alerts": {
      "active": true,
      "note": "GitHub enables by default for public repos",
      "source": "[web-research]"
    },
    "ci_cd": {
      "exists": true,
      "type": "GitHub Actions",
      "paths": [".github/workflows/ci.yml", ".github/workflows/deploy.yml"],
      "source": "[source-code]"
    },
    "security_policy": {
      "exists": false,
      "paths_checked": ["SECURITY.md", ".github/SECURITY.md"],
      "source": "[source-code]"
    },
    "code_scanning": {
      "exists": false,
      "paths_checked": [".github/workflows/codeql-analysis.yml"],
      "source": "[source-code]"
    }
  },
  "framework_lifecycle": [
    {
      "name": "Next.js",
      "used_version": "14.2.5",
      "current_stable": "15.1.3",
      "current_stable_source": "[npm-registry]",
      "lts_track": "No official LTS — latest-only release model",
      "lts_source": "[web-research]",
      "eol_date": null,
      "eol_source": "[web-research]",
      "migration_notes": "Next.js 15 introduced breaking changes to App Router caching defaults"
    }
  ],
  "research_limitations": [
    "NVD API rate-limited; only first 20 results per package queried",
    "Branch protection rules require admin API access — could not verify"
  ]
}
```

### Secondary output: `research_summary.md`

A human-readable summary highlighting:
- Total packages analyzed
- Packages with known CVEs
- Packages significantly behind current
- Missing platform features (dependabot, security policy, etc.)
- Any limitations encountered during research

---

## Epistemic Tagging Rules

Every factual claim in the output MUST be tagged with its source. These tags are non-negotiable.

| Tag | Meaning | Trust level |
|-----|---------|-------------|
| `[source-code]` | Read directly from a file in the target repository | High |
| `[npm-registry]` | Queried from `registry.npmjs.org` at audit time | High |
| `[pypi-registry]` | Queried from `pypi.org` at audit time | High |
| `[github-api]` | Queried from GitHub API at audit time | High |
| `[github-advisory]` | From GitHub Advisory Database | High |
| `[osv-api]` | From OSV vulnerability database | High |
| `[nvd-api]` | From NIST NVD | High |
| `[web-research]` | Found via web search, URL documented | Medium |
| `[computed]` | Derived from verified inputs (e.g., version diff) | Medium (depends on inputs) |
| `[training-estimate]` | From model's training data, NOT verified at runtime | Low — **MUST include caveat** |

### Rules:
1. Every version number gets a source tag.
2. Every "current version" claim MUST be `[npm-registry]`, `[github-api]`, `[web-research]`, or `[training-estimate]` — never `[source-code]`.
3. Every "used version" claim MUST be `[source-code]`.
4. Version comparison results (e.g., "3 majors behind") are tagged `[computed]` and must reference the two source-tagged inputs they were computed from.
5. `[training-estimate]` claims MUST include: `"caveat": "Based on model training data with cutoff {date}. May be outdated."`.
6. If a claim cannot be tagged, it must not appear in the output.

---

## Fallback If No Internet

If the research agent cannot reach the internet (no curl responses, no web search, no API access):

### Mandatory actions:
1. Tag **ALL** "current version" claims as `[training-estimate]`.
2. Set `"research_mode": "degraded"` and `"internet_available": false` in the output JSON.
3. Add a **prominent warning** at the top of both JSON and summary outputs:

```json
{
  "WARNING": "Phase 0 executed WITHOUT internet access. All 'current version' claims are UNVERIFIED ESTIMATES based on model training data. Actual current versions may differ significantly.",
  "research_mode": "degraded",
  "internet_available": false,
  "degraded_accuracy_impact": "Version currency analysis is unreliable. CVE data may be incomplete or outdated. Platform feature detection limited to source-code-only checks."
}
```

4. Set the overall audit flag to `degraded-accuracy`:
```json
{
  "audit_quality": "degraded-accuracy",
  "reason": "Phase 0 ran without internet — version and CVE data unverified"
}
```

5. Skip Task 0.4 (CVE lookup) entirely — do not guess at CVEs from training data.

---

## Tool Requirements

| Tool | Required | Used for |
|------|----------|----------|
| Terminal / shell access | Yes | `curl`, `jq`, `grep`, reading files |
| Web search | Recommended | Framework lifecycle research, EOL dates |
| File reading | Yes | Package manifests, config files |
| GitHub API (`gh` CLI or `GITHUB_TOKEN`) | Recommended | Advisory database, branch protection, repo metadata |
| `jq` | Recommended | JSON parsing (Python fallback acceptable) |

---

## Completion Criteria

Phase 0 is complete when:
- [ ] All package manifests have been parsed
- [ ] Every dependency has a `used_version` (from source) and `current_version` (from registry or [training-estimate])
- [ ] Platform features have been checked
- [ ] Framework lifecycles have been verified
- [ ] CVE lookup has been performed (or skipped with documentation in degraded mode)
- [ ] `ecosystem_baseline.json` has been written with all epistemic tags
- [ ] `research_summary.md` has been written
- [ ] No untagged claims exist in output

Phase 0 output is consumed by: **Phase 1 (Pre-Reconnaissance)**, **Phase 3 (Static Analysis)**, **Phase 5 (Dependency Audit)**.
