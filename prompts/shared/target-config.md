# Target Configuration Template

> This template is filled in by the orchestrating agent (or human operator) before starting the pipeline.
> All agents read this configuration to determine scope, capabilities, and execution parameters.
> Save the completed version as `target-config.yaml` in the audit root directory.

---

```yaml
# ============================================================================
# TARGET CONFIGURATION — Comerzio-Sentry Audit Framework
# ============================================================================
# Fill in all fields before starting the pipeline. Fields marked [REQUIRED]
# must be provided. Fields marked [OPTIONAL] have sensible defaults.
# ============================================================================

target:
  # [REQUIRED] Human-readable project name. Used in report headers.
  name: ""

  # [OPTIONAL] Live URL of the deployed application. Leave empty if not deployed
  # or if live testing is not authorized. Used by Phase 2 (Recon) and Phase 4
  # (Exploitation) if live_testing is enabled.
  url: ""

  # [REQUIRED — at least one of repo or local_path] Git repository URL.
  # Used to clone the project if local_path is not provided.
  # Accepts HTTPS or SSH URLs: https://github.com/org/repo or git@github.com:org/repo.git
  repo: ""

  # [REQUIRED — at least one of repo or local_path] Absolute path to a local
  # clone of the target repository. If both repo and local_path are provided,
  # local_path takes precedence (no cloning occurs).
  local_path: ""

  # [REQUIRED] Project type. Determines which analysis heuristics and templates
  # agents use.
  # Valid values:
  #   web-app        — Full-stack web application (default)
  #   api            — Backend API only (no frontend)
  #   library        — Published library/package
  #   mobile-backend — Backend serving mobile clients
  #   monorepo       — Multi-package workspace (agents scan all packages)
  type: "web-app"

scope:
  # [OPTIONAL] URL path patterns that are IN scope for testing.
  # Glob syntax is supported. Default: everything.
  # Only relevant when url is provided and live_testing is true.
  include:
    - "/*"

  # [OPTIONAL] URL path patterns that are OUT of scope.
  # Takes precedence over include. Agents must never test these paths.
  # Example: exclude admin panels that belong to a third-party service.
  exclude:
    - "/admin/*"

  # [OPTIONAL] Whether test credentials (username/password, API keys, tokens)
  # are available in the environment. If true, agents may attempt authenticated
  # testing. If false, agents must only test unauthenticated attack surface.
  # Default: false
  auth_provided: false

  # [OPTIONAL] Whether agents are authorized to perform live exploitation
  # testing against the target URL. If false, Phase 4 (Exploitation) only
  # performs theoretical analysis and proof-of-concept construction without
  # sending actual payloads. Default: false
  live_testing: false

environment:
  # [OPTIONAL] Whether agents can make outbound HTTP requests (e.g., to check
  # npm registry, NVD, GitHub API). If false, Phase 0 falls back to
  # training-data estimates (significantly reduced accuracy). Default: true
  internet_available: true

  # [OPTIONAL] Which tools are available to agents in this execution
  # environment. Agents adapt their methodology based on available tools.
  tools_available:
    # Can agents execute shell commands? Required for version-resolver,
    # dependency analysis, and build system inspection.
    terminal: true

    # Can agents control a browser? Required for client-side XSS testing,
    # CSRF verification, and visual accessibility checks.
    browser: false

    # Can agents perform web searches? Used for researching CVEs,
    # checking documentation, finding public disclosures.
    web_search: true

    # Can agents query the GitHub API? Used for advisory lookups,
    # release checking, and repository metadata.
    github_api: true

    # Are MCP (Model Context Protocol) tools available? Used for
    # code health analysis (CodeScene), browser automation (Playwright),
    # and other integrations.
    mcp_tools: false

  # [OPTIONAL] Primary model being used to execute agents.
  # Used in report metadata. Does not change agent behavior.
  model: "claude-opus-4-6"

  # [OPTIONAL] Whether the execution platform supports spawning sub-agents.
  # If true, Phase 3/4/5 agents run in parallel. If false, the orchestrator
  # executes each agent's prompt sequentially in a single context.
  # Default: true
  sub_agents: true

options:
  # [OPTIONAL] Which phases to execute. Default: all phases [0–7].
  # Phase 0 and Phase 6 cannot be skipped (they are mandatory).
  # Example: [0,1,2,3,6,7] skips exploitation (Phase 4) and extended (Phase 5).
  phases: [0, 1, 2, 3, 4, 5, 6, 7]

  # [OPTIONAL] Skip Phase 4 (Exploitation) entirely. Shorthand for removing
  # 4 from the phases array. Useful when live testing is not authorized and
  # theoretical exploitation analysis is not desired. Default: false
  skip_exploitation: false

  # [OPTIONAL] Include Phase 5 (Extended Analysis). Set to false to skip
  # performance, accessibility, devops, tech debt, legal, and testing coverage
  # analysis. Default: true
  extended_analysis: true

  # [OPTIONAL] Directory path (relative to audit root) where agents save
  # their deliverables. Agents create subdirectories per phase automatically.
  # Default: "deliverables/"
  output_dir: "deliverables/"
```

---

## Field Effects on Pipeline Execution

| Field | Effect When Changed |
|-------|-------------------|
| `target.type` | Changes which framework-specific checks run (e.g., `web-app` enables Next.js/React checks; `api` skips frontend analysis) |
| `scope.auth_provided: false` | Agents skip all authenticated test paths; Phase 3/4 focus on unauthenticated attack surface only |
| `scope.live_testing: false` | Phase 4 agents produce theoretical PoCs only — no payloads are sent to the target |
| `environment.internet_available: false` | Phase 0 uses `[training-estimate]` tags exclusively; all version claims marked low-confidence |
| `environment.tools_available.terminal: false` | Agents cannot run shell commands; version-resolver is disabled; analysis is prompt-only |
| `environment.tools_available.browser: false` | Client-side XSS testing, CSRF verification, and visual accessibility checks are skipped |
| `environment.sub_agents: false` | Phases 3, 4, 5 run sequentially instead of in parallel (slower but works on all platforms) |
| `options.skip_exploitation: true` | Phase 4 is entirely skipped; Phase 6 validates only Phase 3 findings |
| `options.extended_analysis: false` | Phase 5 is entirely skipped; final report omits performance/accessibility/devops/legal sections |
| `options.phases` | Only listed phases execute; unlisted phases produce no deliverables (Phase 0 and 6 always included) |
