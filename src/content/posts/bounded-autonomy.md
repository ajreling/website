---
title: Bounded autonomy for AI agents
description: A simple model for letting AI agents do real work without handing them the keys.
date: 2026-12-07
tags: [ai-agents, ai-security, governance]
---

The fastest way to put an AI agent to work is to give it the same access a person has and let it go. It can read the logs, change the configuration, push the code and close the ticket. It feels productive right up until the agent does something nobody expected, with permissions nobody scoped.

There is a better path, and it does not require slowing down. I think of it as bounded autonomy. Agents get real work to do, but the limits on that work live in the system, not in the agent's good behavior.

## The ladder

Most teams adopting agents land somewhere on a three-stage ladder.

![The bounded autonomy ladder](/diagrams/autonomy-ladder.svg)

**Stage 1 is borrowed keys.** The agent runs with a person's full access. The only control is trust in the model and the prompt. This is where most agents start, because it is the quickest to set up.

**Stage 2 is reviewed output.** The agent drafts and a person approves every action. It is much safer, but it does not scale. Every new agent adds review work, and reviewers who approve hundreds of items a day stop reading them closely.

**Stage 3 is enforced boundaries.** The limits live in permissions and code. The agent can only do what its access allows, and the system decides what needs a person. People review exceptions instead of every action.

The point of climbing the ladder is not less autonomy. It is autonomy you can actually expand, because you can see and prove where its edges are.

## Propose, never merge

One pattern does a lot of the work at Stage 3. Let the agent propose changes, but never let it be the one that applies them.

![Propose, never merge](/diagrams/gated-change-flow.svg)

Security controls, detection logic and infrastructure all fit this shape once they live as code. The agent opens a proposed change and explains why. A pipeline validates it, tests it against real history and requires a person's approval before anything is deployed. Every step leaves a record.

The agent can be as creative as it likes inside that boundary. What it cannot do is merge its own work, deploy it, or change the gates it has to pass through. That limit is a permission the agent does not hold, not a line in its instructions.

The difference matters. An instruction in a prompt is a suggestion. A permission the agent does not have is a control.

## Earning autonomy

Some work does need an agent to act directly, without a person approving each step. The question is how to get there safely.

![Autonomy is earned with evidence](/diagrams/earning-autonomy.svg)

Start in shadow mode. The agent makes its decisions and records them, but acts on nothing. Compare those decisions against what actually should have happened. When the agent holds up against that ground truth for a narrow, well-defined case, allow it to act on that case alone.

Then keep watching. Live decisions get recorded and checked the same way. If the agent starts to drift, or the situation changes in ways it was never tested against, it steps back to shadow mode until the evidence is there again.

At every step, an agent that is unsure should stop and ask a person. An agent that guesses confidently is far more dangerous than one that admits it does not know.

## Questions worth asking

If you are putting agents to work, a few questions will tell you where you are on the ladder.

1. Whose credentials does the agent use, and could they be narrower?
2. If the agent is told to do something harmful, what actually stops it? Is that a prompt or a permission?
3. Can the agent change the checks it has to pass?
4. Was the agent tested on real history before it was allowed to act?
5. Could you reconstruct every decision it made last week, and why?
6. What does the agent do when it is not sure?

If the honest answers are "a person's", "the prompt", "maybe", "no", "no" and "guess", the agent is on Stage 1. That is a fine place to experiment. It is not a fine place to run.

## The takeaway

Agents are going to do more and more real work. The teams that get the most out of them will not be the ones that trust them most. They will be the ones that built boundaries clear enough to keep expanding what agents are allowed to do.
