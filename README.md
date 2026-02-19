# AI Cursor Agents

Reusable Cursor agents you can use in **any project**. One plugin, multiple agents—install once and pick the agent that fits the task.

**Repo:** [github.com/malicorX/ai_cursor_agents](https://github.com/malicorX/ai_cursor_agents)

---

## Agents included

### Get things done

**Use when:** You want code that runs and is tested, not just delivered. The AI will add tests, run them, fix failures, and retest **before** you are involved again.

- **Agent: get-things-done** — Proactively writes or extends tests, runs the project’s test suite (pytest, npm test, cargo test, etc.), fixes failures and re-runs until green. Doesn’t say “done” until it works.
- **Rule: verify-before-done** — Same behavior when editing `**/*.py`: add tests, run them, fix and re-run before handing off.

*More agents can be added to this plugin over time.*

---

## Install

**From Cursor marketplace (when published)**  
Cursor → Plugins → search for “AI Cursor Agents” → Install.

**From this repo (clone and add locally)**  
1. Clone: `git clone https://github.com/malicorX/ai_cursor_agents.git`  
2. In Cursor: **Settings → Cursor Settings → Plugins → Add local plugin** → choose the cloned folder (the one that contains `.cursor-plugin/plugin.json`).

After install, all agents and rules from the plugin are available. Choose **Get things done** (or another agent) when starting a chat or task.

---

## Project-agnostic

Agents don’t hardcode paths or commands. They discover how to run tests from your project (e.g. `package.json`, `pyproject.toml`, `Cargo.toml`, README) and use whatever test runner you use. Works with any language or repo layout.

---

## Customizing rules

The bundled **verify-before-done** rule applies when editing `**/*.py`. To use it for other file types, add a project-level rule with different `globs` (e.g. `**/*.ts`, `**/*.go`), or copy `rules/verify-before-done.mdc` into your project and edit the frontmatter.

---

## Publishing to the Cursor marketplace

1. Push this repo to GitHub (already at [github.com/malicorX/ai_cursor_agents](https://github.com/malicorX/ai_cursor_agents)).
2. Submit the repo URL at [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish) for review.

The plugin is structured for the marketplace: one manifest (`.cursor-plugin/plugin.json`), agents in `agents/`, rules in `rules/`.
