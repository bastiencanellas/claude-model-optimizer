# claude-model-optimizer

A universal skill for Claude that picks the right model for each task, before you start.

Built to stop one of the most common sources of wasted usage: running a heavy model on a task that does not need it. The skill scores your request, compares it to the model you are on, and tells you to switch when there is a mismatch.

## Overview

Claude usage limits are measured in tokens from a shared pool, not per model. The heavier the model, the faster it drains that pool. A more powerful model is not better on a task that does not need it. It just costs more.

This skill is the layer that makes the right call for you, on every task, across Haiku, Sonnet, Opus, and Fable 5. It works for any domain and adapts to your Claude plan.

> Note on Fable 5: Anthropic suspended access to Fable 5 on June 12, 2026, to comply with a US government directive. Other models are not affected. The skill keeps Fable 5 in its logic, marked unavailable, so it is ready if access returns. It only recommends Fable 5 when the model is listed as available to you.

## What it does

| Tier | Model | Best for |
|---|---|---|
| Light | Haiku | Email drafts, translations, short summaries, simple Q&A |
| Balanced | Sonnet | Analysis, writing, coding, structured documents, most work |
| Heavy | Opus | Complex multi-step reasoning, architecture, advanced research |
| Ultra | Fable 5 | Multi-day autonomous runs, dense multi-document synthesis |

When the skill runs, it outputs a verdict block: the task complexity, a score, the recommended model, and a one-line reason. If the model is a good fit, it proceeds. If not, it pauses and offers a switch.

## Installation

Choose your path depending on whether you want to personalize the skill.

### Path 1 — Use it as is (no personalization)

The base skill works for any domain out of the box. Install it directly:

1. Open Claude Cowork and click **Customize** in the sidebar
2. Go to **Skills**, click **Create New Skill**
3. Click **Upload** and select the Model Optimizer SKILL.md file
4. The skill is now active across your tasks

### Path 2 — Personalize first (recommended)

A personalized version scores tasks against signals specific to your domain and tunes its thresholds to your Claude plan.

1. Open a new Claude chat or Cowork conversation
2. Upload the Model Optimizer SKILL.md file directly in the conversation
3. Paste the prompt below and answer the 5 questions
4. Claude outputs a personalized SKILL.md
5. Click **save skill** directly in the conversation to install it

```
I want to create a personalized version of the model-optimizer
skill based on my context.

Ask me exactly 5 questions, one at a time. Wait for my answer
before asking the next one.

1. What is your main domain or profession?
2. What are your 3 most frequent task types with Claude?
3. Which Claude models do you currently have access to?
4. Which Claude plan are you on (Pro, Max 5x, or Max 20x)?
5. Do any of your tasks involve confidential data that cannot be
   stored or retained by external services?

Based on my answers, generate a personalized SKILL.md file with
domain-specific scoring signals added to the base scoring table,
my plan set as the calibration tier, and my available models
applied. Output the complete file so I can save it as my skill.
```

### Claude Code (terminal)

```
git clone https://github.com/bastiencanellas/claude-model-optimizer.git
cp -r claude-model-optimizer/model-optimizer ~/.claude/skills/
```

Restart your Claude Code session, then run `/skills` to confirm it loaded.

## How it triggers

The skill fires automatically on most tasks. It is not guaranteed to fire every time, so on long or token-heavy tasks, call it explicitly with the `/` command to be sure it runs before you start.

## What personalization changes

The prompt in Path 2 above adapts the skill to you. Here is what each answer affects:

| Input | Effect on the skill |
|---|---|
| Domain | Adds scoring signals specific to hard tasks in your field |
| Plan | Tunes how aggressively the skill protects your limit (Pro is strictest) |
| Available models | Removes any model you cannot access from recommendations |
| Data sensitivity | Routes confidential work away from models requiring data retention |

If your context changes later, rerun the prompt and save the new version.

## Verify

Open a conversation and type:

```
which skills do you have loaded?
```

## Important

This skill is a usage aid, not a guarantee of output quality. It recommends the most cost-appropriate model for a task. The final choice is always yours.

## About

I am Bastien Canellas. Over the past few months in the San Francisco Bay Area, I spent a lot of time testing AI tools in practice. I now share what I have personally tested and keep testing on LinkedIn to help people adopt these tools concretely.

https://www.linkedin.com/in/bastiencanellas
