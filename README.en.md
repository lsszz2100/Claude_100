# Claude: From Beginner to Advanced in 100 Lessons

[한국어](README.md) · **English**

![Status](https://img.shields.io/badge/status-active-2f6f4e)
![License](https://img.shields.io/badge/license-MIT-4b5563)
![Format](https://img.shields.io/badge/format-WikiDocs-2563eb)
![Author](https://img.shields.io/badge/author-AI_Innovation_Studio-111827)
[![GitHub stars](https://img.shields.io/github/stars/lsszz2100/Claude_100?style=social)](https://github.com/lsszz2100/Claude_100/stargazers)
[![Listed in awesome-claude-code-toolkit](https://img.shields.io/badge/awesome--claude--code--toolkit-listed-6b4fbb.svg)](https://github.com/rohitg00/awesome-claude-code-toolkit)

![Claude: From Beginner to Advanced in 100 Lessons — cover](assets/00-cover.png)

A 100-lesson hands-on manuscript that connects Claude, Claude Code, MCP, Skills, Hooks, Subagents, Agent Teams, RAG, evaluation, deployment and operations in one flow.

> **Language note** — the lessons themselves are written in Korean. The full text is free to read on WikiDocs ([book/19729](https://wikidocs.net/book/19729)); this README is the English introduction to the repository.

## What you get in three lines

- Start from the differences between Claude, Claude Code, Web, Desktop, CLI and IDE, then learn the read–edit–verify loop for real code.
- Learn to run a project with `CLAUDE.md`, a PRD, progress documents and session management.
- Continue into Skills, Hooks, MCP, Subagents and Agent Teams, then security, CI/CD and cost optimization as one workflow.

**Who it is for:** Claude beginners, working developers, automation owners, AI product planners and team leads.

## Quick Start

1. **Read the lessons free** — open [WikiDocs book/19729](https://wikidocs.net/book/19729) and read all 100 lessons in order (the `pages/` folder in this repository holds the same text).
2. **Keep the table of contents open** — [TOC.md](TOC.md), then follow the suggested learning path below.
3. **Grab the ready-to-use pages** — [Command cheat sheet](pages/101-명령어-치트시트.md) · [Team adoption guide](pages/118-팀-도입-가이드.md) · [Ten final projects](pages/120-최종-프로젝트-10개.md).
4. **Start with the latest update** — [November 2026 update (Claude 5.5)](pages/upd-00-part.md) · [December 2026 update (Claude 5.6)](pages/upd13-00-part.md).

New to Claude: 001–010 concepts → 011–030 prompts and Claude Code basics → 031–065 project workflow and task patterns → 066–100 Skills, Hooks, MCP, Subagents and operations → 101–120 templates and final projects.

**Ebook (PDF · EPUB):** [WikiDocs](https://wikidocs.net/buy/ebook/19729) ₩9,000 · [Yes24](https://www.yes24.com/product/goods/203153839) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013911851)

**Video courses (paid):** Inflearn (Korean) — [Claude Code from Install to First Automation](https://www.inflearn.com/course/a-complete-beginners-1?cid=346198&utm_source=github&utm_medium=repo_readme&utm_campaign=course_hub_0102) (5 lectures, 41 min) · [Part 2: Skills and Subagents](https://www.inflearn.com/course/claude-code-part-2-b?cid=346492&utm_source=github&utm_medium=repo_readme&utm_campaign=course_hub_0102) (5 lectures, 32 min) · [Launching a One-Person Service with Vibe Coding](https://www.inflearn.com/course/launching-a-one-pers?cid=346549&utm_source=github&utm_medium=repo_readme&utm_campaign=course_hub_0102) (9 lectures, 67 min, opened 2027-01-02) · Udemy — [Claude Code in Practice](https://www.udemy.com/course/claude-code-in-practice/?utm_source=github&utm_medium=repo_readme&utm_campaign=course_hub_0102) (English, 5 lectures)

## Table of contents preview

- 007 — Installing Claude Code (2026 edition)
- 101 — Command cheat sheet
- 118 — Team adoption guide
- 120 — Ten final projects
- Part 12 — November 2026 update: the Claude 5.5 generation

## What the book covers

This repository goes past using Claude as a chat tool and into the workflow of reading, changing and verifying a real project.

- Claude basics — how Claude, Claude Code, Web, Desktop, CLI and IDE differ
- Prompt fundamentals — role, goal, context, constraints, output format
- Claude Code in practice — reading files, small edits, tests, reviewing Git changes
- Running a project — `CLAUDE.md`, PRD, progress documents, session management
- Extending automation — Skills, Hooks, MCP, Subagents, Agent Teams
- Production — security, CI/CD, Docker, monitoring, cost optimization
- Appendix — templates, checklists, a WikiDocs publishing guide

## Suggested learning path

1. 001–010: core concepts of Claude and Claude Code
2. 011–020: the structure of a good prompt
3. 021–030: basic Claude Code commands and safe working habits
4. 031–037: project memory and long-running work
5. 038–055: prompt patterns by development task
6. 056–065: IDE, remote work, context and cost management
7. 066–100: Skills, Hooks, MCP, Subagents, operating strategy
8. 101–120: field templates, checklists, final projects

If you already develop software you can start at 031. If your goal is team adoption, read 083 (MCP), 092 (Subagents), 100 (operating strategy) and 118 (team adoption guide) first.

## Repository structure

```
README.md         Korean introduction (default README)
README.en.md      English introduction (this file)
TOC.md            full table of contents for WikiDocs
pages/            lesson manuscripts
assets/           cover and chapter images
tools/            manuscript generation and pre-publish checks
LICENSE           MIT License
```

## Verification

Run the check before committing:

```powershell
powershell -ExecutionPolicy Bypass -File .\tools\check_wikidocs_book.ps1
```

The script checks for required files and folders, Markdown links and image paths, page numbers against TOC order, empty image files, the permitted author name, token / private key / secret assignment patterns, and document extensions that must not be committed.

## Quick links

- [Table of contents](TOC.md)
- [Preface](pages/000-preface.md)
- [Command cheat sheet](pages/101-명령어-치트시트.md)
- [Team adoption guide](pages/118-팀-도입-가이드.md)
- [Ten final projects](pages/120-최종-프로젝트-10개.md)
- [November 2026 update — Claude 5.5 generation](pages/upd-00-part.md)

## More books from AI_Innovation_Studio

Every book below can be read free on WikiDocs and is also sold as an ebook.

- [GPT & Codex: From Beginner to Advanced in 100 Lessons](https://wikidocs.net/book/20375) — ₩9,000 · [Yes24](https://www.yes24.com/product/goods/203153843) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013911921)
- [Getting Started with Gemini Omni](https://wikidocs.net/book/19471) — ₩9,000 · [Yes24](https://www.yes24.com/product/goods/203153770) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013903913)
- [Claude Architect Certification Study Guide](https://wikidocs.net/book/19518) — ₩8,000 · [Yes24](https://www.yes24.com/product/goods/203153777) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013903921)
- [n8n AI Automation Guide](https://wikidocs.net/book/19485) — ₩6,000 · [Yes24](https://www.yes24.com/product/goods/203153782) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904025)
- [Pickle Beginner Automation Project: Blog Edition](https://wikidocs.net/book/22343) — ₩6,000 · [Yes24](https://www.yes24.com/product/goods/203153790) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904033)
- [Pickle Beginner Automation Project: Shorts Edition](https://wikidocs.net/book/22358) — ₩6,000 · [Yes24](https://www.yes24.com/product/goods/203153793) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904050)
- [Android Apps by Talking: Vibe Coding with Google AI Studio](https://wikidocs.net/book/22421) — ₩6,000 · [Yes24](https://www.yes24.com/product/goods/203297514) · [Kyobo](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013916286)

## Details

- As of: 2026-11-29 (body written to May 2026, plus the Part 12 update)
- Author: AI_Innovation_Studio
- GitHub: https://github.com/lsszz2100/Claude_100
- License: MIT
- Format: Markdown manuscript for WikiDocs publishing
- Audience: Claude beginners, working developers, automation owners, AI product planners, team leads

## License

This repository follows the [MIT License](LICENSE). When you use the manuscript, scripts or documentation assets, check the terms in the repository's `LICENSE` file.

---

⭐ If this book helps your study, please **[star the repository](https://github.com/lsszz2100/Claude_100/stargazers)**. Corrections and suggestions are welcome in [Issues](https://github.com/lsszz2100/Claude_100/issues).
