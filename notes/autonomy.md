[Taxueovo](https://github.com/Taxueovo)　/　Engineering Notes　/　02

# When Should an Autonomous Agent Act?

At 08:42, a user cancels a reminder for 09:00. At 08:43, the desktop goes to sleep. It wakes at 09:07 with an overdue notification in the queue.

Should the notification appear? A worker that trusts the old queue entry will interrupt the user. A worker that checks the current request can stay quiet.

## Give the request a narrow meaning

In the [Hsin design sketch](../HSIN.md), the request is “Remind me to send the figures.” There are two verbs in that sentence. The companion owns *remind*. The user owns *send*.

For a reminder service, a minimal record would include the intended recipient, the local time and time zone, the permitted action, and a revision number. A reschedule creates a new revision. A cancellation closes the request.

## Treat a queued job as a reason to check

Imagine the queue still contains a wake-up for revision 1. The stored request has since advanced to revision 2. A worker can decide what to do with the old job without consulting a language model.

```python
def eligible(job, reminder, now):
    return (
        job.reminder_id == reminder.id
        and job.revision == reminder.revision
        and reminder.state == "scheduled"
        and reminder.due_at <= now < reminder.expires_at
    )
```

This predicate filters stale work. Two workers could still read the same state at once. Before calling the notification service, one worker needs to claim the current revision atomically. A stable delivery key lets a service that supports deduplication recognize a retry after a crash.

There is a second race. A cancellation can arrive after the claim. The interface should distinguish a request that was cancelled from a notification already handed to the operating system. Promising silence after that handoff would be misleading.

## A small test worth keeping

Start with one reminder. Change a single event before the worker wakes.

| Event | Expected behavior |
| --- | --- |
| Nothing changes | Deliver one reminder within its time window. |
| The user moves it to 10:00 | Discard the 09:00 job and keep the new one. |
| The user cancels at 08:42 | Stay quiet, including after a restart. |
| The same job arrives twice | The second delivery attempt has the same key. |
| The user asks for a reminder to send a file | The file stays put. |

The quiet case needs an assertion of its own. A transcript that looks perfect can conceal a notification that should never have fired.

---

[Previous · Long-Term Memory](memory.md)　·　[Next · Verifiable Multi-Agent Workflows](verification.md)
