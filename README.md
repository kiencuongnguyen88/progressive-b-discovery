## Try it in 3 minutes

If you want to try the method now:

1. Open [`docs/quick-start.md`](docs/quick-start.md).
2. Write one rough intent.
3. Describe your current B.
4. Use the compact prompt.
5. Capture feedback.
6. Create one checkpoint.

You do not need a perfect specification to start.

---

## Repository Map

This repo is organized as a small public method kit.

If you are new, start with the quick-start guide, then use the templates and prompts when you run your own loop.

### Main files

| Path | Role |
|---|---|
| [`README.md`](README.md) | Main concept and overview |
| [`docs/quick-start.md`](docs/quick-start.md) | First loop guide for new users |
| [`examples/simple-tool-example.md`](examples/simple-tool-example.md) | A simple example showing one Progressive B Discovery loop |
| [`examples/first-loop-readback-example.md`](examples/first-loop-readback-example.md) | A completed readback example showing what one loop can leave behind |
| [`examples/bounded-work-current-b-example.md`](examples/bounded-work-current-b-example.md) | Shows how successful bounded work returns evidence to a larger Current B without automatically closing it |
| [`examples/progressive-b-repo-v02-case-study.md`](examples/progressive-b-repo-v02-case-study.md) | A self-hosting case from this repo's public history: provisional direction, revert, narrower update, and coherence repair |
| [`examples/continue-from-checkpoint-example.md`](examples/continue-from-checkpoint-example.md) | Shows how a new chat or agent can preserve accepted state, fresh-read mutable facts, and continue the exact next move |
| [`examples/improve-with-stable-b-example.md`](examples/improve-with-stable-b-example.md) | Optional example of comparing improvements against a Full Baseline while keeping Current B stable |
| [`prompts/progressive-b-discovery-prompt.md`](prompts/progressive-b-discovery-prompt.md) | Prompt pack for running the method with AI |
| [`templates/checkpoint-template.md`](templates/checkpoint-template.md) | Template for preserving the current understanding |
| [`templates/construction-trail-template.md`](templates/construction-trail-template.md) | Template for preserving lineage and build history |
| [`templates/agent-box-template.md`](templates/agent-box-template.md) | Template for giving an AI agent a bounded working scope |
| [`templates/human-feedback-template.md`](templates/human-feedback-template.md) | Template for capturing real human feedback |

### Recommended reading path

For a first-time reader:

1. Read [`README.md`](README.md) for the core idea.
2. Open [`docs/quick-start.md`](docs/quick-start.md) to run the first loop.
3. Use [`templates/human-feedback-template.md`](templates/human-feedback-template.md) after reviewing a rough version.
4. Use [`templates/checkpoint-template.md`](templates/checkpoint-template.md) to preserve what is now understood.
5. Use [`prompts/progressive-b-discovery-prompt.md`](prompts/progressive-b-discovery-prompt.md) when asking an AI agent to continue.
6. Use [`examples/simple-tool-example.md`](examples/simple-tool-example.md) to see the method in action.
7. Use [`examples/first-loop-readback-example.md`](examples/first-loop-readback-example.md) to see what one completed loop leaves behind.
8. Use [`examples/bounded-work-current-b-example.md`](examples/bounded-work-current-b-example.md) to see how bounded work can pass while the larger Current B is still developing.
9. Use [`examples/progressive-b-repo-v02-case-study.md`](examples/progressive-b-repo-v02-case-study.md) to see one self-hosting history from provisional direction to narrower `v0.2` public changes.
10. Use [`examples/continue-from-checkpoint-example.md`](examples/continue-from-checkpoint-example.md) to see how another chat or agent can continue without restarting accepted work.

### Minimal use path

If you only want to try the method once, use this path:

1. Write your rough intent.
2. Describe your current B.
3. Ask AI to create or improve a rough version.
4. Use the result in reality.
5. Capture human feedback.
6. Create a checkpoint.
7. Decide patch or rebuild.

Use these files:

- [`docs/quick-start.md`](docs/quick-start.md)
- [`templates/human-feedback-template.md`](templates/human-feedback-template.md)
- [`templates/checkpoint-template.md`](templates/checkpoint-template.md)
- [`prompts/progressive-b-discovery-prompt.md`](prompts/progressive-b-discovery-prompt.md)
- [`examples/first-loop-readback-example.md`](examples/first-loop-readback-example.md)

### For AI agents

When using this repo as context for an AI agent, provide:

- the current B;
- the current version;
- human feedback;
- source state;
- trust state;
- known debt;
- the desired next move.

Recommended agent instruction:

    Use Progressive B Discovery.
    Preserve lineage.
    Create a checkpoint.
    Identify known debt.
    Recommend patch or rebuild.
    Keep the next step practical.

### Current repo state

Version: v0.2

State: early public method seed

Current structure:

- overview;
- quick start;
- templates;
- prompt pack;
- simple example;
- first-loop readback example;
- bounded-work / Current-B example;
- self-hosting repository case study;
- continue-from-checkpoint example;
- stable-B improvement example.

Next development direction:

- collect feedback from real readers and users;
- improve public wording through reader feedback;
- add or improve examples after real use;
- keep the repo small and practical.

---

## 1. What is Progressive B Discovery?

Progressive B Discovery is a method for building tools, workflows, or products when the final target is not fully clear at the beginning.

Instead of forcing a perfect specification upfront, the method starts with a rough target, builds a usable version, tests it in real work, captures feedback, creates checkpoints, and rebuilds from a clearer understanding.

Basic loop:

```
vague intent
→ rough version
→ real use
→ feedback
→ lineage
→ checkpoint
→ clearer B
→ cleaner rebuild
→ repeat
```

The goal is not perfect first code.

The goal is a recoverable path toward a better product.

---

## 2. The Core Idea

Many AI-assisted projects start with an unclear target.

This is normal.

A human may know:

* what feels useful;
* what is missing;
* what is confusing;
* what is too heavy;
* what is not trustworthy yet;
* what should be easier.

But they may not know how to write a full technical specification, database schema, architecture, or test suite.

Progressive B Discovery treats this as the starting point.

Start close enough.
Use the result.
Learn from reality.
Record what changed.
Checkpoint what is now understood.
Rebuild from a clearer B.

---

## 3. What is “B”?

“B” means the target state.

It can be:

* a tool;
* a workflow;
* a document system;
* an internal dashboard;
* an AI-assisted process;
* a small-team operating system;
* a product direction.

In many real projects, B is not fully visible at the beginning.

B becomes clearer through use.

Key sentence:

```
B is not fixed from day one.
B develops through runtime.
```

### Improve a version without changing B

B does not need to change every loop. When the target is already clear, bounded work can improve the Current Version within the same Current B and its Fixed Boundaries. For an accepted scope, open new improvement work only when material evidence or explicit Human direction warrants it, within the existing authority.

A new implementation candidate is not automatically a Proposed Next B. Record a material target change as Proposed Next B. Changes to a bounded work scope or its acceptance conditions require appropriate authorization; they do not automatically change B. Candidate adoption follows the decision and any Human Gate defined for the work.

For improvement work, preserve the last selected and accepted whole-product version as the **Full Baseline**, including its accepted scope and evidence. Compare a proposed replacement against that baseline, not only against other candidates. Keep the baseline if no candidate demonstrates a justified improvement within the existing or authorized revised acceptance conditions. Advance the Full Baseline only after the resulting whole-product version is accepted under the applicable decision or Human Gate.

See the optional [stable-B improvement example](examples/improve-with-stable-b-example.md).

---

## 4. Who is this for?

Progressive B Discovery is useful for:

* non-developers building tools with AI;
* developers using agents to speed up work;
* founders building early products;
* operators turning workflows into tools;
* creators building personal systems;
* product managers exploring unclear requirements;
* small teams building internal tools;
* anyone using AI when the target is still fuzzy.

Developers already use stronger boxes: repos, branches, tests, CI, reviews, logs, and rollbacks.

Non-developers need a lighter version of that structure.

Progressive B Discovery gives that lighter structure.

---

## 5. Why this matters

AI can make building much faster.

But faster building does not automatically mean better direction.

Without lineage and checkpoints, AI-assisted work can create:

* messy code;
* unclear decisions;
* lost context;
* hidden technical debt;
* fragile architecture;
* repeated rework;
* projects that cannot be rebuilt cleanly.

Progressive B Discovery helps keep the path recoverable.

Key sentence:

```
Human gives reality feedback.
AI uses lineage and checkpoints to rebuild better.
```

---

## 6. The Basic Loop

### Step 1 — Start with a rough intent

You do not need a perfect spec.

Start with a simple statement:

```
I want a tool that helps me do X better.
```

### Step 2 — Build a rough version

Use AI to create the first usable version.

It may be ugly.

That is acceptable.

The first version is not the final product.
It is a probe.

### Bounded work inside a Progressive B loop

A Progressive B loop may contain one or more bounded pieces of work.

An Agent Box is one way to define a bounded piece of work. It has its own goal and exit condition, but it is not the larger Current B.

A successful box returns evidence to the larger loop:

```text
Current B
→ bounded work / Agent Box
→ build, test, compare, or probe
→ evidence from real use
→ update Current B
```

This distinction matters:

```text
bounded work complete
does not automatically mean
Current B accepted
```

The larger B may still have unresolved parts outside the box that just finished.

### A proposed next B is still a proposal

Evidence can make a different target look better.

AI may propose a next B, but a newer proposal does not silently replace the Current B.

Keep the Current B until the decision or Human Gate set for that target change is satisfied.

Short principle:

```text
Proposed Next B
!=
Current B
```

### Step 3 — Use it in reality

Do not judge only by theory.

Use the tool in a real workflow.

Ask:

* Does this help?
* Where does it slow me down?
* What feels unclear?
* What is missing?
* What is too much?
* What do I not trust yet?

### Step 4 — Capture feedback

Human feedback should focus on real use.

Example:

* This part works.
* This part is confusing.
* This button is not needed.
* This output is useful but too long.
* This result needs readback.
* This workflow should be simpler.

### Step 5 — Preserve lineage

Lineage means the trail of how the tool evolved.

It records:

* what the human wanted;
* what AI built;
* why a direction was chosen;
* what worked;
* what failed;
* what should be kept;
* what can be removed;
* what should be rebuilt later.

Lineage is the map that helps AI repay technical debt.

### Step 6 — Create a checkpoint

A checkpoint freezes the current understanding.

A good checkpoint answers:

* What are we building?
* What does the current version do?
* What is the current B?
* What has been tested?
* What is trusted?
* What is still unclear?
* What debt is known?
* What should be kept if we rebuild?

### Separate work completion from B acceptance

A checkpoint should answer two different questions:

1. Did the bounded work finish successfully?
2. Is the Current B accepted for the scope we are actually deciding about?

These are not the same question.

A completed task, an empty work list, or one successful Agent Box is evidence. It is not automatic proof that the larger B is ready.

`Accepted for this scope` means the declared scope has enough evidence, no material unresolved item remains inside that scope, and the current result is ready to stand until new material evidence appears.

Short principle:

```text
Do not close B only because the current work list is empty.
Do not invent more work after B is accepted for its declared scope.
```

### Step 7 — Patch or rebuild

After a few loops, choose:

Patch when:

* the current version is close enough;
* the structure still makes sense;
* only small changes are needed;
* the debt is visible and manageable.

Rebuild when:

* the target is now much clearer;
* the current structure no longer fits;
* patches are making the system heavier;
* the construction trail is clear enough to rebuild safely.

Rebuild is not failure.

Rebuild is how the system becomes cleaner after the target becomes clearer.

---

## 7. Key Principle

Technical debt is acceptable when recoverability remains.

Recoverability comes from:

* lineage;
* checkpoints;
* source state;
* feedback;
* readback;
* known debt notes;
* rebuild notes.

If these are preserved, AI can rebuild from a clearer map.

---

## 8. The 3D Print Analogy

The first version may be ugly.

The second version may still be rough.

But each version teaches you something.

You see the shape more clearly.
You measure what does not fit.
You adjust the design.
Then you print again.

Tool-building with AI works the same way.

```
The current tool is the print.
The lineage is the design trail.
The checkpoint is the current measurement.
The rebuild is the next cleaner print.
```

---

## 9. Human and AI Roles

### Human role

The human does not need to understand every line of code.

The human should provide reality feedback:

* useful or not;
* missing or excessive;
* clear or confusing;
* trusted or not trusted;
* worth continuing or worth rebuilding.

### AI role

The AI should:

* build rough versions;
* read lineage;
* preserve checkpoints;
* classify known debt;
* suggest patch or rebuild;
* create readback when needed;
* rebuild from a clearer B.

---

## 10. Minimal Checkpoint Template

Use this structure after each meaningful loop.

### Current B

What are we trying to build now?

### Current Version

What does the current version do?

### What Works

* ...

### What Does Not Fit Yet

* ...

### Human Feedback

Missing:

* ...

Excessive:

* ...

Confusing:

* ...

Useful:

* ...

Not trusted yet:

* ...

### Known Debt

Code debt:

* ...

Context debt:

* ...

Source debt:

* ...

Decision debt:

* ...

Verification debt:

* ...

### Keep If Rebuild

* ...

### Remove If Rebuild

* ...

### Next Move

Choose one:

* patch;
* checkpoint;
* rebuild;
* pause.

---

## 11. Minimal Construction Trail Template

Use this to preserve the path.

### Original Intent

What did the human want at the beginning?

### Build Steps

1. ...
2. ...
3. ...

### Major Decisions

Decision:

* ...

Reason:

* ...

State:

* proposal;
* tested;
* accepted;
* replaced.

### Runtime Feedback

* ...

### Checkpoints

Checkpoint 01:

* ...

Checkpoint 02:

* ...

### Rebuild Notes

If rebuilding from here, keep:

* ...

If rebuilding from here, remove:

* ...

---

## 12. Agent Box Template

Use this when asking an AI agent to work inside explicit boundaries while allowing declared freedom inside those boundaries.

The full Agent Box template separates what must stay fixed from what the agent may vary, compare, test, or improve, then records what evidence returns to the Current B.

### Goal

What should the agent move toward?

### Current B

What is the current best understanding of the target?

### Scope

What can the agent work on?

### Inputs

Files:

* ...

Database:

* ...

Notes:

* ...

Previous checkpoint:

* ...

### Allowed Actions

* inspect;
* draft;
* patch;
* test;
* create readback;
* propose rebuild.

### Human Gate

The agent should stop and ask for human decision when touching:

* live database;
* source replacement;
* publishing;
* external actions;
* irreversible changes;
* project authority decisions.

### Required Output

* summary of work;
* changed files or proposed changes;
* readback;
* known debt;
* next recommendation.

---

## 13. Patch or Rebuild?

Use patch when the structure still fits.

Use rebuild when the target has outgrown the structure.

Short rule:

```
Patch when the structure still fits.
Rebuild when the target has outgrown the structure.
```

---

## 14. Positive Runtime

Progressive B Discovery works best with positive operating language.

Instead of only saying what not to do, describe the correct path.

Example:

Heavy wording:

```
Do not let AI guess the source.
```

Positive operating wording:

```
Attach source state clearly so AI can read the path.
```

Good language makes the workflow easier to continue.

Key sentence:

```
The way we write shapes the way the agent runs.
```

---

## 15. Current Status

Version: v0.2

State: early public method seed

Origin: extracted from DIAMOND OS runtime practice

First use case: AI-assisted tool-building with unclear target

This repo is an early public package.

It is meant to be improved through use.

---

## 16. Short Version

When the destination is unclear:

1. build a rough B;
2. use it;
3. capture feedback;
4. preserve lineage;
5. checkpoint what is now understood;
6. rebuild from a clearer B.

Progressive B Discovery is not about getting the first version perfect.

It is about making each loop leave behind:

* a better product;
* a clearer target;
* a better map for the next rebuild.
