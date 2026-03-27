# Quickstart: Running Your First Audit

This guide walks through running Comerzio-Sentry against a target codebase. Pick the option that matches your AI agent setup.

---

## Prerequisites

- A target codebase (local clone or GitHub repo URL)
- The `comerzio-sentry/` directory (this framework)
- An AI agent with terminal access (VS Code Copilot, Claude Code, Codex, etc.)

---

## Option A: VS Code with Claude Opus / GitHub Copilot

Best for: Interactive audits with sub-agent support.

1. **Open the target project** in VS Code.

2. **Make the framework accessible** — either copy `comerzio-sentry/` into your workspace or note its absolute path (e.g., `/home/you/comerzio-sentry`).

3. **Start the pipeline.** Tell Copilot or Claude:

   ```
   Read /path/to/comerzio-sentry/POLICY.md, then read
   /path/to/comerzio-sentry/pipeline/overview.md.
   Execute the Comerzio-Sentry pipeline against this codebase.
   ```

4. **The agent will**:
   - Execute phases 0–7 sequentially
   - Spawn sub-agents for parallel work in Phases 3–4 (if supported)
   - Write deliverables to `deliverables/` after each phase
   - Produce a final `deliverables/FINAL_REPORT.md`

> **Tip:** If the agent stalls, feed the next phase file explicitly:
> "Now execute Phase 2. Read `pipeline/phase-2-static-analysis.md` and `prompts/extended/static-analysis.md`."

---

## Option B: OpenAI Codex

Best for: Automated batch audits (no sub-agent support).

1. **Provide context** — upload or paste `POLICY.md` and `pipeline/overview.md` into the Codex environment.

2. **Execute sequentially** — Codex doesn't support sub-agents, so feed each phase one at a time:

   ```
   Phase 0: Read pipeline/phase-0-research.md → execute → save deliverables
   Phase 1: Read pipeline/phase-1-recon.md → execute → save deliverables
   Phase 2: Read pipeline/phase-2-static-analysis.md → execute → save deliverables
   ...continue through Phase 7
   ```

3. **Between phases**, feed the previous phase's deliverables as context for the next phase.

---

## Option C: Claude Code SDK / Anthropic API

Best for: Programmatic pipelines, CI integration, parallel phase execution.

1. **Clone the target repo** locally.

2. **Start the pipeline** — provide `POLICY.md` + `pipeline/phase-0-research.md` as system prompt:

   ```bash
   # Pseudocode — adapt to your SDK
   claude_session = create_session(
       system_prompt = read("POLICY.md") + read("pipeline/phase-0-research.md"),
       tools = ["terminal", "file_read", "file_write"]
   )
   claude_session.send("Execute Phase 0 against /path/to/target")
   ```

3. **Pipe deliverables between phases** — append prior phase outputs to the next phase's context.

4. **For Phases 3–4 parallel agents**, use the batch API or concurrent requests:
   ```bash
   # Phase 3: Run vulnerability-class agents in parallel
   parallel_requests = [
       create_request(prompt=read("prompts/extended/injection.md")),
       create_request(prompt=read("prompts/extended/auth-authz.md")),
       create_request(prompt=read("prompts/extended/crypto.md")),
       # ...one per vulnerability class
   ]
   results = batch_execute(parallel_requests)
   ```

---

## Option D: With Docker

Best for: Isolated tool execution, reproducible environments, safe exploitation testing.

1. **Start the container:**
   ```bash
   cd comerzio-sentry/docker/
   
   # Mount target codebase
   cp -r /path/to/target ./target/
   # Or symlink: ln -s /path/to/target ./target
   
   # Set credentials (optional)
   export GITHUB_TOKEN="ghp_..."
   export SENTRY_TARGET_URL="https://target-app.example.com"
   
   docker compose up -d
   ```

2. **The agent uses the container for tool execution:**
   ```bash
   # Agent runs commands inside the container
   docker compose exec sentry-workspace nmap -sV target-app.example.com
   docker compose exec sentry-workspace nikto -h https://target-app.example.com
   docker compose exec sentry-workspace sqlmap --help
   ```

3. **Deliverables** are saved to `docker/deliverables/` on the host (mounted volume).

4. **Tear down** when done:
   ```bash
   docker compose down
   ```

---

## Sample Execution Log

Here's what a typical audit run looks like (abbreviated):

```
═══════════════════════════════════════════════════════════
  COMERZIO-SENTRY — Phase 0: Research & Threat Intelligence
═══════════════════════════════════════════════════════════

[Phase 0] Identifying technology stack...
  → Framework: Next.js 14.2.3
  → Runtime: Node.js 22
  → Database: PostgreSQL via Drizzle ORM
  → Auth: NextAuth.js v5

[Phase 0] Querying CVE databases...
  → Found 3 CVEs for next@14.2.3
  → Found 1 advisory for drizzle-orm@0.30.x

[Phase 0] Analyzing npm dependency tree...
  → 847 total dependencies
  → 12 with known advisories (3 high, 9 moderate)

✓ Deliverable: deliverables/phase-0-research-report.md

═══════════════════════════════════════════════════════════
  Phase 1: Reconnaissance & Attack Surface Mapping
═══════════════════════════════════════════════════════════

[Phase 1] Enumerating routes...
  → 47 API routes (app/api/**)
  → 23 pages with server actions
  → 8 middleware rules

[Phase 1] Mapping authentication boundaries...
  → 31 protected routes
  → 16 public routes
  → 3 routes with inconsistent auth checks ⚠

✓ Deliverable: deliverables/phase-1-attack-surface.md

═══════════════════════════════════════════════════════════
  Phase 2: Static Analysis
═══════════════════════════════════════════════════════════

[Phase 2] Scanning for injection sinks...
  → 4 potential SQL injection points
  → 7 potential XSS sinks (dangerouslySetInnerHTML)
  → 2 command injection candidates

[Phase 2] Analyzing authentication flows...
  → Session fixation risk in /api/auth/callback
  → Missing CSRF token on 2 state-changing routes

✓ Deliverable: deliverables/phase-2-static-findings.md

═══════════════════════════════════════════════════════════
  Phases 3–4: Deep Dive + Exploitation (parallel)
═══════════════════════════════════════════════════════════

[Agent: injection]     → Confirmed SQLi in /api/search?q= (CRITICAL)
[Agent: auth-authz]    → IDOR in /api/users/[id]/settings (HIGH)
[Agent: crypto]        → Weak PBKDF2 iterations: 1000 (MEDIUM)
[Agent: data-exposure] → API key leaked in client bundle (HIGH)
[Agent: ssrf]          → No SSRF vectors found ✓

✓ Deliverable: deliverables/phase-3-deep-dive.md
✓ Deliverable: deliverables/phase-4-exploitation-evidence.md

═══════════════════════════════════════════════════════════
  Phases 5–7: Report, Recommendations, Verification
═══════════════════════════════════════════════════════════

[Phase 5] Cross-referencing findings...
  → 14 unique findings (2 critical, 3 high, 5 medium, 4 low)
  → Deduplicated 3 overlapping reports

[Phase 6] Generating remediation plan...
  → Priority-ordered fix list with code examples

[Phase 7] Final evidence collection...
  → All PoCs verified and documented

✓ FINAL REPORT: deliverables/FINAL_REPORT.md
  → 14 findings | 2 Critical | 3 High | 5 Medium | 4 Low
  → Executive summary + technical details + remediation guidance
```

---

## What's Next?

- **Customize scoping**: Edit `POLICY.md` to adjust what's in/out of scope
- **Add prompts**: Create specialized prompts in `prompts/extended/` for your target's tech stack
- **CI integration**: Run Phase 0–2 in CI on every PR for continuous security monitoring
