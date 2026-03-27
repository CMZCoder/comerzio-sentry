# Comerzio-Sentry

**AI-Native Full-Spectrum Audit Framework**

A comprehensive, agent-agnostic audit tool that performs deep analysis of any software project across security, architecture, performance, accessibility, DevOps, and 10+ additional domains. Works with any AI agent (Claude, Codex, GPT, Gemini) — no external API keys required.

## What It Does

Comerzio-Sentry orchestrates 20+ specialized analysis agents that execute in a structured pipeline to produce a comprehensive audit report. It includes:

- **Internet Research Agent**: Live web lookups for current versions, CVEs, best practices
- **Active Watcher**: Overseer agent that monitors all agents for policy drift and accuracy
- **Self-Validation**: Cross-checks findings against multiple sources before reporting
- **Multi-Agent Spawning**: Any AI agent can read the pipeline and spawn the required sub-agents

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    COMERZIO-SENTRY                          │
│                                                             │
│  ┌─────────┐  ┌──────────────────────────────────────────┐ │
│  │ WATCHER │◀─│  Pipeline Execution                      │ │
│  │ (active │  │                                          │ │
│  │ overseer│  │  Phase 0: Internet Research (MANDATORY)  │ │
│  │ agent)  │  │  Phase 1: Pre-Recon Code Analysis        │ │
│  │         │  │  Phase 2: Reconnaissance                 │ │
│  │ Monitors│  │  Phase 3: Vulnerability Analysis (5x)    │ │
│  │ drift,  │  │  Phase 4: Exploitation Testing (5x)      │ │
│  │ accuracy│  │  Phase 5: Extended Analysis (7x)          │ │
│  │ policy  │  │  Phase 6: Cross-Validation               │ │
│  └─────────┘  │  Phase 7: Report Generation              │ │
│               └──────────────────────────────────────────┘ │
│                                                             │
│  Contract Policy: POLICY.md (autonomous binding)            │
│  Agent Definitions: agents/manifest.json                    │
└─────────────────────────────────────────────────────────────┘
```

## Quick Start

### For VS Code Copilot (Claude/Opus)
```
User: "Run Comerzio-Sentry against https://example.com with source at /path/to/repo"
Agent: Reads pipeline/overview.md → Executes all phases → Produces report
```

### For Codex (CLI or VS Code)
```
codex "Read /home/void/comerzio-sentry/pipeline/overview.md and execute the 
Comerzio-Sentry audit pipeline against https://example.com with source at /path/to/repo"
```

### For Any AI Agent
```
Read the file at /path/to/comerzio-sentry/pipeline/overview.md.
Follow every instruction exactly. Execute all phases.
Target: https://example.com
Source: /path/to/repo
```

## Directory Structure

```
comerzio-sentry/
├── README.md                    (this file)
├── POLICY.md                    (contract policy — autonomous binding)
├── pipeline/
│   ├── overview.md              (master pipeline specification)
│   ├── phase-0-research.md      (internet research — MANDATORY first)
│   ├── phase-1-prerecon.md      (source code analysis)
│   ├── phase-2-recon.md         (live reconnaissance)
│   ├── phase-3-vuln.md          (vulnerability analysis — 5 domains)
│   ├── phase-4-exploit.md       (exploitation testing — 5 domains)
│   ├── phase-5-extended.md      (extended analysis — 7 domains)
│   ├── phase-6-validation.md    (cross-validation & accuracy checks)
│   └── phase-7-report.md        (final report generation)
├── watcher/
│   ├── protocol.md              (watcher agent specification)
│   └── drift-checks.md          (policy drift detection rules)
├── prompts/
│   ├── core/                    (security analysis prompts)
│   ├── extended/                (non-security domain prompts)
│   └── shared/                  (shared fragments & rules)
├── tools/
│   ├── version-resolver.md      (npm/pypi/maven version lookup)
│   └── research-sources.md      (approved research sources)
├── agents/
│   └── manifest.json            (all agent definitions)
├── docker/
│   └── docker-compose.yml       (optional containerized execution)
└── examples/
    └── wepublish-audit/         (reference audit output)
```

## Key Innovations

| Feature | Traditional Audit Tools | Comerzio-Sentry |
|---------|------------------------|------------------|
| Agent runtime | Single vendor lock-in | Any AI agent (Opus, Codex, GPT, Gemini) |
| Internet research | Manual / none | Mandatory Phase 0 with live lookups |
| Active watcher | None | Real-time policy drift detection |
| Contract policy | None | Autonomous binding POLICY.md |
| Epistemic tagging | None | Every claim tagged with source |
| Self-validation | None | Phase 6 cross-validation |
| Analysis domains | Security only | 12+ (full spectrum) |
| Version accuracy | Training data guesses | Live npm/GitHub registry lookups |
| Dependencies | Docker + API keys | Zero dependencies (reads instructions) |

## License

AGPL-3.0
