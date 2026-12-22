[Taxueovo](https://github.com/Taxueovo)　/　Engineering Notes　/　03

# Building Verifiable Multi-Agent Workflows

A planner proposes a machining route. A second agent finds a suitable machine. A reviewer approves the match. Then an engineer edits the diameter on one operation.

Which parts of the review still hold?

## One edit, two different answers

Consider a fictional example. An operation needs a turning diameter of 78 mm. The selected machine has a documented limit of 80 mm for the assumed setup. The editor changes the operation to 84 mm.

The original comparison was correct. It also became irrelevant the moment the input changed.

| Artifact | After the edit |
| --- | --- |
| Machine specification | Keep the 80 mm limit if its source and setup are unchanged. |
| Previous check | Preserve it in the history with the original 78 mm input. |
| Current check | Flag the 84 mm requirement against the 80 mm limit. |
| Route summary | Withdraw the earlier conclusion and request another review. |

Even the original pass established only one dimensional check. Tool access, workholding, tolerances, and availability still need independent consideration.

## Separate the proposal from the check

In [Shaft-Machining-Planner](https://github.com/Taxueovo/Shaft-Machining-Planner#plannerworker-execution-and-engineering-review), a planner proposes a graph of tasks. Workers handle different questions about the route, resources, and quality. A scheduler checks dependencies and tool permissions before running them.

The useful output of a reviewer is a **claim tied to an operation and its evidence**. An operation number locates the claim. A reference identifies the source. A deterministic check can then compare a specific requirement against a recorded limit. The source still needs to apply to that setup.

Manual route edits trigger a fresh review in the planner. For an automated repair, the dependency graph identifies which downstream tasks need to run again.

## Make it easy to challenge a result

A practical test changes the 78 mm input to 84 mm while leaving every earlier review in storage. Three things should be visible to the engineer.

1. The previous conclusion belongs to an older route.
2. The new check identifies the affected operation and the conflicting limit.
3. A missing replacement machine leaves an open question for engineering review.

[Sharable-Agent-Crew](https://github.com/Taxueovo/Sharable-Agent-Crew#features) addresses a related problem. A published team version fixes the roles and tools another person can run. Reproducing a particular decision also requires the inputs, evidence, and execution history for that run.

---

[Previous · When to Act](autonomy.md)　·　[Back to the profile](https://github.com/Taxueovo)
