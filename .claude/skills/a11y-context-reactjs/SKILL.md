---
name: a11y-context-reactjs
description: For user-facing React UI only — pages, components, and interactive elements. Reads accessibility patterns from local docs. Not for hooks, providers, HOCs, or utilities.
user-invocable: true
allowed-tools: Read
---

# A11y Context — React Skill

## Purpose

Read accessibility best-practice patterns from local documentation files and return them as a structured brief. This skill runs inside the `a11y-advisor-reactjs` subagent. Do not generate component code — return the brief to the calling agent, which is responsible for implementation.

---

## Step 1 — Select Relevant Patterns

Read the component catalog from `${CLAUDE_SKILL_DIR}/patterns.json`. Each entry contains:
- `id` — the pattern identifier
- `summary` — a short description of the pattern
- `aliases` and `tags` — alternate names and keywords
- `selection_excerpt.use_when` — conditions under which this pattern applies
- `selection_excerpt.do_not_use_when` — conditions that exclude this pattern
- `source.path` — relative path to the local pattern file

For each component type involved in the current task:
1. Match the component against `aliases`, `tags`, and `use_when` criteria.
2. Apply `do_not_use_when` to exclude false matches.
3. If a component type has no matching pattern, note `Native + global rules` for it and continue.

Produce a short list of selected pattern IDs before reading any pattern files. If a component matches multiple patterns, prefer the most specific match (e.g., `button.toggle` over `button.basic` for a toggle action). If still ambiguous, read all candidates and apply the most applicable after reviewing their full content.

---

## Step 2 — Read Full Patterns

For each selected pattern, read the local file at:

```
${CLAUDE_SKILL_DIR}/{source.path}
```

where `source.path` is the value from the catalog entry (e.g., `components/accordion.md`, `components/button.basic.md`).

Read all selected pattern files in parallel before proceeding. Only read files for IDs on the selected list.

From each file, extract:
- **Must Haves** — non-negotiable WCAG 2.2 AA requirements
- **Don'ts** — hard constraints
- **Golden Pattern** — implementation reference
- **Customizable** — optional aspects

If a file is missing, note it and continue with native HTML semantics and any applicable global rules.

---

## Step 3 — Apply Global Rules (Conditional)

Read `${CLAUDE_SKILL_DIR}/global_rules.md` when the task involves page/layout structure, headings, landmarks, navigation, or focus-critical UI (dialogs, menus, carousels).

Each rule in the file has a `scope` field. Include only the rules whose scope matches the current task:

**Scope selection guide:**
- Building or modifying a full page or route → apply rules scoped to `page`, `layout`, `utility`
- Adding or modifying interactive components only → apply rules scoped to `component`, `utility`, `style`
- Both → apply all rules

Read at most once per session.

---

## Step 4 — Return Guidance

Return a structured accessibility brief to the calling agent containing:

**For each read pattern:**
- Pattern ID and title
- `Must Haves`: full list
- `Don'ts`: full list
- `Golden Pattern`: full implementation reference
- `Customizable`: applicable items

**Global rule requirements:** all applicable Must Haves from matching rules

**Notes:** any pattern files not found (use native HTML semantics)

Do not generate React component code. The calling agent applies this brief and is responsible for all implementation.

---

## Guardrails

- Use the local catalog at `${CLAUDE_SKILL_DIR}/patterns.json` for component selection.
- Read only the pattern files needed for the current task.
- Read each pattern file at most once per session. Read `global_rules.md` at most once per session.
