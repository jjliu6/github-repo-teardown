# GitHub Repo Teardown

Analyze a public GitHub repository for product and engineering readers. Explain how it works, compare alternatives and suggest uses.

## What it does

Request a teardown of a public GitHub repository to see how a product decision shows up in its code. Product readers get the short explanation first. Engineers can follow file paths, functions and the revision inspected.

## Try it

> Trace what happens when a user saves a note in this public repository. Compare it with two other approaches and suggest one experiment.

A useful report follows a single save from the editor to storage, gives the evidence for each step and marks any behavior that would require a runtime test. Ask “What does this repo do?” for a short answer.

## What you get

A full report can cover these ten questions. The agent narrows the report when you only ask for one part or when evidence is limited.

1. What problem does the project solve?
2. How does its central mechanism work?
3. What architecture choices matter?
4. What path does a single action take?
5. Which product decisions are worth studying?
6. When would another project be a better choice?
7. What trade-offs does the design introduce?
8. Which files and dependencies should an engineer read first?
9. What could you use directly, combine with another tool or adapt elsewhere?
10. What did this project teach you that carries over to other work?

## Sources and limits

The agent inspects the selected repository read-only. It checks visibility before using external indexes and omits external searches when the project is private or visibility is unknown. In that case it can discuss material you supply. The agent does not run code or install dependencies. The report distinguishes code inspection from tests. All essential content remains in the offline HTML file, or in chat if file tools are unavailable.

## Get the skill

Open [GitHub Repo Teardown on ClawHub](https://clawhub.ai/jjliu6/skills/github-repo-teardown) and check the release version and access requirements before installing. For manual review, see [SKILL.md](SKILL.md).

## Repository license

[MIT-0](LICENSE)

## About the author

I’m [Junjie Liu](https://philosophie.ai/authors/junjie-liu), co-founder and CEO of [Philosophie AI](https://philosophie.ai/). I build tools to see how much one person can do with AI.

[LinkedIn](https://www.linkedin.com/in/junjieliu) · [GitHub](https://github.com/jjliu6) · [More skills on ClawHub](https://clawhub.ai/jjliu6)

## Philosophie AI

At [Philosophie AI](https://philosophie.ai/), we help teams decide where AI can improve their work. We build custom software and train people to use it on their own projects.

## Philosophie Lab

At [Philosophie Lab](https://lab.philosophie.ai/), we study how working with AI changes what people can do, how they make decisions and how they coordinate multiple AI agents.

[Research and open-source projects](https://github.com/Philosophie-Lab)
