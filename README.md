# Explain

Explain is an [Agent Skill](./explain/SKILL.md) that researches your question and explains the answer in your preferred language. Tell it what you already know, even if you’re starting from scratch. It uses that starting point to choose examples, explain unfamiliar concepts, and link you to the sources behind the answer.

## Install

Run this command in a terminal with Git and Node.js (including `npx`) available. Choose your agent if prompted.

```sh
npx skills add devel-solid/explain -g
```

This installs Explain for your user account across projects. Start a new session in your agent to load the skill.

## Update

To update just Explain after installing it with the [skills CLI](https://skills.sh/docs/cli), run this command.

```sh
npx skills update explain -g
```

These commands follow the default branch, `main`. We keep stable versions on `main` and mark each release with a [Git tag](https://github.com/devel-solid/explain/tags).

## Try it

Use your agent’s skill picker or ask for Explain by name.

```text
Use the Explain skill to help me understand why a 20% increase followed
by a 20% decrease leaves a price below its starting value.

I can calculate percentages, but I’m new to successive changes.
Please answer in Brazilian Portuguese.
```

If you leave out the question or your background, Explain asks for the missing information before it starts researching.

## Language

Explain follows the language you request, then any preference you’ve stated in the conversation, then the language of your question. If the choice is unclear, it asks. You can ask in one language and receive the explanation in another.

## Requirements

Choose an agent that supports [Agent Skills](https://agentskills.io/) and can do all of the following.

- Start two independent subagents in sequence, each with a fresh conversation history, wait for each to finish, and retrieve its result.
- Give both subagents access to web research.
- Share a working directory where each subagent can read its inputs and create its own outputs. The coordinator needs to append the verified coverage to the research record.

Check these capabilities in your current session. Installing the skill does not grant permissions or enable tools. Explain stops and identifies the blocker if a required capability is unavailable.

## How it works

1. The first subagent [researches the concepts](./explain/references/prompt-enhancer.md) and identifies what connects your existing knowledge to your question.
2. A second subagent [checks the sources and writes the explanation](./explain/references/explanation-writer.md). You receive the explanation, a worked example, and sources in one response.

## Research and file access

The first search uncovers terms the reader may not know. The second checks the explanation independently and can correct earlier findings. Explain keeps the original question and background separate from research suggestions. Both searches encounter third-party content, which can contain misleading instructions. Each agent treats it as evidence only and checks key claims against primary sources.

Where supported, the host restricts each researcher to public lookups and the files for its stage. The writer reads the initial research and saves coverage separately. Only the coordinator appends that coverage after review and creates any requested delivery file. On hosts without per-agent controls these limits rely on the agents following instructions. Markdown alone cannot enforce isolation or eliminate indirect prompt injection risk.

Both stages use model tokens and search the web using public topic terms. You can ask which files the agents created and how they checked the sources. Working files can contain your question, background, research notes, and the final answer. Explain prefers a temporary directory outside your project and leaves the files there after the run.
