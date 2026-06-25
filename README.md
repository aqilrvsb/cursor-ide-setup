# Cursor IDE + AI Coding Assistants Setup

This repository documents the setup of **Cursor IDE** together with two AI
coding-assistant extensions — **Claude Code** (Anthropic) and **Codex**
(OpenAI) — completed as part of an onboarding task.

## 🛠️ Tools Installed

| Tool | Purpose | Source |
|------|---------|--------|
| **Cursor IDE** | AI-first code editor (VS Code based) | https://cursor.com/ |
| **Claude Code** (extension) | Anthropic's agentic coding assistant inside the IDE | Cursor Extensions Marketplace |
| **Codex** (extension) | OpenAI's coding assistant inside the IDE | Cursor Extensions Marketplace |
| **Git** | Version control | https://git-scm.com/ |
| **GitHub** | Remote repository hosting | https://github.com/ |

## ✅ Steps Completed

1. **Installed Cursor IDE** from https://cursor.com/ and signed in.
2. **Added the Claude Code extension** — opened the Extensions panel
   (`Ctrl+Shift+X`), searched for *Claude Code*, installed it, then signed in
   with my Anthropic/Claude account.
3. **Added the Codex extension** — searched for *Codex* in the Extensions
   panel, installed it, then signed in with my OpenAI / ChatGPT account.
4. **Created a public GitHub repository** (`cursor-ide-setup`).
5. **Opened the repository in Cursor** (`File → Open Folder`).
6. **Wrote this README.md** describing the tools, steps, and issues.
7. **Committed and pushed** the README to GitHub.
8. **Replied to the onboarding email** with the link to this README.

## ⚠️ Issues Encountered & How I Solved Them

- **Signing into the extensions:** the Claude Code and Codex extensions each
  require a separate login. After installing, I opened each extension's panel
  and used its **Sign in** button — Claude Code authenticates with an
  Anthropic/Claude account, and Codex authenticates with a ChatGPT/OpenAI
  account (a paid ChatGPT plan or an API key is needed for Codex).

- **Git identity not configured:** the first commit was rejected because no
  `user.name` / `user.email` was set. Fixed it with:
  ```bash
  git config --global user.name "aqilrvsb"
  git config --global user.email "aqilzace1234@gmail.com"
  ```

- **GitHub authentication on the command line:** pushing required a one-time
  login. I used the GitHub CLI:
  ```bash
  gh auth login
  ```
  which handled the credentials so `git push` worked without a manual token.

## 📌 Result

Cursor IDE is running with both the Claude Code and Codex extensions installed
and signed in, and this repository is published publicly on GitHub.
