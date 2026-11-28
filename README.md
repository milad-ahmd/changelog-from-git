> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/changelog-from-git)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/changelog-from-git/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# 📝 changelog-from-git

**Polished release notes and CHANGELOG entries from git history. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/changelog-from-git)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/changelog-from-git?style=social)](https://github.com/milad-ahmd/changelog-from-git)
![Category](https://img.shields.io/badge/category-Git%20%26%20Workflow-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/changelog-from-git/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- changelog-from-git
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/changelog-from-git /tmp/changelog-from-git
mkdir -p ~/.claude/skills && cp -r /tmp/changelog-from-git/skills/changelog-from-git ~/.claude/skills/
```

**Per project:** copy `skills/changelog-from-git` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/changelog-from-git/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
Write release notes since the last tag
Draft the GitHub release for v2.0
```

The full workflow, rules and output format are in [`SKILL.md`](skills/changelog-from-git/SKILL.md).

## 🔎 Sample output

`release_notes.py` is plain Python 3 with no dependencies and only reads git. Real output for the v5.8 release of the agent-skills repo:

```text
$ python3 release_notes.py --from v5.7.0 --to v5.8.0

Range: v5.7.0..v5.8.0 (tagged v5.8.0)
Commits: 16 (16 conventional), merges skipped: 0, reverted pairs dropped: 0, dependency bumps: 0
Contributors: 1
Suggested bump: minor -> v5.8.0 (a suggestion from commit types; check it against what shipped)

Features (4)
  **dependency-doctor:** find unused and undeclared packages from real imports (1528304)
  **changelog-from-git:** group commits by Conventional Commit type with a script (5259c67)
  **test-gap-hunter:** rank files by churn x untested before writing tests (199692d)
  **cards:** sign shareable cards with a small 'made with agent-skills' line (023052e)

Fixes (2)
  **env-secrets-guard:** don't flag translation files as hard-coded secrets (1796263)
  **env-secrets-guard:** catch prefixed and JSON secrets; 26 tests (f5888b5)

Docs (1)
  1,000 unit tests, every script tested (v5.7.1) (1e12bae)

Other (9)
  rebuild site [skip ci] (1dc92e9)
  v5.8 README, changelog, marketplace, index and site (d4966a5)
  rebuild site [skip ci] (41e1314)
  **skill-creator-pro:** 21 tests for lint_skill.py (04c11e9)
  **pr-reviewer-pro:** 20 tests for collect_diff.sh (2c02cec)
…
```

These are the facts, not the notes: the agent rewrites them for users, leads with breaking changes, and drops internal noise like site rebuilds. `--md` prints a CHANGELOG section to start from.

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
