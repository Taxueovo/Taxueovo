[Taxueovo](https://github.com/Taxueovo)　/　Selected Agent Systems　/　**Private project**

# Hsin

Hsin is a companion agent that lives on a desktop. It can recall earlier conversations, speak in a locally fine-tuned voice, and use tools through the Model Context Protocol (MCP).

One question shapes the design. **If a companion remembers what I asked for yesterday, can it also tell when I no longer need it?**

## The reminder that never rang

A 30-second design sketch with fictional dialogue. The source code, voice recordings, and conversation history stay private.

<p align="center">
  <img src=".github/assets/hsin-sequence.svg" width="680" alt="A fictional exchange. A reminder to send the figures is cancelled after the user sends them early. At nine, Hsin stays quiet." />
</p>

<details>
<summary>Read the exchange</summary>

**Thursday, 20:10**<br>**You**　Remind me to send the figures tomorrow at nine.<br>**Hsin**　Nine in the morning?

**Thursday, 20:11**<br>**You**　Yes. I'll send them myself.<br>**Hsin**　Got it. Just a reminder.

**Friday, 08:42**<br>**You**　I sent the plots early. Cancel the reminder.<br>**Hsin**　Done. How did the last one turn out?

**Friday, 09:00**<br>The reminder is no longer active. No notification appears.

</details>

Hsin needs to connect *plots* with *figures* and find the right request. Even perfect recall can lead to a bad reminder if the notification service never sees the cancellation.

## Inside Hsin

<p align="center">
  <img src=".github/assets/hsin-architecture.svg" width="680" alt="Conceptual architecture. The desktop host connects conversation and voice to episodic memory and MCP tools. Regression checks guard changes to the host." />
</p>

**Memory.** SQLite FTS5 handles literal matches such as a filename. BGE embeddings help connect related phrases. The useful unit is an episode with enough surrounding context to interpret a correction.

**Voice.** SenseVoice runs through ONNX for speech recognition. A locally fine-tuned Qwen3-TTS model gives Hsin a consistent speaking voice.

**Tools.** A resident host connects MCP tools to the conversation. Desktop capabilities include WinRT optical character recognition and browser interaction through Playwright.

**Recovery.** Regression checks gate automated repairs. A fix that restores one action can still change how the companion behaves in the next conversation.

## Engineering notes

- [Designing Long-Term Memory for Companion Agents](notes/memory.md) explores which details should survive a correction.
- [When Should an Autonomous Agent Act?](notes/autonomy.md) follows a reminder from request to cancellation.

[Back to the profile](https://github.com/Taxueovo)　·　[Email](mailto:shentongyuan02@gmail.com)
