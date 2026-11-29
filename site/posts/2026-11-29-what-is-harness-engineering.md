---
title: "What Is Harness Engineering? Agent = Model + Harness"
subtitle: The model gets the glory; the harness gets the work done. What sits around a model like Claude, and why it decides whether an agent ships or wanders off
date: 2026-11-29
tags: ai, agents, claude, harness-engineering
draft: false
---

You give Claude a task. The first ten minutes are magic. Files open, code appears, the plan sounds right. Then it edits something it had no reason to touch, the tests go red, and it tells you it's done.

The instinct that follows is to rewrite the prompt, or to blame the model. I've done both. Neither is usually the problem.

[Anthropic has the cleanest proof](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents). Give a frontier coding model a single prompt, "build a clone of claude.ai", and it "will fall short of building a production-quality web app". It tries "to do too much at once", attempting "to one-shot the app", and "declares victory on the entire project too early". Keep the model exactly as it is and wrap a thin layer of scaffolding around it: a spec of features, a progress file, a git commit per feature, a browser test before anything counts as done. The same model starts working its way down the list, one feature at a time.

> Same model. Different wrapper. The wrapper is called the **harness**, and engineering it has quietly become a discipline of its own.

That experiment ran a year ago, on the frontier model of the time. The models have come a long way since. [Opus 5.5](https://www.anthropic.com/claude-opus-5-5) is built for "long-running agentic coding and knowledge work", and [Fable 5.2](https://platform.claude.com/docs/en/models/overview) for "demanding reasoning and long-horizon agentic work". The lesson has outlasted every model since. Claude Code's [guide for today's models](https://code.claude.com/docs/en/best-practices) still warns that "Claude stops when the work looks done".

## The problem with a vanilla model

A vanilla model is a brilliant text predictor with no memory, no hands, and no way to check its own work. Chatbots hid that. Every answer is one turn long, a human reads it, and judgement stays with the person.

```raw
<p>Agents take the human out of the middle, and every weakness becomes an incident. I wrote about the scariest version in <a href="/blog/nine-of-ten-steps/">Nine of Ten Steps</a>: an agent skips a step and writes a confident answer anyway. Nobody notices, because it reads fine.</p>
```

Anthropic's research on long-running agents ran into the same two habits in coding agents. One is trying to build the whole app in a single pass. The other is stopping early, because the work *looks* done.

[Databricks names](https://www.databricks.com/blog/ai-harness) two more ways a long session goes stale. **Context rot**: "as conversation history grows, the model's reasoning quality degrades". **Tool overload**: "giving the model too many tools at once increases confusion and slows decision-making before any work begins".

The built-in fix for a filling context window is compaction, summarising the conversation so the agent can keep going. It isn't enough. Anthropic's verdict is blunt: "compaction isn't sufficient", because it "doesn't always pass perfectly clear instructions to the next agent".

Behind all of these sits one mechanism, and it's the line I'd like you to leave with.

> **The model only ever sees what the harness gives it.**

The problem with a vanilla model isn't intelligence. It's the absence of structure around the intelligence.

## Agent = Model + Harness

So what exactly is the harness? [Vivek Trivedy's summary](https://www.langchain.com/blog/the-anatomy-of-an-agent-harness) on the LangChain blog is the cleanest I've found: **Agent = Model + Harness**. "If you're not the model, you're the harness." The model contains the intelligence. The harness is everything that makes it useful.

The term is easy to confuse with its neighbours, so here is the ladder. Prompt engineering crafts what you say. Context engineering curates what the model sees. Harness engineering designs the environment the model works in, and the first two live inside it. It also gives you a useful diagnostic. The agent misread your instructions? Fix the prompt. It's missing information, or working from stale context? Fix the context. It's stuck in a state it can't recover from, or calling tools in the wrong order? That's harness work.

## What's actually inside a harness

Open one up and the same handful of parts show up in nearly every implementation. What surprised me was how little of it is about the prompt.

- **The loop.** Gather context, take action, verify the work, repeat until something says stop. [LangChain defines](https://www.langchain.com/blog/how-to-build-a-custom-agent-harness) an agent as "a model calling tools in a loop until it completes a task and returns a result". It's the difference between answering and working.
- **Context and memory.** Compaction, retrieval, trimming stale turns, shrinking large tool outputs. This is where context rot lives, and the strongest harnesses fight it by keeping memory in files rather than in the model.
- **Tools.** The schemas that expose the shell, the filesystem, the browser, your APIs. [Anthropic's team](https://www.anthropic.com/engineering/building-effective-agents) says it "spent more time optimizing our tools than the overall prompt". Less is often more, too. [Vercel](https://www.mongodb.com/company/blog/technical/agent-harness-why-llm-is-smallest-part-of-your-agent-system) removed eighty percent of its agent's tools and "watched success rates climb from eighty to one hundred percent", same model.
- **Sandboxes.** Tool calls run somewhere a bad command can't do harm. [Claude Code's sandbox](https://code.claude.com/docs/en/sandbox-environments) "uses operating system primitives to restrict the filesystem and network access" of the commands it runs.
- **Guardrails.** Deterministic gates, approvals, allowlists. This is the part people get wrong. A prompt is an instruction, not a security boundary. Claude Code's [hooks](https://code.claude.com/docs/en/hooks) are the concrete version: a handler on `PreToolUse` can veto a tool call with an exit code, so "please don't run rm -rf" becomes code that can't be argued with.
- **Verification.** Something outside the model checks the work: a test, a browser, a second agent. [Databricks' test](https://www.databricks.com/blog/ai-harness) for a good harness is that it doesn't "just let the model act", it checks the work. [Addy Osmani](https://addyosmani.com/blog/agent-harness-engineering/)'s reason is sharper: "agents reliably skew positive when grading their own work". [Mitchell Hashimoto](https://mitchellh.com/writing/my-ai-adoption-journey) puts it from the user's side: "If you give an agent a way to verify its work, it more often than not fixes its own mistakes and prevents regressions."

One deeper lesson comes from [the SWE-agent paper](https://arxiv.org/abs/2405.15793). Its authors treated the tools as an interface in their own right, an agent-computer interface, and found it "significantly enhances an agent's ability to create and edit code files, navigate entire repositories, and execute tests". The tools are not plumbing. They're part of how the model thinks.

## The evidence: change the harness, not the model

If the harness were only plumbing, none of this would matter much. The numbers say otherwise, and these are the companies' own.

- [LangChain's team](https://addyosmani.com/blog/agent-harness-engineering/) "moved a coding agent from Top 30 to Top 5" on the Terminal-Bench leaderboard "by changing only the harness".
- [Harvey's legal agents](https://www.mongodb.com/company/blog/technical/agent-harness-why-llm-is-smallest-part-of-your-agent-system) "more than doubled their accuracy through harness optimization alone".
- [OpenAI's Codex team](https://openai.com/index/harness-engineering/) built an internal product in five months with "zero manually-written code": roughly a million lines, about 1,500 pull requests. Their summary is five words: "Humans steer. Agents execute."

Anthropic's research makes the same point from the other side. In the setup below, the biggest improvement didn't come from better instructions. It came from letting the agent see its own work: "providing Claude with these kinds of testing tools dramatically improved performance".

[Osmani's one-liner](https://addyosmani.com/blog/agent-harness-engineering/) is the whole thesis: "A decent model with a great harness beats a great model with a bad harness."

## A real harness, dissected

Anthropic's setup for long-running agents is the best documented harness I know of, so let's open it up. The goal: turn one short prompt into a large working application.

**The first session sets the stage.** An initializer agent turns the prompt into a JSON spec: over 200 features, every one marked `passes: false`. It writes an `init.sh` that starts the dev server, a `claude-progress.txt` log, and makes the first git commit.

**Every session after that runs the same loop.**

```raw
<!-- Diagram: first cut on the site's existing loop styles. Swap for a custom diagram later. -->
<figure class="diag">
  <figcaption><span class="diag-k">One session</span> Every session after the first runs this</figcaption>
  <div class="loop-row">
    <div class="loop-node">Plan<span>read the spec, reason, pick one feature</span></div>
    <div class="loop-arr">→</div>
    <div class="loop-node">Build<span>that one feature, nothing else</span></div>
    <div class="loop-arr">→</div>
    <div class="loop-node">Verify<span>use it in a browser, as a user would</span></div>
    <div class="loop-arr">→</div>
    <div class="loop-node loop-node-end">Commit<span>flip <code>passes</code>, write the log, end</span></div>
  </div>
  <p class="loop-note">The next session starts blank and reads all of this back from the repo.</p>
</figure>
```

Each session starts blank. It reads the spec, the git log and the progress file, works out where things stand, and commits to one feature. It builds that one thing, uses it in a real browser "as a human user would", and only then flips `passes` and commits. If the app is already broken when the session opens, it runs `git revert` first, because building on a broken base "would likely make the problem worse".

Every piece answers a specific failure. The all-failing spec means there is always visible work left, which kills the early victory. One feature per session keeps the context small. The browser gate kills "looks done, isn't done". And the commit is the checkpoint: the last good state is one revert away, and a second attempt can branch from it.

[The 2026 follow-up](https://www.anthropic.com/research/harness-design-long-running-apps) split the work across three roles. A **planner** writes the spec, a **generator** implements it, and an **evaluator** drives the running app in a browser and grades it. In my own runs this is where Opus 5.5 and Fable 5.2 have impressed me most: they follow the loop and hand off cleanly between the steps. It costs more, about six hours and $200 against twenty minutes and $9 for a solo run, and buys a clear quality gap. Then the twist that keeps this field honest. When a newer model arrived, Anthropic deleted a piece of that scaffolding, because the model no longer needed it. "The space of interesting harness combinations doesn't shrink as models improve. Instead, it moves."

## The same harness on production agents

Claude Code and Codex ship with a harness because they are coding agents: a repo, a shell and a test suite are right there. The agents we run in production are built on LangChain and ADK, and none of that comes for free. The framework gives you the loop and the state. The rest of the harness is yours to add. The good news is that both frameworks already have a slot for each part.

| Harness part | LangGraph | ADK |
| --- | --- | --- |
| What "done" means | A state schema and an explicit end node, both written by you | The agent's instruction plus `session.state`, a dict that grows as the conversation runs |
| Checkpoint and history | A snapshot [at each super-step](https://docs.langchain.com/oss/python/langgraph/checkpointers), with `get_state_history` to look back and `update_state` to branch | Every state change is written onto a session event, through `append_event` |
| Verify before done | A node that checks the work before the end | `after_model_callback`, or a checker agent |
| Gates and guardrails | `interrupt()` pauses the run until someone answers; [middleware](https://docs.langchain.com/oss/python/langchain/middleware) hooks around every model and tool call | `before_` callbacks can stop a step before it happens; return an `LlmResponse` and the model call is skipped |
| Memory beyond one run | The Store, for data "outside the graph state" | `user:` and `app:` state prefixes, shared across sessions |

[LangGraph's docs](https://docs.langchain.com/oss/python/langgraph/interrupts) say to "use a durable checkpointer in production". [ADK's](https://adk.dev/sessions/state/) say of the in-memory session service: "State is lost on restart." Until state lives in a database you have the loop without the commit, so that is where I'd start.

Then make verification a step, not a hope in the prompt. In LangGraph that is a node before the end. In ADK it is a [callback](https://adk.dev/callbacks/types-of-callbacks/) or a checker agent. And turn it into a regression test. [ADK's eval sets](https://adk.dev/evaluate/) run the agent against predefined conversations, its built-in `tool_trajectory_avg_score` is an "exact match of tool call trajectory", and you can "integrate agent evaluations into your CI/CD pipelines".

```raw
<p>That is <a href="/blog/nine-of-ten-steps/">the evals idea from an earlier post</a>, arriving from the other direction. It also finishes the thought in <a href="/blog/story-from-chatbots-to-agents/">the frameworks post</a>. The framework ships the loop, and it is the swappable part. The harness is what you build around it, and it is the part worth keeping when the framework changes.</p>
```

## When to reach for it, and when to stop

A harness pays when the model has to act, not just answer: many dependent steps, real systems on the other end, and a result you can check. Coding agents, research pipelines, browser agents. For a one-shot question, a thin wrapper is the right harness, and anything heavier only adds cost and new ways to fail.

When you build one, grow it like a ratchet, not a blueprint. [Osmani's rule](https://addyosmani.com/blog/agent-harness-engineering/): "you only add constraints when you've seen a real failure."

The rules in my own setup started that way, some of them while I was writing this post. Two research agents blew past a soft budget of about 150k tokens in a single round, spending 195k and 375k. A rule written beforehand, two blown budgets means stop, is what halted them. And the first draft quoted sources at length, and read perfectly well, until each page was opened and several of the quotes turned out not to be there. They had come from a research summary.

> A wrong answer from an agent reads exactly like a right one. That is what the harness is for.

Prompt engineering fixed how we ask. Context engineering fixed what the model sees. Harness engineering fixes what the model can do, and how it is kept honest while doing it.

The best AI won't be the one with the biggest model. It will be the one with the most carefully engineered harness.

---

*Thanks for reading — ping me at dengalebr@gmail.com to discuss.*
