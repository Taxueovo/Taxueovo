[Taxueovo](https://github.com/Taxueovo)　/　Engineering Notes　/　01

# Designing Long-Term Memory for Companion Agents

Ask a companion, “Which plot did we send?” Now ask it, “Which plot did we almost send?” Both questions refer to the same afternoon. The difference is a decision made halfway through it.

## Keep a correction attached to its subject

Consider this fictional exchange about a paper.

| Time | Message |
| --- | --- |
| Mon 10:00 | “Use `stress_v3.svg` for Figure 4.” |
| Mon 10:12 | “The units on that one are wrong. Use `stress_v4.svg` instead.” |
| Mon 10:21 | “I sent the corrected plot.” |
| Tue 09:30 | “For the slides, use the simplified version.” |

A summary such as “The user prefers simplified plots” loses the distinction between the paper and the slides. Keeping only the latest filename loses the reason the first one was rejected.

Three details change the answer.

- **Scope.** The paper, Figure 4. The slide deck has its own scope.
- **Change.** Version 4 replaced version 3 because the units were wrong.
- **Evidence.** The user reported sending the corrected plot at 10:21. The message did not name the attachment.

That last distinction matters. Version 4 is the best inference. Verifying the attachment would require a different source.

## What counts as remembering?

“Do you remember the graph with the wrong units?” is an invitation to explain a decision. “Can you tell me which file I attached?” asks for evidence. A companion can answer the first question confidently and still need help with the second.

## Test the difference

I would keep the four messages fixed and vary only the question.

| Question | What a good answer preserves |
| --- | --- |
| Which file should go in the paper? | Version 4, with the units corrected. |
| Why did we drop version 3? | The units were wrong. |
| Which file did I actually attach? | Probably version 4. The conversation alone cannot confirm it. |
| Which file did we choose for the slides? | A simplified plot. No filename was given. |

A useful regression test removes the 10:12 message and runs the questions again. An answer that still confidently names version 4 has invented a missing link.

---

[Back to the profile](https://github.com/Taxueovo)　·　[Next · When Should an Autonomous Agent Act?](autonomy.md)
