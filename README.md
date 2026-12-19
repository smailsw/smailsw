![Ismail Assoualma · AI tools and experiments · Morocco](./field.svg)

[Weigh the options](https://smailsw.github.io/#workflow) &nbsp; · &nbsp; [Explore the benchmarks](https://smailsw.github.io/#experiment) &nbsp; · &nbsp; [Watch RawBench](https://www.youtube.com/@rawbench)

I’m a full-stack developer in Morocco. **My first question on a new project is “What have I already built?”** I reuse features across projects. When agents keep solving the same problem, I turn the solution into a shared script they can call.

### How I work with AI

[![I weigh trade-offs, learn the architecture, plan in phases, test each phase and share tools across projects.](./workflow.svg)](https://smailsw.github.io/#workflow)

**Which idea is worth building?** I compare demand, effort and how much I can reuse. When one matters more, I give it more weight. Then I ask an agent to find evidence that could overturn my pick. [Change the weights yourself →](https://smailsw.github.io/#workflow)

**What do I need to learn?** For unfamiliar architecture, I give AI one task. *Trace this click to the database and back. Show me only the files I need to change and where things could break.*

**Who does what?** I ask a frontier model for a detailed plan, with a test for each phase. Other models implement one phase at a time. For a bug fix, I want to see the same test fail before the change and pass afterward.

### [SlimAgent](https://github.com/smailsw/slimagent) · Why pay a model to copy data?

If a model picks two records out of a hundred, it can reply with `2` and `4`. SlimAgent packs the input and lets Python look up the original records.

[![60 trials per format. Minified JSON used 96,071 billed tokens with 56 exact matches. SlimAgent used 57,594 with 57 exact matches.](./tokens.svg)](https://smailsw.github.io/#experiment)

Across five synthetic tasks, SlimAgent used **40% fewer billed tokens** overall. On log triage, Gemini Flash Lite missed records in all three runs with both formats.

[Try it offline](https://github.com/smailsw/slimagent/blob/main/examples/quickstart.py) · [Compare tasks](https://smailsw.github.io/#experiment) · [Read the methodology](https://github.com/smailsw/slimagent/blob/main/METHODOLOGY.md#5-end-to-end-validation)

### [RawBench](https://www.youtube.com/@rawbench) · The 3× gap that disappeared

In one run, Claude Code used a third as many tokens to read the same docs. [I ran the experiment four times](https://www.youtube.com/watch?v=-xjdjWtSGOY). The averages came out to 71.8k, 72.2k and 79.5k tokens across the three methods.

Two other experiments turned into tools.

- [Can my local agent read my whole home folder?](https://www.youtube.com/watch?v=_aauar91em0) → [OpenClaw Local Shield](https://github.com/RawBench/openclaw-local-shield)
- [Why does Claude Code only see 4K tokens?](https://www.youtube.com/watch?v=FmIE9HJAS7g) → [Claude Ollama Doctor](https://github.com/RawBench/claude-ollama-doctor)
