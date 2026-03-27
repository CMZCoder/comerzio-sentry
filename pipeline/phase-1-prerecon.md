# Phase 1: Pre-Reconnaissance (Code Analysis)

> **Pipeline position**: 1 (runs after Phase 0)
> **Agent name**: `prerecon-agent`
> **Model recommendation**: Large (Opus / GPT-4 / Gemini Pro) — requires deep code understanding and architectural reasoning
> **Estimated tokens**: 100k–300k depending on codebase size
> **Internet required**: No (all analysis is local)

---

## Purpose

Build a **complete inventory** of the target codebase before any security analysis begins. This phase produces the structural map that all downstream phases (static analysis, dynamic testing, dependency audit) depend on.

Without this phase, security agents make assumptions about architecture, miss entire subsystems, or duplicate work analyzing the same code through different entry points. Phase 1 ensures every downstream agent starts with the same verified understanding of what they're analyzing.

---

## Inputs

| Input | Source | Required |
|-------|--------|----------|
| `ecosystem_baseline.json` | Phase 0 output | Yes |
| `research_summary.md` | Phase 0 output | Recommended |
| Target repository source code | Local clone | Yes |

---

## Tasks

### Task 1.1 — Technology Stack Identification

Identify every technology in use by examining source files, configuration, and build artifacts.

#### Detection matrix:

| Category | Detection method | Files to check |
|----------|-----------------|----------------|
| **Languages** | File extensions, shebangs, compiler configs | `*.ts`, `*.py`, `*.go`, `*.rs`, `*.java`, `*.rb`, etc. |
| **Frameworks** | Package manifests, imports, config files | `package.json` (next, react, express), `requirements.txt` (django, flask), `go.mod`, `Cargo.toml` |
| **Package managers** | Lock files | `pnpm-lock.yaml`, `package-lock.json`, `yarn.lock`, `Pipfile.lock`, `go.sum`, `Cargo.lock` |
| **Build tools** | Config files | `webpack.config.*`, `vite.config.*`, `turbo.json`, `nx.json`, `Makefile`, `CMakeLists.txt` |
| **Runtime** | Engine fields, Docker base images | `package.json#engines`, `Dockerfile FROM`, `.nvmrc`, `.python-version`, `.tool-versions` |
| **Database** | ORM configs, migration files, connection strings | `drizzle.config.ts`, `prisma/schema.prisma`, `alembic/`, `knexfile.*`, `ormconfig.*` |
| **Infrastructure** | IaC files, deploy configs | `Dockerfile`, `docker-compose*.yml`, `vercel.json`, `netlify.toml`, `terraform/`, `pulumi/` |
| **Testing** | Test configs, test directories | `vitest.config.*`, `jest.config.*`, `pytest.ini`, `playwright.config.*`, `.mocharc.*` |
| **Monitoring** | SDK configs | `sentry.*.config.*`, `datadog.*`, `newrelic.*` |

#### Execution script:
```bash
#!/bin/bash
# tech-stack-detect.sh — Run from repository root

echo "=== Language Distribution ==="
find . -type f -not -path '*/node_modules/*' -not -path '*/.git/*' | \
  sed 's/.*\.//' | sort | uniq -c | sort -rn | head -20

echo ""
echo "=== Package Manager Detection ==="
for f in pnpm-lock.yaml package-lock.json yarn.lock bun.lockb Pipfile.lock poetry.lock go.sum Cargo.lock Gemfile.lock; do
  [ -f "$f" ] && echo "[FOUND] $f"
done

echo ""
echo "=== Framework Detection (from package.json) ==="
if [ -f package.json ]; then
  jq -r '(.dependencies // {}) + (.devDependencies // {}) | keys[]' package.json | \
    grep -E '^(next|react|vue|angular|svelte|express|fastify|hono|django|flask|rails)' || echo "None detected"
fi

echo ""
echo "=== Build/Config Files ==="
for pattern in "webpack.config.*" "vite.config.*" "turbo.json" "nx.json" "tsconfig.json" "Makefile"; do
  find . -maxdepth 3 -name "$pattern" -not -path '*/node_modules/*' 2>/dev/null
done

echo ""
echo "=== Database/ORM Detection ==="
for pattern in "drizzle.config.*" "prisma/schema.prisma" "alembic/" "knexfile.*"; do
  find . -maxdepth 3 -name "$(basename "$pattern")" -not -path '*/node_modules/*' 2>/dev/null
done
```

> [CODEX-NOTE] Codex has terminal access. Run detection scripts directly. For large repos, add `--max-depth` limits to avoid timeout.

> [COPILOT-NOTE] Use the workspace file search and grep tools to detect technologies. Run shell commands for file extension counting. If workspace is already indexed, use semantic search for framework detection.

> [GENERIC-NOTE] If terminal is unavailable, manually inspect key files: `package.json`, `requirements.txt`, `go.mod`, `Cargo.toml`, `Dockerfile`, and the root directory listing.

---

### Task 1.2 — Architecture Mapping

Map the structural organization of the codebase.

#### What to map:

**Directory structure taxonomy**:
- Identify the architectural pattern: monolith, modular monolith, microservices, monorepo
- Map top-level directories to their purpose
- Identify domain boundaries (if domain-driven)
- Note any unconventional structures

**API patterns**:
- REST endpoints: scan route definitions (`app/api/`, `routes/`, `controllers/`)
- GraphQL: look for schema definitions, resolvers
- tRPC: check for router definitions
- gRPC: look for `.proto` files
- WebSocket: check for socket handlers

**Database schema**:
- ORM schema files (Drizzle, Prisma, SQLAlchemy, ActiveRecord)
- Migration files (count, latest date, any pending)
- Seed data

**State management**:
- Client-side: Redux, Zustand, Jotai, Context API, Pinia, Vuex
- Server-side: Session stores, cache layers (Redis, Memcached)

#### Output structure for architecture:
```json
{
  "architecture_pattern": "modular-monolith",
  "evidence": "Domain directories under server/domains/ with internal/external boundaries",
  "top_level_directories": [
    {"path": "app/", "purpose": "Next.js App Router pages and API routes", "file_count": 450},
    {"path": "server/", "purpose": "Server-side business logic and data access", "file_count": 200},
    {"path": "shared/", "purpose": "Shared types, schemas, utilities", "file_count": 80},
    {"path": "components/", "purpose": "React UI components", "file_count": 300}
  ],
  "domain_boundaries": [
    {"domain": "auth", "tier": "core", "path": "server/domains/auth/"},
    {"domain": "billing", "tier": "transactions", "path": "server/domains/billing/"}
  ],
  "api_surface": {
    "rest_endpoints": 45,
    "graphql": false,
    "trpc": false,
    "websocket": true,
    "grpc": false
  },
  "database": {
    "type": "PostgreSQL",
    "orm": "Drizzle",
    "schema_path": "shared/schema/",
    "migration_count": 23,
    "latest_migration": "2026-02-15"
  }
}
```

---

### Task 1.3 — Dependency Inventory

Build a full dependency tree, **cross-referenced with Phase 0 baseline**.

#### For each dependency, record:

| Field | Source |
|-------|--------|
| Package name | `[source-code]` from manifest |
| Used version | `[source-code]` from manifest |
| Current version | `[phase-0]` from `ecosystem_baseline.json` |
| Version delta | `[computed]` from used vs. current |
| Dependency type | Direct / transitive / dev-only |
| Purpose | Inferred from package name and usage |
| Security-sensitive | Boolean — does it handle auth, crypto, network, or user input? |

#### Cross-reference requirement:

Every dependency in the inventory MUST be matched against the `ecosystem_baseline.json` from Phase 0. If a dependency appears in Phase 0 output, use its `current_version` and `known_cves` data. If a dependency was NOT covered by Phase 0 (e.g., transitive dependencies), flag it as `"phase_0_coverage": false`.

```bash
# Example: Cross-reference script
jq -r '.packages[] | "\(.name)|\(.current_version)|\(.known_cves | length)"' ecosystem_baseline.json > /tmp/baseline.txt

jq -r '(.dependencies // {}) | to_entries[] | "\(.key)|\(.value)"' package.json | while IFS='|' read name version; do
  baseline=$(grep "^${name}|" /tmp/baseline.txt)
  if [ -n "$baseline" ]; then
    echo "${name}|${version}|${baseline}"
  else
    echo "${name}|${version}|NOT_IN_BASELINE"
  fi
done
```

#### Dependency classification:

Classify each dependency into one of:
- **Runtime-critical**: Required for production operation
- **Build-only**: Used during build but not shipped
- **Dev-only**: Testing, linting, local tooling
- **Security-sensitive**: Handles auth, crypto, network I/O, user input parsing

---

### Task 1.4 — Code Size & Complexity

Quantitative codebase metrics to inform downstream analysis effort estimates.

#### Metrics to collect:

```bash
# Lines of code (excluding node_modules, .git, vendored)
find . -type f \( -name "*.ts" -o -name "*.tsx" -o -name "*.js" -o -name "*.jsx" -o -name "*.py" -o -name "*.go" -o -name "*.rs" \) \
  -not -path '*/node_modules/*' -not -path '*/.git/*' -not -path '*/vendor/*' -not -path '*/dist/*' \
  | xargs wc -l 2>/dev/null | tail -1

# File counts by language
find . -type f -not -path '*/node_modules/*' -not -path '*/.git/*' -not -path '*/dist/*' \
  | sed 's/.*\.//' | sort | uniq -c | sort -rn

# Largest files (potential complexity hotspots)
find . -type f \( -name "*.ts" -o -name "*.tsx" -o -name "*.py" \) \
  -not -path '*/node_modules/*' -not -path '*/.git/*' \
  | xargs wc -l 2>/dev/null | sort -rn | head -20

# Test coverage indicators
find . -type f -name "*.test.*" -o -name "*.spec.*" -o -name "test_*" | wc -l
```

#### Complexity indicators (without full AST analysis):
- Files > 500 lines → flag as complexity hotspots
- Functions/exports per file → estimate from `export` or `def` counts
- Cyclomatic complexity proxies: count of `if`, `switch`, `case`, `catch`, ternary operators in security-sensitive files

---

### Task 1.5 — Security-Relevant Surface

Inventory all code that touches security-critical concerns. This is NOT a vulnerability assessment — that happens in later phases. This is a **map** of where security-sensitive code lives.

#### Categories to inventory:

**Authentication**:
- Auth library/framework used (NextAuth, Passport, custom, etc.)
- Auth configuration files
- Login/logout/register routes
- Session handling mechanism
- Token generation and validation
- OAuth/OIDC providers

**Authorization**:
- Role/permission definitions
- Access control middleware
- Resource-level access checks
- Admin route protection

**Cryptography**:
- Hashing algorithms used (password hashing, checksums)
- Encryption (at-rest, in-transit)
- Key management
- Token signing (JWT, etc.)

**Input handling**:
- Form validation (schemas, validators)
- File upload handling
- API input parsing
- SQL/ORM query construction (parameterized?)
- HTML rendering (template engines, JSX — XSS vectors)

**Session management**:
- Session store type (cookie, Redis, DB)
- Session configuration (timeout, rotation, flags)
- CSRF protection mechanism

**Network boundaries**:
- External API calls (what endpoints, what data sent)
- Webhook receivers
- CORS configuration
- Rate limiting

#### Output structure:
```json
{
  "auth": {
    "library": "next-auth v5",
    "config_path": "auth.ts",
    "providers": ["credentials", "google", "github"],
    "session_strategy": "jwt",
    "files": ["auth.ts", "app/api/auth/[...nextauth]/route.ts", "server/domains/auth/"]
  },
  "authorization": {
    "model": "role-based",
    "roles_defined": ["user", "vendor", "admin"],
    "middleware_paths": ["server/middleware/auth.ts"],
    "admin_routes": ["app/admin/"]
  },
  "input_validation": {
    "library": "zod",
    "schema_paths": ["shared/schema/"],
    "form_handling": "react-hook-form + zod resolver"
  },
  "csrf": {
    "mechanism": "double-submit cookie / SameSite",
    "config_path": null,
    "note": "Needs manual verification in Phase 3"
  }
}
```

> [CODEX-NOTE] Focus grep patterns on security keywords: `password`, `secret`, `token`, `hash`, `encrypt`, `auth`, `session`, `csrf`, `cors`, `sanitize`. Use `grep -rn` with context lines.

> [COPILOT-NOTE] Use semantic search for "authentication", "authorization", "session management", "input validation" to locate relevant code. Supplement with grep for specific patterns.

> [GENERIC-NOTE] Do not attempt to assess whether security implementations are correct. That is Phase 3's job. Phase 1 only answers: "what security mechanisms exist and where do they live?"

---

### Task 1.6 — Configuration Analysis

Inventory all configuration that affects runtime behavior, security posture, or deployment.

#### Configuration types to find:

| Type | Files | What to record |
|------|-------|---------------|
| Environment variables | `.env`, `.env.example`, `.env.local`, `docker-compose*.yml` | Variable names (NOT values), which are required vs. optional |
| Feature flags | App code, config files | Flag names, default states, flag system used |
| Build configuration | `next.config.*`, `webpack.config.*`, `tsconfig.json`, `vite.config.*` | Security-relevant settings (source maps, minification, CSP) |
| Runtime configuration | `vercel.json`, `netlify.toml`, `Dockerfile` | Exposed ports, environment, resource limits |
| Secrets management | Vault configs, KMS references, `.env` patterns | How secrets are stored, rotated, accessed |

#### Environment variable audit:
```bash
# Find all env var references in code
grep -rn 'process\.env\.\|os\.environ\|env::var\|os\.Getenv' \
  --include="*.ts" --include="*.tsx" --include="*.py" --include="*.go" \
  --exclude-dir=node_modules --exclude-dir=.git | \
  sed 's/.*process\.env\.\([A-Z_]*\).*/\1/' | sort -u

# Cross-reference with .env.example
if [ -f .env.example ]; then
  echo "=== Documented env vars ==="
  grep -v '^#' .env.example | grep '=' | cut -d= -f1 | sort
fi
```

#### What NOT to do:
- Do NOT read or log actual secret values from `.env` files
- Do NOT include secret values in any output
- Only record variable **names** and their **purpose**

---

## Outputs

### Primary output: `code_inventory.json`

Complete structured inventory containing all data from Tasks 1.1–1.6.

```json
{
  "audit_phase": 1,
  "target": "repo-name",
  "prerecon_agent": "model-name",
  "generated_at": "ISO-8601",
  "phase_0_baseline": "ecosystem_baseline.json",
  "tech_stack": { /* Task 1.1 output */ },
  "architecture": { /* Task 1.2 output */ },
  "dependencies": { /* Task 1.3 output */ },
  "code_metrics": { /* Task 1.4 output */ },
  "security_surface": { /* Task 1.5 output */ },
  "configuration": { /* Task 1.6 output */ },
  "complexity_hotspots": [
    {
      "file": "path/to/large-file.ts",
      "lines": 1200,
      "reason": "Exceeds 500-line threshold; contains auth logic",
      "recommended_priority": "high"
    }
  ],
  "coverage_gaps": [
    "Binary files (e.g., .wasm) not analyzed",
    "Vendored JavaScript in public/ not parsed"
  ]
}
```

### Secondary output: `tech_stack.md`

Human-readable report structured as:

```markdown
# Technology Stack Report: {target}

## Summary
- **Primary language**: TypeScript (85% of codebase)
- **Framework**: Next.js 14.2 (current: 15.1 — 1 major behind)
- **Database**: PostgreSQL via Drizzle ORM
- **Deployment**: Vercel

## Version Currency (from Phase 0 baseline)
| Package | Used | Current | Delta | CVEs |
|---------|------|---------|-------|------|
| next | 14.2.5 | 15.1.3 | 1 major | 2 |
| react | 18.3.1 | 19.0.0 | 1 major | 0 |

## Architecture
- Pattern: Modular monolith
- API endpoints: 45 REST
- Domain boundaries: 8 domains identified

## Security Surface
- Auth: NextAuth v5 (JWT sessions)
- Input validation: Zod schemas
- CSRF: Needs manual verification
- Known gaps: [list from analysis]

## Complexity Hotspots
1. `server/domains/billing/service.ts` (1200 lines)
2. `app/api/webhooks/stripe/route.ts` (800 lines)
```

---

## Cross-Reference Requirements

Phase 1 MUST reference Phase 0 data. Specifically:

1. Every dependency version in `code_inventory.json` must include both `used_version` (from source code) and `current_version` (from Phase 0 baseline).
2. The `tech_stack.md` report must include a "Version Currency" section comparing used vs. current versions.
3. Any dependency flagged with CVEs in Phase 0 must be highlighted in the security surface map.
4. If Phase 0 ran in degraded mode, Phase 1 must note this and mark all version comparisons as `[degraded - training estimates]`.

---

## Tool Requirements

| Tool | Required | Used for |
|------|----------|----------|
| File reading | Yes | All source code analysis |
| Terminal / shell access | Recommended | Running detection scripts, grep, wc |
| Directory listing | Yes | Architecture mapping |
| `jq` or JSON parser | Recommended | Cross-referencing Phase 0 output |
| Semantic/text search | Recommended | Finding security-relevant code |

---

## Completion Criteria

Phase 1 is complete when:
- [ ] Technology stack fully identified with detection evidence
- [ ] Architecture mapped with directory purposes and domain boundaries
- [ ] All dependencies inventoried and cross-referenced with Phase 0
- [ ] Code metrics collected (LOC, file counts, complexity hotspots)
- [ ] Security-relevant surface fully mapped (auth, authz, crypto, input, session, network)
- [ ] Configuration analyzed (env vars, build config, feature flags)
- [ ] `code_inventory.json` written with complete data
- [ ] `tech_stack.md` written with version currency analysis
- [ ] No secret values appear in any output

Phase 1 output is consumed by: **Phase 2 (Reconnaissance)**, **Phase 3 (Static Analysis)**, **Phase 4 (Dynamic Testing)**, **Phase 5 (Dependency Audit)**, **Phase 7 (Report Generation)**.
