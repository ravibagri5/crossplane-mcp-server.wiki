# Prompt cookbook

Prompts and questions that work well, and why. Contributions welcome — if you
found a phrasing that gets a consistently better answer, add it.

These are written as things you say to your assistant, not as tool calls. You
should not need to know tool names; if you do, that is a defect worth
[reporting](https://github.com/ravibagri5/crossplane-mcp-server/issues/new?template=documentation.yml).

## Built-in prompts

Four prompts ship with the server. Most clients surface these as slash commands
or templates. List them with `crossplane-mcp-server prompts`.

| Prompt | Use it for |
| --- | --- |
| `diagnose_resource` | One resource is broken and you want the cause |
| `control_plane_review` | A general health sweep of the whole control plane |
| `explain_platform_api` | Understanding what a platform team's XRDs offer |
| `assess_deletion` | Working out what a delete would actually destroy |

## Triage

**"Give me a health summary of this control plane. What is failing right now,
and what is the most urgent thing?"**

Starts broad, then narrows. Asking for "the most urgent thing" is what stops
the model listing forty warnings without ranking them.

**"Are any providers unhealthy or stuck on an old revision?"**

Package problems cause resource problems, so this is often the real answer when
many managed resources fail at once.

**"Nothing has reconciled for an hour. Where do I look?"**

Deliberately vague, which is the point — it exercises the diagnostic path
rather than your guess about the cause.

## Debugging one resource

**"My `Bucket` named `data` says `Synced=False`. Walk down from the claim and
tell me the first thing that is actually broken, not every symptom."**

The "first thing, not every symptom" phrasing matters. Without it, models tend
to report every unhealthy node in the tree.

**"Show me the events and conditions for this resource, and tell me whether
this is a transient error or a permanent one."**

The transient-versus-permanent distinction is usually what you actually want to
know, and models will not volunteer it.

**"This claim has been `Ready=False` since yesterday but has no events. What
does that imply?"**

Absence of evidence is diagnostic here — it usually points at the composite or
Composition rather than the provider.

## Understanding a platform

**"What platform APIs does this control plane offer? Explain them the way you
would to a developer who has never used Crossplane."**

Good for onboarding. The second sentence stops the model answering in XRD
jargon.

**"I want to create a database. Which XRD should I use, what are the required
fields, and what will it actually create?"**

The third clause pulls in the Composition, which is the part developers
normally cannot see.

**"Compare these two Compositions for the same XR. When would I want each?"**

## Before changing something

**"If I delete this claim, what gets destroyed and what gets orphaned?"**

The distinction is `deletionPolicy` per composed resource, and getting it wrong
is expensive.

**"Is anything protected by a `Usage` that would block a delete?"**

**"What would this Composition produce for this claim? I want to see it before
I apply anything."**

Uses rendering, so it needs the `crossplane` CLI and a container runtime — see
[Troubleshooting](Troubleshooting#crossplane_composition_render-fails).

## Drift

**"Has anything drifted from what its Composition intends? Ignore resources
that are simply still reconciling."**

The second sentence removes most of the false positives.

**"This resource keeps changing. Is something fighting over it?"**

## Phrasings that work less well

Worth knowing so you do not waste a round trip.

| Instead of | Say | Why |
| --- | --- | --- |
| "List everything" | "Summarise by kind, then show me only the unhealthy ones" | Full listings blow the context window |
| "Fix this" | "What would fix this, and what command would I run?" | The server cannot write; asking it to act wastes a turn |
| "Is my cluster healthy?" | "What is failing, and rank it by blast radius" | Yes/no questions get yes/no answers |
| "Check the S3 bucket" | "Check the `Bucket` managed resource named `data`" | Kind and name resolve much more reliably than prose |
| Asking about a different cluster with no context | "Using cluster `staging`, ..." | Otherwise it answers about the default target |

## Multi-cluster

**"List the control planes you can reach."**

Do this first when you have several contexts. Then:

**"Using cluster `prod-eu`, what is failing?"**

Naming the cluster explicitly avoids the most common source of confusing
answers — a correct answer about the wrong cluster.
