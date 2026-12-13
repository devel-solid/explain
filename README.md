# Explain

Explain is a [Codex skill](./explain/SKILL.md) that researches your question and answers in your preferred language. Tell it what you already know so it can build on that experience, walk through an example, and link you to the sources it used.

## Install or update

Paste this into a Codex chat to get the latest stable version.

```text
$skill-installer Install or update the explain skill from the latest stable tag of https://github.com/devel-solid/explain. Use the explain/ folder and skip prereleases. If Explain is already installed, verify the new copy in a temporary folder and back up the current one before replacing it.
```

Start a new conversation and type `$explain`. If the skill does not appear, restart Codex.

## Try it

```text
$explain Why does a 20% increase followed by a 20% decrease leave a price
below its starting value? I can calculate percentages, but I'm new to
successive changes. Please answer in Brazilian Portuguese.
```

Starting from scratch is a valid background. If you leave out your question or your experience with the topic, Explain asks for the missing information before it starts researching.

**Language.** Explain follows the language you request for the answer, then a preference you have stated in the conversation, then the language of your question. If the choice is unclear, it asks.

## How it works

1. An independent subagent [researches the concepts](./explain/references/prompt-enhancer.md) behind your question and identifies what builds on your experience.
2. A second subagent [checks the sources and writes the explanation](./explain/references/explanation-writer.md). You receive the explanation and its sources together.

Use a Codex environment with web research, independent subagents that can start with fresh context, and a shared writable directory. Explain stops if independent delegation is unavailable. Both stages use model tokens and save working files that include your question and background.
