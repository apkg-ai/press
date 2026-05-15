# Announcing apkg — a package manager for AI tooling

*Skills, agents, commands, and rules — versioned, shareable, and portable across every AI coding tool.*

---

Your team's most valuable AI tooling is sitting in a Slack thread right now.

The Cursor rule that saves your reviewer two hours a week. The Claude skill that catches the bug your tests miss. The Codex agent that turns a vague ticket into a clean PR.

None of it has a version. None of it has a home. None of it survives the next person joining your team.

We've invented a whole new category of software — skills, agents, commands, rules — and we're managing it the way we managed JavaScript in 2009. Copy-paste, Slack threads, screenshots in Notion.

**[apkg](https://apkg.ai)** is the package manager AI tooling has been missing.

## You've probably seen this before

A few teams I've worked with quietly built their own version of this. A central GitHub repo full of skills and rules. A hand-rolled CLI on top to copy them into projects. Internal Slack channels to announce updates.

It works — until the repo gets unwieldy, until "what version of the reviewer skill are we on" becomes a question with no real answer (commit SHAs aren't versions), until someone's offline and the CLI can't fetch, until two teams fork it and neither knows.

If you've shipped one of these, you know.

The other thing you've probably seen: marketplaces. There are good ones. The catch is that every existing store is either single-provider (one vendor's tools, one IDE's directory) or single-artifact (MCPs only, prompts only, rules only). None of them cover skills, agents, commands, *and* rules across the AI coding tools developers actually pick between. apkg is built to be the surface, not another slice.

## What apkg is

A skill isn't code. A rule isn't config. An agent isn't a prompt-in-a-textbox. They're a new shape of reusable software — and the existing tools don't fit them. npm assumes JavaScript. Git submodules assume one repo. Dotfile managers assume one IDE.

apkg is purpose-built for the artifacts that actually matter in an AI codebase: skills, agents, commands, rules. A public registry, a CLI, a manifest format. You declare what you want once, run one command, and the right files land in the right places for every tool you have configured.

It's live today at [apkg.ai](https://apkg.ai). Public. Free to use. The CLI, the docs, and the registry's API spec are all open source under MIT.

## What ships today

- **Public registry** at [apkg.ai](https://apkg.ai) — search, browse, trending, recently published.
- **CLI** with the commands you'd expect: `apkg init`, `apkg add`, `apkg publish`.
- **Four package types**: `skill`, `agent`, `command`, `rule`.
- **Three AI coding tools supported out of the box**: Claude Code, Cursor, and Codex — auto-detected from your project layout.
- **Versioning + lockfile** (`apkg-lock.json`) for reproducible installs across your team.

## Get the CLI

```bash
curl -fsSL https://raw.githubusercontent.com/apkg-ai/cli/main/install.sh | sh
```

Or via Homebrew:

```bash
brew install apkg-ai/tap/apkg
```

## Publish a skill

Take any useful markdown skill, agent, command, or rule sitting in a folder somewhere, and turn it into a versioned package on apkg.ai:

```bash
apkg init       # interactive prompts: name, type, version
# add your markdown content next to the manifest
apkg login
apkg publish
```

That's it. Your package is now searchable at `apkg.ai/@you/<name>`, installable by anyone, and pinned to a real version.

Supply-chain integrity (package signing, provenance, what to trust and how to prove it) deserves its own piece — a dedicated followup is in the works.

## Install one

```bash
apkg add @sheplu/code-reviewer
```

Here's what's different: apkg auto-detects which AI coding tools your project is set up for and fans the package out to every one of them. If you have `.claude/`, `.cursor/`, and `.codex/` in the same project, the skill lands in all three at once, in the right format for each. Switch tools tomorrow and your skill set comes with you.

For CI:

```bash
apkg install
```

Same tree, every time, every machine.

## Open where it matters

A package manager is only as trustworthy as what's open about it. Here's exactly where the line is at apkg:

**Open source, MIT-licensed, on GitHub today:**

- The **CLI** ([github.com/apkg-ai/cli](https://github.com/apkg-ai/cli)) — every command that touches your machine.
- The **documentation** ([docs.apkg.ai](https://docs.apkg.ai), source at [github.com/apkg-ai/docs](https://github.com/apkg-ai/docs)) — the package format, security model, auth, versioning, publishing.
- The **registry API spec** ([github.com/apkg-ai/oas](https://github.com/apkg-ai/oas)) — full OpenAPI 3.1 specifications for every service: packages, search, auth, keys, orgs, webhooks. Anyone can reimplement the registry against this contract.

**Open spec, closed source:** the registry backend itself (the apkg.ai server) stays closed for now. The contract is public, the implementation is not. If you need a private registry that speaks apkg, the spec is there to build against.

## What's next

This is a launch, not a finish line. Already on the near-term roadmap:

- **More AI coding tools** — Gemini CLI, Open Code, Qwen-cli are next.
- **Organizations and teams** — scoped registries, RBAC, and private packages.
- **Open RFC process** — for evolving the package format and the registry API in the open. Big changes shouldn't happen in a vendor's basement.

Every one of these is open to contribution. The CLI, the docs, and the OpenAPI spec are on GitHub. Issues, PRs, and "have you considered…" discussions are all welcome — and so is just shipping a great package other people will want to install. The ecosystem we end up with is the one we build together.

## Try it

Two minutes to a working setup:

```bash
curl -fsSL https://raw.githubusercontent.com/apkg-ai/cli/main/install.sh | sh
apkg add @apkg/apkg-advisor
```

That's the CLI plus an agent that recommends packages for whatever you're working on. Then ask your AI coding tool to use it — and you're inside the ecosystem.

Then publish your own. If you maintain a skill, agent, command, or rule other people keep asking you for, the ecosystem needs it. Feedback, issues, PRs, and "have you considered…" all live at [github.com/apkg-ai](https://github.com/apkg-ai). If you build something interesting with apkg, I want to hear about it.

Browse what's already there at **[apkg.ai](https://apkg.ai)**.

---

*Coming soon: a dedicated piece on supply-chain integrity for AI tooling — especially relevant given recent events.*

---

## Not part of the article — social copy

### X / Twitter (single post — from @apkg)

> npm shipped in 2010.
>
> In 2026, teams are still emailing prompts and screenshotting Cursor rules into Notion.
>
> apkg is the package manager AI tooling has been missing. Versioned. Cross-IDE. Public. Live today.
>
> https://apkg.ai

### X / Twitter (thread, 6 tweets — from @apkg)

**1/**
Your team's best Cursor rule lives in one repo.
Your best Claude skill is pasted in a Slack thread.
Your best Codex agent is screenshotted in a Notion page titled "prompts I like."

A whole new category of software, with no package manager.

apkg is that package manager. 🧵

**2/**
A skill isn't code. A rule isn't config. An agent isn't a prompt-in-a-textbox.

They're a new shape of reusable software — and existing tools (npm, git submodules, dotfile repos) don't fit.

apkg is purpose-built for them.

**3/**
The differentiator: one source of truth, every IDE.

`apkg add @sheplu/code-reviewer`

Auto-detects `.claude/`, `.cursor/`, `.codex/` in your project and fans the package out to all of them, in the right format for each. Switch tools without rewriting anything.

**4/**
Publishing is one command:

```
apkg init
apkg login
apkg publish
```

Your package goes live at apkg.ai/@you, versioned, and installable from anywhere with `apkg add`.

**5/**
At launch:
• Public registry at apkg.ai
• 4 package types: skill, agent, command, rule
• 3 IDEs: Claude Code, Cursor, Codex (more coming)
• Lockfile for reproducible installs
• MIT-licensed CLI, docs, and OpenAPI spec

**6/**
Maintain a skill, agent, or rule other people keep asking you for? Publish it. The ecosystem gets interesting the moment there's something to install.

→ apkg.ai
→ docs.apkg.ai
→ github.com/apkg-ai/cli

### LinkedIn — personal (founder voice)

Your team's most valuable AI tooling is sitting in a Slack thread right now.

The Cursor rule that saves your reviewer two hours a week. The Claude skill that catches the bug your tests miss. The Codex agent that turns a vague ticket into a clean PR.

None of it has a version. None of it has a home. None of it survives the next person joining your team.

I've watched this happen on every team I've worked with for the last year. We've invented a whole new category of software — skills, agents, commands, rules — and we're managing it the way we managed JavaScript in 2009. Copy-paste, screenshots, "I'll DM it to you."

So I built apkg to fix it.

apkg is a purpose-built package manager for AI tooling. A public registry. A CLI. A manifest format. One command — `apkg add @scope/name` — auto-detects your IDE setup and lands the package in the right place for Claude Code, Cursor, and Codex at the same time. Versioning and lockfiles are first-class from day one.

It's live today at apkg.ai. Public. Free. Open.

If you maintain a skill, agent, or rule that people keep asking you for — please publish it. The ecosystem gets interesting the moment there's something to install.

What's the best AI tooling on your team right now that nobody outside your team has? Drop it in the comments. Or better — ship it.

→ apkg.ai
→ docs.apkg.ai
→ github.com/apkg-ai/cli

### LinkedIn — brand (from the apkg company page)

The most valuable AI tooling on most teams isn't in a repo. It's in a Slack thread.

The Cursor rule that saves a reviewer two hours a week. The Claude skill that catches the bug the tests miss. The Codex agent that turns a vague ticket into a clean PR.

No version. No home. No way to share it without copy-paste.

A whole new category of software — skills, agents, commands, rules — and no package manager built for it. Until now.

**Introducing apkg: the package manager for AI tooling.**

→ A public registry at apkg.ai — search, browse, publish.
→ A CLI built for the artifacts that actually matter: skills, agents, commands, rules.
→ One command, every IDE. `apkg add @scope/name` auto-detects Claude Code, Cursor, and Codex and lands the package in the right place for each.
→ Versioning and lockfiles. First-class from day one.

apkg is live today. Public. Free. Open.

If your team has a skill, agent, or rule that other teams would benefit from — publish it. The ecosystem starts the moment there's something to install.

→ apkg.ai
→ docs.apkg.ai
→ github.com/apkg-ai/cli

#AITooling #DeveloperTools #ClaudeCode #Cursor #OpenSource
