# CLAUDE.md — Submission Guide (`ai-awesome/v1.1`)

`buttercannfly/awesome-ai-agents` runs automated CI quality checks (live URL, non-archived/non-fork GitHub check, active maintenance window, duplicate & anti-fluff checks) followed by a community Star anti-spam gate before auto-merging.

See [`AGENTS.md`](./AGENTS.md) for full rules and status codes. Shortest path via `gh`:

```bash
gh issue create --repo buttercannfly/awesome-ai-agents \
  --title "[Submit] <Project Name>" \
  --label "submission" \
  --body '{
  "name": "Example AI Agent",
  "url": "https://github.com/example/example-ai-agent",
  "description": "Autonomous agent framework or browser/coding agent that completes multi-step tasks.",
  "category": "multi-agent-frameworks",
  "tags": [
    "agents",
    "autonomous",
    "python"
  ],
  "github": "https://github.com/example/example-ai-agent",
  "license": "MIT",
  "submitted_by_ai": true,
  "agent": "codex"
}'
```

If quality checks pass and CI replies `star_required`, star `buttercannfly/awesome-ai-agents` and comment `/recheck` on the Issue or PR.
Do **not** edit `README.md`, `index.json`, or `llms.txt` directly — CI regenerates them from `entries/*.json`.
