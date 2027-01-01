# GitHub Repo Teardown

> Transform any GitHub open-source project into a product + engineering teardown — a single HTML document that explains not just *what* the code does, but *why* it's designed that way and *what you can learn from it*.

## What It Does

Drop a GitHub repo link, and this skill produces a beautifully designed HTML report covering:

- **Architecture & Key Decisions** — why the project chose A over B
- **Core Mechanism** — explained with a throughline analogy
- **Comparable Repos** — 2-4 alternatives with "when to use which" guide
- **Application Scenarios** — actionable ideas across 3 tiers (use directly / combine / borrow the pattern)
- **Portable Takeaways** — transferable mental models you can apply elsewhere

The report uses a **dual-layer narrative**: product people read the surface layer, engineers dig into the technical layer with file paths and function names.

## Install

### Via ClawHub

```bash
clawhub install github-repo-teardown
```

### Manual

Copy the `SKILL.md` file into your agent's skills directory.

## Usage

Just share a GitHub repo URL and ask to analyze it:

- "Break down this repo for me"
- "How does this project work?"
- "What can I learn from this codebase?"
- "拆解一下这个项目"

The skill handles the rest — research, analysis, and HTML report generation.

## Output

A single HTML file with 10 chapters:

1. What Problem Does It Solve?
2. Core Mechanism
3. Architecture & Key Decisions
4. A Single Operation's Full Journey
5. Product Design Highlights
6. Comparable Repos & Positioning
7. Risks & Trade-offs
8. Technical Quick Reference
9. Application Brainstorm (6-8 actionable scenario cards)
10. Portable Takeaways

## About the author

I’m [Junjie Liu](https://philosophie.ai/authors/junjie-liu), co-founder and CEO of [Philosophie AI](https://philosophie.ai/). I build tools to see how much one person can do with AI.

[LinkedIn](https://www.linkedin.com/in/junjieliu) · [GitHub](https://github.com/jjliu6) · [More skills on ClawHub](https://clawhub.ai/jjliu6)

## Philosophie AI

At [Philosophie AI](https://philosophie.ai/), we help teams decide where AI can improve their work. We build custom software and train people to use it on their own projects.

## Philosophie Lab

At [Philosophie Lab](https://lab.philosophie.ai/), we study how working with AI changes what people can do, how they make decisions and how they coordinate multiple AI agents.

[Research and open-source projects](https://github.com/Philosophie-Lab)

## License

MIT-0 — Free to use, modify, and redistribute.
