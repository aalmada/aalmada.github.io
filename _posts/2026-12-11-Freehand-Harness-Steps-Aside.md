---
layout: post
read_time: true
show_date: true
title: "Freehand: The Harness That Steps Aside"
date: 2026-12-11
img_path: /assets/img/posts/20261211
media_subpath: /assets/img/posts/20261211
image:
  path: tejo.webp
  alt: "Bridge over the Tejo river with open water and blue sky"
tags: [ai, agents, llm, agent-harness, freehand, microsoft-research]
category: ai
meta_description: "Microsoft Freehand gives frontier models a shell, editable context, and a meter. Its results show when a thinner agent harness wins."
---

In [Models vs. Harnesses: Which Matters More?](/posts/Models-vs-Harnesses/), I argued that a model reasons while a harness builds context, executes tools, manages memory, and enforces control.

Microsoft Research's [Freehand](https://github.com/microsoft/FreeHand) asks an obvious follow-up question: what if a frontier model is now capable of making most of those decisions itself?

Freehand gives it:

- A descriptive prompt of roughly 200 words.
- One `bash` tool.
- A conversation transcript it can edit.
- A meter reporting context, tokens, cost, and time.

Everything else—strategy, scripts, command timeouts, and context pruning—is left to the model.

This is not "no harness". The harness still executes commands and exposes the model's resource use. What it removes is the harness's opinion about how the task should be solved.

## Three Decisions Move to the Model

Most agent harnesses decide three things before seeing the task:

1. **Strategy:** which workflow the model should follow.
2. **Execution:** which tools it may use and how long commands may run.
3. **Memory:** when the conversation should be compacted.

Freehand returns those decisions to the model.

Instead of dozens of specialized tools, the model gets a shell and builds the abstraction the task needs. Instead of a fixed timeout, it chooses how long to wait. Instead of threshold-based compaction, it edits the native conversation file, replacing stale logs with checkpoints or removing screenshots after inspecting them.

The meter matters because autonomy needs feedback:

```text
[harness] turn 42 | context 48.7K tokens | $9.32 | 104 min elapsed
```

It tells the model where it stands, without prescribing what it should do next.

## The Results

The [Freehand paper](https://arxiv.org/html/2612.02442v2) evaluated five domains and three frontier model families. Across all 11 model-benchmark settings, Freehand achieved the highest score and lowest cost.

Against the model providers' own first-party harnesses, it improved the mean score by **5.1 percentage points** while reducing cost by **45%**.

On the ten GPT-6-astra and Claude Opus 5.5 settings, the mean moved in both directions at once:

![Chart showing Freehand at the quality-cost frontier, with higher scores and lower cost than the evaluated harnesses](freehand-quality-cost.webp)

*Data from the paper's ten GPT-6-astra and Claude Opus 5.5 settings; analysis and chart by the author.*

This is the strongest signal in the paper. Freehand is not trading quality for efficiency, or efficiency for quality. It removes enough overhead to improve both.

The result also exposes a problem with a simple "tools make agents more capable" assumption. A tool is only useful if invoking and observing it is cheaper than composing an alternative from the environment. With a capable model, a shell pipeline can be the more efficient interface.

## Simpler Means Fewer Imposed Decisions

In one GUI booking task, Codex used 430 calls for 316 actions. Freehand wrote scripts that batched inputs, screenshots, and checks, completing the task in 139 calls. Cost fell from $57.45, with a failed booking, to $9.95 for a successful one.

In another task, a dedicated read tool loaded a 78-page PDF into OpenCode's context. Freehand converted documents to text on disk and selected only the relevant lines. It used 1.16 million input tokens instead of 9.09 million while reaching essentially the same score.

On a long optimization task, a fixed 30-second timeout forced `mini-swe-agent` into 334 polling steps. Freehand set an appropriate timeout, waited for 24 minutes in one call, and finished at a fraction of the cost.

The last comparison is important. `mini-swe-agent` was already bash-only, yet it still performed worse. A small tool list is not the point. The model needs control over how that tool is used.

The ablations help separate three causes:

- Restoring Codex's prompt and specialized tools reduced accuracy by 2.5–3.8 points and increased cost by 52–67%.
- Replacing model-managed context with threshold compaction did not materially change accuracy, but increased cost on long tasks.
- Replacing Freehand with a bash-only harness that retained fixed workflows and timeouts increased cost by 30%.

Strategy and execution freedom drive the score. Context editing mainly improves economics as the task becomes long enough to accumulate stale evidence.

## The Crucial Caveat

Freehand does not always win. On Terminal-Bench 4, the advantage reversed with every lower-tier model tested:

![Diverging bar chart showing first-party harness advantages for lower-tier models reversing to Freehand advantages for frontier models](freehand-model-crossover.webp)

*Freehand minus first-party score on Terminal-Bench 4; negative values favor the first-party harness.*

That reversal matters more than the aggregate score. It shows the effect is not caused by Freehand being universally better engineered. The same DeepSeek Harness that helped DeepSeek V4.1 Flash trailed Freehand when paired with a stronger frontier model.

This is the paper's "crutch to cage" thesis:

- Presets compensate for weak planning and unreliable tool use.
- As the model improves, those same presets may override better task-specific decisions.
- The crossover depends on model capability, task horizon, and risk.

The lesson is not "remove the harness". It is "remove decisions the model can now make better with live evidence."

## The Result

With frontier models, Freehand improved score and cost by letting the model choose its strategy, tools, timeouts, and context. With lower-tier models, prescribed workflows, specialized tools, and automatic memory management compensated for weaker planning and tool use.

That makes Freehand an interesting follow-up to [Models vs. Harnesses](/posts/Models-vs-Harnesses/): the balance shifts as the model becomes capable enough to manage more of its own context.

*Results in this post are based on [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442).*
