---
name: research-helper
description: Use when the user asks to research a topic and save results to Notion. Orchestrates topic mapping, web or Context7 search, extraction, and Notion page creation.
---

# Research Helper

Orchestrate a full research run for a user-provided topic and write a structured report to Notion.

## Procedure

### 1. Clarify inputs

Ask the user for:
- **Topic** — what to research (if not already provided)
- **Notion target** — which Notion page or database to write to (always prompt; never assume)

### 2. Detect topic type

Classify the topic before searching:

- **Technical** — mentions a library, framework, SDK, API, language, tool, or platform (e.g. "how Prisma handles migrations", "React Server Components", "Claude API tool use")
- **General** — everything else (e.g. "history of vertical farming", "AI agent market landscape")

### 3. Decompose into sub-questions

Break the topic into 3–6 focused sub-questions that together cover the full scope. State them explicitly before searching.

### 4. Search

**If technical topic → use Context7 first:**
- Use the `context7` MCP to resolve the library and fetch relevant documentation
- Supplement with `parallel-web-search` for anything not covered by docs (recent changes, community usage, comparisons)

**If general topic → use parallel-web-search:**
- Run `parallel-cli search "<sub-question>" --json` for each sub-question
- For any promising URLs returned, extract full content with `parallel-cli extract <url> --json`

### 5. Deep research (v2.0.0 only — if `parallel-deep-research` skill is available)

After the initial search pass, run a deep research sweep:

```bash
parallel-cli research run "<full topic question>" --processor pro --json
```

Use this output to fill gaps and cross-check claims from Step 4.

### 6. Synthesize

Produce a structured report with these sections:
- **Summary** — 2–3 sentence overview
- **Findings** — one section per sub-question, with key claims and sources
- **Gaps** — what remains unanswered or uncertain
- **Sources** — all URLs and doc references used

### 7. Write to Notion

Use the `notion` MCP to create a new page (or append to the user's target database) with:
- Title: the research topic
- Body: the structured report from Step 6, formatted as Notion blocks
- A metadata section at the bottom: date, version of this card, sub-questions used

### 8. Confirm

Tell the user the Notion page URL and summarize what was written.

## Notes

- Always ask for the Notion target — never write to a hardcoded page
- If `parallel-cli` is not installed or authenticated, stop and tell the user:
  ```bash
  curl -fsSL https://parallel.ai/install.sh | bash
  parallel-cli login
  ```
- If Context7 returns no results for a technical topic, fall back to `parallel-web-search`
- Step 5 (deep research) only runs when `parallel-deep-research` is available — on v1.0.0 skip it silently and proceed with Step 6
