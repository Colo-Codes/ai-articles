# Claude Code Project Awareness — Complete Reference

> How Claude Code discovers, loads, and uses project context files (CLAUDE.md, rules, MEMORY.md).
> Derived from source code analysis of Claude Code's internals (April 2026).

---

## Table of Contents

1. [Overview](#overview)
2. [Loading Hierarchy & Priority](#loading-hierarchy--priority)
3. [CLAUDE.md Files](#claudemd-files)
4. [Rules System (.claude/rules/)](#rules-system-clauderules)
5. [MEMORY.md & Auto-Memory System](#memorymd--auto-memory-system)
6. [System Prompt Assembly](#system-prompt-assembly)
7. [When to Use What](#when-to-use-what)
8. [Best Practices Cheat Sheet](#best-practices-cheat-sheet)

---

## Overview

Claude Code uses three complementary systems to maintain project awareness:

| System | Purpose | Persistence | Scope |
|--------|---------|-------------|-------|
| **CLAUDE.md** | Always-on project instructions | On disk (git-tracked or local) | Per-project or global |
| **.claude/rules/** | Modular, optionally conditional rules | On disk (git-tracked) | Per-project, per-file-type |
| **MEMORY.md + memory files** | Persistent cross-conversation memory | `~/.claude/projects/` | Per-project, per-user |

All three are injected into Claude's context at conversation start, but through different mechanisms and at different priority levels.

---

## Loading Hierarchy & Priority

Files load in this exact order — **later = higher priority** (the model pays more attention to content loaded later):

| Priority | Type | Location(s) | Description |
|----------|------|-------------|-------------|
| 1 (lowest) | **Managed** | `/etc/claude-code/CLAUDE.md` + `.claude/rules/*.md` | System-wide admin/policy rules |
| 2 | **User** | `~/.claude/CLAUDE.md` + `~/.claude/rules/*.md` | Personal global instructions |
| 3 | **Project** | `CLAUDE.md`, `.claude/CLAUDE.md`, `.claude/rules/*.md` | Repo instructions (git-tracked) |
| 4 | **Local** | `CLAUDE.local.md` | Private per-project instructions |
| 5 (highest) | **AutoMem** | `~/.claude/projects/<cwd>/memory/MEMORY.md` | Auto-memory index |

### Directory Traversal

Project and Local files are discovered by walking from the **filesystem root up to the current working directory**. Files closer to CWD load later and have higher priority. This enables monorepo patterns:

```
/repo/CLAUDE.md                    ← loads first (general repo rules)
/repo/packages/api/CLAUDE.md       ← loads second (API-specific rules, higher priority)
```

The walk stops at the git repository root. In git worktrees, duplicate loading from the main repo is prevented.

### Disabling Mechanisms

| Mechanism | Effect |
|-----------|--------|
| `CLAUDE_CODE_DISABLE_CLAUDE_MDS=1` | Disables all CLAUDE.md loading |
| `--bare` flag | Skips auto-discovery (but honors `--add-dir`) |
| `claudeMdExcludes` in settings.json | Glob patterns to exclude specific files |
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` | Disables auto-memory system |

---

## CLAUDE.md Files

### File Locations

| File | Location | Purpose | Git-tracked? |
|------|----------|---------|--------------|
| `CLAUDE.md` | Project root | Team project instructions | Yes |
| `.claude/CLAUDE.md` | Project root | Alternative location (same priority) | Yes |
| `CLAUDE.local.md` | Project root | Personal project instructions | No (gitignore) |
| `~/.claude/CLAUDE.md` | Home directory | Global personal instructions | N/A |

### How Content is Injected

CLAUDE.md content is wrapped in a `<system-reminder>` tag and injected as the **first user message** (not the system prompt), preceded by this instruction:

> *"Codebase and user instructions are shown below. Be sure to adhere to these instructions. IMPORTANT: These instructions OVERRIDE any default behavior and you MUST follow them exactly as written."*

Each file is labeled with its source:
- Project: `"(project instructions, checked into the codebase)"`
- Local: `"(user's private project instructions, not checked in)"`
- User: `"(user's private global instructions for all projects)"`

### Size Limits

- **Recommended max**: 40,000 characters per file (soft limit, advisory only)
- Files exceeding this generate a warning but still load
- Total CLAUDE.md content competes for context window space

### @include Directive

CLAUDE.md files can reference other files using `@` notation:

```markdown
# Project Standards

@./docs/coding-standards.md
@./docs/api-conventions.md
@~/global-rules.md
```

**Rules:**
- Syntax: `@path`, `@./relative`, `@~/home`, `@/absolute`
- Works only in **leaf text nodes** (not inside code blocks or inline code)
- Max include depth: **5 levels**
- Circular references are automatically prevented
- Non-existent files are silently ignored
- Only text file extensions are included (70+ supported: .md, .ts, .py, .json, etc.)
- Escaped spaces supported: `@path\ with\ spaces.md`
- Fragment identifiers stripped: `@file.md#section` resolves to `@file.md`

### HTML Comment Stripping

Block-level HTML comments are **automatically removed** before injection:

```markdown
<!-- Internal note: update this when v3 ships -->
Use the v2 API for all requests.
```

Claude will only see "Use the v2 API for all requests." This is useful for team notes that shouldn't influence Claude's behavior.

- Only block-level comments (on their own line) are stripped
- Comments inside code blocks and inline code are preserved
- Unclosed comments (`<!--` without `-->`) are left in place to prevent accidental content loss

### Frontmatter

YAML frontmatter between `---` delimiters is parsed and stripped from content before injection. In CLAUDE.md files, frontmatter is mainly used for the `paths:` field in rule files (see next section).

### Exclusion via Settings

Add glob patterns to `claudeMdExcludes` in your settings.json to skip specific files:

```json
{
  "claudeMdExcludes": [
    "/path/to/unwanted/CLAUDE.md",
    "**/vendor/**/CLAUDE.md"
  ]
}
```

- Uses picomatch for glob matching
- Symlink-aware (resolves real paths for matching)
- Cannot exclude Managed (admin policy) files

### What to Put in CLAUDE.md

**Good content:**
- Project architecture overview and key design decisions
- Coding conventions (naming, patterns, error handling)
- Testing requirements and patterns
- Build/deploy commands and workflows
- Framework-specific conventions
- API design patterns

**Avoid:**
- File trees or directory listings (Claude can explore)
- Git history (Claude can run git commands)
- Content that changes frequently (use memory instead)
- Duplicating what's in README.md or other docs (use @include)

---

## Rules System (.claude/rules/)

### Directory Structure

```
.claude/
  rules/
    testing.md          ← unconditional rule (always loaded)
    security.md         ← unconditional rule
    react-patterns.md   ← conditional rule (only for *.tsx files)
    sql/
      conventions.md    ← subdirectories supported
```

Rules are also supported at other levels:
- `~/.claude/rules/*.md` — User-level rules (apply to all projects)
- `/etc/claude-code/.claude/rules/*.md` — Managed/admin rules

### Unconditional vs Conditional Rules

**Unconditional rules** (no `paths:` frontmatter) are loaded eagerly at session start, exactly like CLAUDE.md content:

```markdown
# Testing Standards

Always use vitest. Never use jest.
Use describe/it blocks with descriptive names.
```

**Conditional rules** have a `paths:` frontmatter field and are **lazy-loaded only when Claude touches matching files**:

```markdown
---
paths: "**/*.test.ts, **/*.spec.ts"
---

# Test File Rules

Use vitest with describe/it blocks.
Mock external services, not internal modules.
Always clean up test fixtures in afterEach.
```

### Glob Pattern Syntax

The `paths:` field uses gitignore-style patterns:

```yaml
# Single pattern
paths: "src/**/*.tsx"

# Multiple patterns (comma-separated)
paths: "**/*.test.ts, **/*.spec.ts"

# Brace expansion
paths: "src/**/*.{ts,tsx}"

# Directory matching (/** suffix is auto-stripped)
paths: "src/api/**"
```

**Resolution base:**
- For **Project rules**: relative to the parent of the `.claude/` directory
- For **Managed/User rules**: relative to the original CWD (project root)

### How Conditional Rules Activate

1. Claude reads or edits a file
2. The attachments system (`attachments.ts`) checks the file path against all conditional rule patterns
3. Matching rules are injected into that specific turn's context
4. Non-matching rules consume zero context window

This makes conditional rules very context-efficient — put verbose, file-type-specific guidance behind appropriate globs.

### @include in Rules

Rules files support the same `@include` directive as CLAUDE.md files, with the same depth limit (5 levels) and circular reference prevention.

### InstructionsLoaded Hooks

You can configure hooks in `settings.json` that fire when instruction files load:

```json
{
  "hooks": {
    "InstructionsLoaded": [
      {
        "command": "echo 'Loaded: $FILE_PATH ($MEMORY_TYPE, $LOAD_REASON)'"
      }
    ]
  }
}
```

Available metadata: `file_path`, `memory_type`, `load_reason`, `globs`, `trigger_file_path`, `parent_file_path`.

### Best Practices for Rules

1. **One concern per file**: `testing.md`, `api-conventions.md`, `security.md`
2. **Use conditional rules for file-type specifics**: React rules behind `**/*.tsx`, SQL rules behind `**/*.sql`
3. **Keep rules focused and actionable**: Instructions, not descriptions
4. **Leverage subdirectories**: `rules/frontend/`, `rules/backend/`, `rules/testing/`
5. **Commit to git**: Rules evolve with the codebase

---

## MEMORY.md & Auto-Memory System

### Architecture

The auto-memory system lives at:

```
~/.claude/projects/<sanitized-cwd>/memory/
├── MEMORY.md              ← Index file (always loaded, max 200 lines)
├── user_role.md           ← Individual memory file
├── feedback_testing.md    ← Individual memory file
├── project_auth_rewrite.md
└── reference_linear.md
```

The path can be customized:
- `CLAUDE_COWORK_MEMORY_PATH_OVERRIDE` env var (full path override)
- `autoMemoryDirectory` in settings.json (supports `~/` expansion)
- `CLAUDE_CODE_REMOTE_MEMORY_DIR` env var (for remote mode)

### MEMORY.md — The Index File

MEMORY.md is an **index**, not a memory itself. It's always loaded into the conversation context.

**Limits:**
- **200 lines max** (truncated with warning if exceeded)
- **25KB max** (truncated with warning if exceeded)
- Each entry should be **one line, under ~150 characters**

**Format:**
```markdown
- [User Role](user_role.md) — Senior backend engineer, Go expert, new to React
- [Testing Policy](feedback_testing.md) — Integration tests only, no mocks for DB
- [Auth Rewrite](project_auth_rewrite.md) — Legal/compliance driven, deadline March 15
- [Bug Tracker](reference_linear.md) — Pipeline bugs in Linear project INGEST
```

**Key rules:**
- Never write memory content directly into MEMORY.md
- No frontmatter in MEMORY.md
- Keep entries concise — the model uses these to know what memories exist

### Individual Memory Files

Each memory is stored in its own `.md` file with YAML frontmatter:

```markdown
---
name: testing policy
description: Integration tests must use real database, not mocks — compliance requirement
type: feedback
---

Integration tests must hit a real database, not mocks.

**Why:** Prior incident (Q4 2025) where mock/prod divergence masked a broken migration that caused 2h downtime.

**How to apply:** When writing tests for any database operation, always use the test database connection. Only mock external HTTP services.
```

### Frontmatter Fields

| Field | Required | Purpose |
|-------|----------|---------|
| `name` | Yes | Memory title |
| `description` | Yes | One-line summary — **this is what Sonnet uses to decide relevance** |
| `type` | Yes | One of: `user`, `feedback`, `project`, `reference` |

### Memory Types

#### `user` — Who is the user

Personal information about the user's role, expertise, and preferences.

```markdown
---
name: user profile
description: Senior Go engineer, new to React, prefers terse responses
type: user
---

- Senior backend engineer with 10 years Go experience
- New to React and this project's frontend
- Prefers concise responses without trailing summaries
- Frame frontend explanations in terms of backend analogues
```

**When to save:** Learning about user's role, expertise, preferences, or working style.

#### `feedback` — How to work

Corrections and validated approaches — both what to avoid and what to keep doing.

```markdown
---
name: no database mocks
description: Integration tests must use real DB, not mocks — prior incident with mock/prod divergence
type: feedback
---

Integration tests must hit a real database, not mocks.

**Why:** Q4 2025 incident — mocked tests passed but prod migration failed, causing 2h downtime.

**How to apply:** For any test touching database operations, use the test database. Only mock external HTTP services.
```

**When to save:**
- User corrects your approach ("don't do X", "stop doing Y")
- User confirms a non-obvious approach worked ("yes exactly", "perfect")
- Include **Why** and **How to apply** for edge-case judgment

#### `project` — What's happening

Ongoing work, deadlines, initiatives, and decisions not derivable from code or git.

```markdown
---
name: merge freeze march 2026
description: Merge freeze starts 2026-03-05 for mobile release cut — flag non-critical PRs
type: project
---

Merge freeze begins 2026-03-05 for mobile team release branch cut.

**Why:** Mobile team cutting a release branch; non-critical merges risk destabilizing the build.

**How to apply:** Flag any non-critical PR work scheduled after March 5. Critical bug fixes still OK.
```

**When to save:** Learning who is doing what, why, or by when. Always convert relative dates to absolute dates.

#### `reference` — Where to look

Pointers to external systems, dashboards, and documentation.

```markdown
---
name: oncall dashboard
description: Grafana oncall latency dashboard — check when editing request-path code
type: reference
---

grafana.internal/d/api-latency is the oncall latency dashboard.

**How to apply:** When editing request handling code, note that changes here can page oncall via this dashboard. Be conservative with performance-affecting changes.
```

**When to save:** Learning about resources in external systems (Linear, Grafana, Slack, Notion, etc.)

### How Memories Are Recalled

Memories are **NOT all loaded at once**. The recall system works in two phases:

**Phase 1 — MEMORY.md index (always in context):**
The index file is always present, giving Claude awareness of what memories exist.

**Phase 2 — Relevance prefetch (per query):**
1. `scanMemoryFiles()` reads frontmatter headers from all `.md` files in the memory directory
2. A **Sonnet side-query** ranks available memories against the user's current query
3. Up to **5 most relevant memories** are selected and injected into context
4. Max 200 memory files scanned, sorted newest-first by modification time
5. Each surfaced memory is capped at **200 lines / 4KB**
6. Session total bytes are capped to prevent context bloat
7. Already-surfaced memories are excluded from subsequent selections

**The `description` field is critical** — it's the primary signal Sonnet uses to decide which memories are relevant to the current query. Write specific, searchable descriptions.

### Staleness Handling

Memories older than 1 day get an automatic freshness caveat:

> *"This memory is X days old. Memories are point-in-time observations, not live state — claims about code behavior or file:line citations may be outdated. Verify against current code before asserting as fact."*

This prevents Claude from asserting stale information as current truth.

### Automatic Memory Extraction

Claude Code includes a **background memory extraction agent** that runs at the end of each conversation turn. It analyzes the interaction and saves relevant memories automatically — you don't always need to explicitly ask Claude to remember things.

The extraction agent:
- Runs as a fork of the main conversation (shares prompt cache)
- Only runs when auto-memory is enabled
- Skips ranges where the main agent already wrote memories
- Controlled by feature flag (`tengu_passport_quail`)

### Agent Memory (Sub-agents)

Sub-agents spawned via the Agent tool have separate memory scopes:

| Scope | Location | Purpose |
|-------|----------|---------|
| User | `~/.claude/agent-memory/<agentType>/` | Per-user agent memory |
| Project | `./.claude/agent-memory/<agentType>/` | Per-project agent memory |
| Local | `./.claude/agent-memory-local/<agentType>/` | Private project agent memory |

### What NOT to Save as Memory

- **Code patterns, conventions, architecture** — derivable from reading the code
- **File paths or project structure** — derivable from glob/grep
- **Git history or who-changed-what** — use `git log` / `git blame`
- **Debugging solutions** — the fix is in the code, context in the commit message
- **Anything in CLAUDE.md** — already loaded every session
- **Ephemeral task details** — use tasks/plans for current-conversation state

Even when the user explicitly asks to save something like a PR list, ask what was *surprising* or *non-obvious* about it — that's the part worth keeping.

### Memory Enablement Chain

First match wins:

1. `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` → disabled
2. `--bare` flag → disabled
3. Remote mode without `CLAUDE_CODE_REMOTE_MEMORY_DIR` → disabled
4. `autoMemoryEnabled: false` in settings.json → disabled
5. Default → **enabled**

---

## System Prompt Assembly

Understanding where each context source lands in the actual prompt:

### Prompt Structure

```
┌─────────────────────────────────────────────────┐
│ SYSTEM PROMPT (Static Prefix)                   │  ← Globally cached
│   - Claude Code identity and intro              │
│   - System instructions                         │
│   - Task guidance                               │
│   - Tool usage instructions                     │
│   - Tone and style                              │
├─────────────────────────────────────────────────┤
│ __SYSTEM_PROMPT_DYNAMIC_BOUNDARY__              │  ← Cache boundary
├─────────────────────────────────────────────────┤
│ SYSTEM PROMPT (Dynamic Sections)                │  ← Per-session
│   - Session guidance                            │
│   - Memory prompt (behavioral instructions)     │
│   - Environment info                            │
│   - Language settings                           │
│   - MCP server instructions                     │
│   - Output style                                │
├─────────────────────────────────────────────────┤
│ FIRST USER MESSAGE                              │  ← <system-reminder>
│   <system-reminder>                             │
│   # claudeMd                                    │
│   {All CLAUDE.md + rules content}               │
│   # currentDate                                 │
│   Today's date is 2026-04-01.                   │
│   </system-reminder>                            │
├─────────────────────────────────────────────────┤
│ CONVERSATION                                    │
│   User messages + assistant responses           │
│   (with relevant memories injected per-turn)    │
└─────────────────────────────────────────────────┘
```

### Key Architecture Decisions

1. **CLAUDE.md is NOT in the system prompt** — it's in a `<system-reminder>` as the first user message
2. **The static prefix is globally cached** across conversations — changes to CLAUDE.md don't break this cache
3. **Memory behavioral instructions** (how to save/recall) are in the dynamic system prompt section
4. **Relevant memories** are injected per-turn as attachments, not in the system prompt
5. **Conditional rules** are lazy-loaded per-turn when files are touched

### Caching Behavior

| Content | Cache Scope | Refresh Trigger |
|---------|-------------|-----------------|
| Static system prompt | Global (shared across sessions) | Never |
| Dynamic sections (memory prompt, env) | Per-session | `/clear` or `/compact` |
| CLAUDE.md content | Per-session (memoized) | `/clear` or `/compact` |
| Relevant memories | Per-turn | Every user message |
| Conditional rules | Per-turn | When matching files touched |

---

## When to Use What

### Decision Matrix

| Need | Use This | Why |
|------|----------|-----|
| Team coding standards (always-on) | `CLAUDE.md` or `.claude/rules/*.md` | Loaded every session, git-tracked |
| File-type-specific guidance | `.claude/rules/*.md` with `paths:` | Context-efficient, only loads when needed |
| Personal preferences (all projects) | `~/.claude/CLAUDE.md` | Global, private |
| Personal preferences (this project) | `CLAUDE.local.md` | Project-specific, private |
| "I'm a backend engineer" | Memory (`user` type) | Persists across conversations |
| "Don't mock the database" | Memory (`feedback`) or rule | Memory if project-specific; rule if universal |
| "Merge freeze starts March 5" | Memory (`project` type) | Temporal, not a permanent rule |
| "Bugs tracked in Linear INGEST" | Memory (`reference` type) | External system pointer |
| Current task breakdown | Tasks (not memory) | Current-conversation only |
| Implementation approach | Plan (not memory) | Current-conversation only |

### CLAUDE.md vs Rules vs Memory

```
                    Permanent ◄──────────────────────► Temporal
                    
  CLAUDE.md         ████████████████░░░░░░░░░░░░░░░░░
  Rules             ████████████████░░░░░░░░░░░░░░░░░
  Memory (feedback) ░░░░░████████████████░░░░░░░░░░░░
  Memory (user)     ░░░░░████████████████████░░░░░░░░
  Memory (project)  ░░░░░░░░░░░░░████████████████████
  Memory (reference)░░░░░████████████████████░░░░░░░░
  
                    Universal ◄──────────────────────► Personal
                    
  CLAUDE.md         ████████████████░░░░░░░░░░░░░░░░░
  Rules             ████████████████░░░░░░░░░░░░░░░░░
  CLAUDE.local.md   ░░░░░░░░░░░░░░░░░████████████████
  ~/.claude/CLAUDE  ░░░░░░░░░░░░░░░░░████████████████
  Memory            ░░░░░░░░░░░░░░░░░████████████████
```

---

## Best Practices Cheat Sheet

### CLAUDE.md

- **Do**: Architecture overview, coding conventions, testing requirements, build commands
- **Don't**: File trees, git history, frequently-changing info
- **Size**: Under 40K characters
- **Use @include**: Reference external docs instead of duplicating
- **Use HTML comments**: For internal team notes Claude shouldn't see
- **Use CLAUDE.local.md**: For personal preferences (gitignore it)

### .claude/rules/

- **One file per concern**: `testing.md`, `security.md`, `api-conventions.md`
- **Use conditional rules**: Put file-type-specific guidance behind `paths:` globs
- **Use subdirectories**: `rules/frontend/`, `rules/backend/`
- **Keep rules actionable**: Instructions, not descriptions
- **Commit to git**: Rules evolve with the codebase

### MEMORY.md

- **Index only**: One-line entries, link to detail files
- **Max 200 lines / 25KB**: Keep entries under ~150 chars
- **No frontmatter**: MEMORY.md is just a list of links
- **Prune regularly**: Remove stale project memories

### Memory Files

- **Write good descriptions**: Specific, searchable — Sonnet uses these for relevance ranking
- **Use structured format**: Rule/fact → **Why:** → **How to apply:**
- **Convert dates**: "Thursday" → "2026-03-05"
- **Don't duplicate CLAUDE.md**: If it's permanent, put it in CLAUDE.md
- **Don't store derivable info**: No code patterns, architecture, file paths, git history
- **Four types only**: `user`, `feedback`, `project`, `reference`

### Example Project Setup

```
my-project/
├── CLAUDE.md                           # Team instructions (git-tracked)
├── CLAUDE.local.md                     # Personal prefs (gitignored)
├── .claude/
│   ├── CLAUDE.md                       # Alternative location
│   └── rules/
│       ├── testing.md                  # Always loaded
│       ├── security.md                 # Always loaded
│       ├── react-patterns.md           # paths: "**/*.tsx"
│       ├── api-conventions.md          # paths: "src/api/**"
│       └── sql/
│           └── conventions.md          # paths: "**/*.sql"
│
│   # Auto-managed (don't edit directly):
│   └── agent-memory/                   # Sub-agent memory
│
~/.claude/
├── CLAUDE.md                           # Global personal instructions
├── rules/
│   └── personal-style.md              # Global personal rules
└── projects/
    └── <sanitized-cwd>/
        └── memory/
            ├── MEMORY.md               # Index (max 200 lines)
            ├── user_role.md            # type: user
            ├── feedback_testing.md     # type: feedback
            ├── project_auth.md         # type: project
            └── reference_linear.md     # type: reference
```

---

## Source Code References

| Component | File | Key Lines |
|-----------|------|-----------|
| Loading hierarchy & @include | `utils/claudemd.ts` | 1-26, 451-535 |
| Memory file discovery | `utils/claudemd.ts` | 790-1075 |
| Rules processing | `utils/claudemd.ts` | 687-788, 1344-1397 |
| HTML comment stripping | `utils/claudemd.ts` | 281-334 |
| Exclusion patterns | `utils/claudemd.ts` | 540-612 |
| Context injection | `utils/claudemd.ts` | 1153-1195 |
| Frontmatter parser | `utils/frontmatterParser.ts` | 10-80 |
| System/user context | `context.ts` | 116-189 |
| Memory types taxonomy | `memdir/memoryTypes.ts` | 14-270 |
| Memory prompt building | `memdir/memdir.ts` | 199-330 |
| MEMORY.md truncation | `memdir/memdir.ts` | 35-103 |
| Memory scanning | `memdir/memoryScan.ts` | 21-95 |
| Relevance selection | `memdir/findRelevantMemories.ts` | 18-120 |
| Memory staleness | `memdir/memoryAge.ts` | 1-53 |
| Memory paths | `memdir/paths.ts` | 85-277 |
| File type paths | `utils/config.ts` | 1779-1807 |
| System prompt assembly | `constants/prompts.ts` | 443-576 |
| System prompt sections | `constants/systemPromptSections.ts` | 20-68 |
| Conditional rule loading | `utils/attachments.ts` | 1710-1854 |
| Memory surfacing | `utils/attachments.ts` | 2245-2430 |
| Memory extraction agent | `services/extractMemories/extractMemories.ts` | 1-100 |
| Agent memory | `tools/AgentTool/agentMemory.ts` | 1-100 |
