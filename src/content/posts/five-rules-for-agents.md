---
title: Five rules for AI agents you can actually run
description: The engineering behind bounded autonomy, with small code examples for each rule.
date: 2026-12-07
tags: [ai-agents, ai-security, engineering]
---

In [Bounded autonomy for AI agents](/writing/bounded-autonomy/) I described a ladder that goes from agents with borrowed keys to agents working inside enforced boundaries. This post is the engineering underneath that idea.

I build agents around five rules.

- Give every agent the least access it needs
- Anchor decisions on facts that do not change
- Stop and ask a person when unsure
- Prove a change in shadow mode before switching it on
- Record everything

None of them depend on the model being smart or well behaved. That is the point. Each rule is a check in ordinary code that runs whether the model cooperates or not. Here they are in the order an action meets them.

![Every action takes the same path](/diagrams/agent-action-path.svg)

The examples use a security triage agent because that is the kind of work I think about most. The same shape fits any agent that takes actions. The code is simplified to show the idea, not to drop into production.

## 1. Least access, denied by default

Most agent frameworks let you describe the tools an agent should use. That is not the same as limiting what it can do. If the agent holds a credential that can delete things, a clever enough prompt can usually find a way to make it delete things.

So the first check is a plain allowlist. Each agent has a short list of actions it may take. Anything not on the list is refused, and the refusal is recorded.

```python
ALLOWED = {
    "triage-agent": {"add_comment", "set_severity", "close_benign"},
    "tuning-agent": {"open_pull_request"},
}

def authorize(agent, action):
    ok = action in ALLOWED.get(agent, set())
    audit.record(type="authz", agent=agent, action=action, allowed=ok)
    return ok
```

Two details matter here. The default is an empty set, so an agent nobody configured can do nothing. And this check lives outside the model, in code the model cannot edit. Pair it with credentials that are scoped the same way, so that even if the check were bypassed, the underlying access would not allow the action anyway.

## 2. Anchor on facts that do not change

Agents reason over whatever they are given, and a lot of what they are given can be changed by someone else. Display names, ticket titles, descriptions and tags are all editable. If an agent decides what to do based on a field that can be rewritten, then whoever can rewrite that field can steer the agent.

The fix is to anchor decisions on stable identifiers and treat changes to editable fields as a signal rather than as truth.

```python
def same_subject(case, snapshot):
    # Stable ID changed, so this is not the thing we evaluated
    if case.subject_id != snapshot["subject_id"]:
        return False
    # Editable field changed, so note it and let a person look
    if case.title != snapshot["title"]:
        audit.record(type="drift", case_id=case.case_id, field="title")
    return True
```

The agent works from an object ID, a hash or an immutable record. The friendly name is for people. When the editable fields drift away from what the agent saw, that drift is recorded where someone will notice it.

## 3. Stop and ask when unsure

The most dangerous agent is one that guesses confidently. A model's own confidence score helps, but it is not enough on its own, because models can be confident and wrong.

So the check has two parts. The confidence has to clear a threshold, and the evidence the action requires has to actually be present.

```python
REQUIRED_EVIDENCE = {
    "close_benign": {"identity_verified", "known_process", "no_related_alerts"},
}

def ready_to_act(decision, threshold=0.9):
    present = {k for k, v in decision.evidence.items() if v}
    missing = REQUIRED_EVIDENCE.get(decision.action, set()) - present
    return decision.confidence >= threshold and not missing, missing
```

If either part fails, the agent does not act. It escalates to a person and says which evidence was missing. That gives the reviewer a head start and gives you data on where the agent keeps getting stuck.

Writing the evidence requirements down per action also forces a useful conversation. What would a careful analyst need to see before closing this? If the team cannot agree, the agent should not be doing it yet.

## 4. Prove it in shadow mode

Every new behavior starts in shadow mode. The agent makes its decision and records it, and nothing happens. Later the recorded decisions are scored against what a person actually decided.

```python
def handle(agent, case, snapshot, decide, mode="shadow"):
    decision = decide(case)
    audit.record(type="decision", agent=agent, case_id=case.case_id,
                  action=decision.action, mode=mode)
    if not authorize(agent, decision.action):
        return "refused"
    if not same_subject(case, snapshot):
        return "escalate"
    ok, missing = ready_to_act(decision)
    if not ok:
        return "escalate"
    if mode == "shadow":
        return "recorded"
    return execute(decision)

def agreement(decisions, ground_truth):
    scored = [c for c in decisions if c in ground_truth]
    hits = sum(decisions[c] == ground_truth[c] for c in scored)
    return hits / len(scored) if scored else 0.0
```

Notice that shadow mode runs every other check too. You are not only testing whether the agent picks the right answer. You are testing the whole path, including how often it refuses or escalates.

Mode is set per action, not per agent. An agent can be live for adding comments while still in shadow for closing cases. Autonomy grows one narrow action at a time, and any action can be moved back to shadow the moment its numbers slip.

## 5. Record everything

Every step above writes to the audit log. That log is only useful if you can trust it, so each entry carries the hash of the one before it. Change or delete an entry and the chain breaks.

```python
class AuditLog:
    def __init__(self):
        self.entries, self.last_hash = [], "0" * 64

    def record(self, **event):
        entry = {"ts": time.time(), "prev": self.last_hash, **event}
        body = json.dumps(entry, sort_keys=True).encode()
        entry["hash"] = hashlib.sha256(body).hexdigest()
        self.entries.append(entry)
        self.last_hash = entry["hash"]
```

A hash chain in memory is a sketch. In practice you would write to storage the agent cannot modify and anchor the latest hash somewhere separate. The idea is the same. You should be able to answer what the agent did last Tuesday, why it did it, and whether anyone has changed the record since.

The log also feeds everything else. Shadow scoring, drift alerts and the list of evidence the agent keeps missing all come from the same records.

## Putting it together

Put the five checks in a row and you get the path in the diagram. An action either clears every check or stops at the first one it fails. A failed check never falls through to the next.

What I like about this shape is that it does not ask anyone to trust the model. The model is free to be creative about what it proposes. The code decides what actually happens, and the record shows exactly how that decision was made.
