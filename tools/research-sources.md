# Internet Research Source Catalog

> Approved research sources for Phase 0 (Internet Research) and Phase 6 (Cross-Validation).
> Sources are organized into tiers that determine epistemic tagging.
> Agents MUST NOT use sources not listed here without explicit authorization in target-config.

---

## Tier 1 — Authoritative

Data from Tier 1 sources is treated as ground truth. Version numbers, advisory data, and package metadata from these sources require no additional corroboration.

**Epistemic tags produced:** `[npm-registry]`, `[github-api]`, or the specific registry tag.

### Package Registries

| Registry | URL | Ecosystem | API Documentation |
|----------|-----|-----------|-------------------|
| npm registry | `registry.npmjs.org` | JavaScript/TypeScript | https://github.com/npm/registry/blob/main/docs/REGISTRY-API.md |
| PyPI | `pypi.org` | Python | https://warehouse.pypa.io/api-reference/ |
| Go module proxy | `proxy.golang.org` | Go | https://go.dev/ref/mod#module-proxy-protocol |
| crates.io | `crates.io` | Rust | https://crates.io/data-access |
| Maven Central | `search.maven.org` | Java/Kotlin/Scala | https://central.sonatype.org/search/rest-api-guide/ |
| NuGet | `api.nuget.org` | .NET/C# | https://learn.microsoft.com/en-us/nuget/api/overview |
| RubyGems | `rubygems.org` | Ruby | https://guides.rubygems.org/rubygems-org-api/ |
| Packagist | `packagist.org` | PHP | https://packagist.org/apidoc |

### Security Databases

| Database | URL | Coverage | API |
|----------|-----|----------|-----|
| GitHub Advisory Database | `github.com/advisories` | Multi-ecosystem | REST + GraphQL |
| NVD (National Vulnerability Database) | `nvd.nist.gov` | Universal (CPE-based) | REST v2.0 |
| MITRE CVE | `cve.mitre.org` | Universal (CVE authority) | REST |
| Snyk Vulnerability DB | `snyk.io/vuln` | Multi-ecosystem | Web only (no free API) |

### Platform APIs

| Platform | URL | Data Available |
|----------|-----|----------------|
| GitHub API | `api.github.com` | Repos, releases, tags, commits, advisories, code search |
| GitLab API | `gitlab.com/api/v4` | Repos, releases, tags (if target hosted on GitLab) |

---

## Tier 2 — Trusted

Data from Tier 2 sources is reliable for documentation facts, best practices, and security guidance. Version numbers from Tier 2 must be cross-referenced against Tier 1 before being treated as ground truth.

**Epistemic tag produced:** `[web-research]`

### Platform & Framework Documentation

| Source | URL | Use For |
|--------|-----|---------|
| MDN Web Docs | `developer.mozilla.org` | Web APIs, HTML/CSS/JS specs, browser compatibility |
| OWASP | `owasp.org` | Security testing methodology, vulnerability classifications, cheat sheets |
| Next.js Docs | `nextjs.org/docs` | Next.js APIs, configuration, security model |
| React Docs | `react.dev` | React APIs, patterns, security considerations |
| NestJS Docs | `docs.nestjs.com` | NestJS architecture, security, guards |
| Prisma Docs | `prisma.io/docs` | ORM usage, query security, migration patterns |
| Drizzle Docs | `orm.drizzle.team` | Drizzle ORM APIs, query builders |
| Express Docs | `expressjs.com` | Express middleware, security, routing |
| Django Docs | `docs.djangoproject.com` | Django security, CSRF, ORM |
| Rails Guides | `guides.rubyonrails.org` | Rails security, ActiveRecord |
| Spring Docs | `docs.spring.io` | Spring Security, dependency injection |
| Vercel Docs | `vercel.com/docs` | Deployment, edge functions, environment variables |
| Cloudflare Docs | `developers.cloudflare.com` | CDN, WAF, Workers security model |
| AWS Docs | `docs.aws.amazon.com` | IAM, S3 policies, Lambda security |

### Standards & References

| Source | URL | Use For |
|--------|-----|---------|
| CWE (Common Weakness Enumeration) | `cwe.mitre.org` | Vulnerability classification IDs |
| CVSS Calculator | `first.org/cvss/calculator` | Severity scoring methodology |
| NIST SP 800-53 | `csf.tools/reference/nist-sp-800-53` | Security control references |
| PCI DSS | `pcisecuritystandards.org` | Payment security requirements |
| GDPR Text | `gdpr-info.eu` | Data protection requirements |
| WCAG 2.1 | `w3.org/WAI/WCAG21` | Accessibility success criteria |

---

## Tier 3 — Reference Only

Data from Tier 3 sources provides context, community perspectives, and architectural patterns. **Never use Tier 3 sources for version facts or security claims** unless corroborated by a Tier 1 or Tier 2 source.

**Epistemic tag produced:** `[training-estimate]` (unless corroborated — then use the corroborating source's tag)

### Community Platforms

| Source | URL | Acceptable Uses | NOT Acceptable For |
|--------|-----|-----------------|-------------------|
| Stack Overflow | `stackoverflow.com` | Common patterns, debugging approaches, architectural context | Version numbers, security claims |
| Reddit (r/netsec, r/webdev, etc.) | `reddit.com` | Incident discussions, community sentiment, tool recommendations | Version numbers, vulnerability confirmation |
| Hacker News | `news.ycombinator.com` | Release announcements, incident reports, security discussions | Version verification, CVE details |
| Dev.to | `dev.to` | Tutorial patterns, architectural approaches | Security claims, version facts |
| Medium | `medium.com` | Design patterns, experience reports | Any factual claims without corroboration |

### Social Media

| Source | URL | Acceptable Uses | NOT Acceptable For |
|--------|-----|-----------------|-------------------|
| Twitter/X | `x.com` | Release announcements from official accounts, incident disclosures | Version verification, security claims |
| Mastodon | Various instances | Same as Twitter/X | Same as Twitter/X |

### Blog Posts

Blog posts from **official project blogs** (e.g., `nextjs.org/blog`, `blog.rust-lang.org`) are treated as Tier 2.  
All other blog posts are Tier 3.

---

## Tagging Decision Tree

```
Is the data from a package registry API response?
  → YES: Tag with registry-specific tag ([npm-registry], etc.)
  → NO: Continue ↓

Is the data from GitHub/GitLab API?
  → YES: Tag [github-api]
  → NO: Continue ↓

Is the data from official documentation or a security database?
  → YES: Tag [web-research]
  → NO: Continue ↓

Is the data from a community source (SO, Reddit, blogs)?
  → Can you corroborate with Tier 1/2?
    → YES: Tag with the corroborating source's tag
    → NO: Tag [training-estimate] and flag for Phase 6 validation
  → NO: Continue ↓

Is the data from your training data / general knowledge?
  → YES: Tag [training-estimate] and flag for Phase 6 validation
  → NO: Do not include the claim — state "Unable to verify"
```

---

## Source Freshness Policy

| Source Tier | Maximum Age for Version Data | Maximum Age for Security Data |
|-------------|------------------------------|-------------------------------|
| Tier 1 | Must be queried live (no caching across audits) | Must be queried live |
| Tier 2 | Documentation may be up to 30 days old | Security guidance is evergreen (check date) |
| Tier 3 | Not used for version data | Not used for security claims |

If `environment.internet_available` is `false` in `target-config.yaml`, all claims default to `[training-estimate]` with `confidence: low`, and the Phase 0 deliverable must prominently state that no live verification was performed.
