![Ismail Assoualma · AI tools and experiments · Morocco](./field.svg)

[My portfolio](https://smailsw.github.io/) &nbsp; · &nbsp; [Explore the benchmarks](https://smailsw.github.io/#experiment) &nbsp; · &nbsp; [Watch RawBench](https://www.youtube.com/@rawbench)

I’m Ismail, a full-stack developer in Morocco. **I build software with AI, and I build tools for the agents I work with.**

A lot of my projects start with a question that comes up while I’m building something else. Why did that request use so many tokens? Can two coding agents work on the same repo without overwriting each other? I like to turn those questions into small experiments, then share the code and the results.

### How I work with AI

[![How a project moves from research to tested code and reusable tools](./workflow.svg)](https://smailsw.github.io/#workflow)

I use AI to challenge an idea before I invest in it. I compare options, ask for evidence against my favorite and decide what would change my mind.

When the architecture is new to me, I ask for a guided tour of **one real request**, from click to database. Once I can explain it myself, I have a frontier model plan the work in phases. Other models take on the implementation. I check the result of each phase against a test.

Before writing new code, I look for a feature I can reuse. If I catch agents repeating the same steps, I turn those steps into a shared script.

### [SlimAgent](https://github.com/smailsw/slimagent) · Why pay a model to copy data?

If a model picks two records out of a hundred, it can reply with `2` and `4`. SlimAgent packs the input and lets Python look up the original records.

[![60 trials per format. Minified JSON used 96,071 billed tokens with 56 exact matches. SlimAgent used 57,594 with 57 exact matches.](./tokens.svg)](https://smailsw.github.io/#experiment)

Across five synthetic tasks, SlimAgent used **40% fewer billed tokens** overall. On log triage, Gemini Flash Lite missed records in all three runs with both formats.

[Try it offline](https://github.com/smailsw/slimagent/blob/main/examples/quickstart.py) · [Compare tasks](https://smailsw.github.io/#experiment) · [Read the methodology](https://github.com/smailsw/slimagent/blob/main/METHODOLOGY.md#5-end-to-end-validation)

### [RawBench](https://www.youtube.com/@rawbench) · AI tools in practice

On my YouTube channel, I test how AI tools behave on real development tasks. I show the setup, what went wrong and what I’d do differently next time.

- **Coding with agents** · [How I keep parallel agents from overwriting each other’s work](https://www.youtube.com/watch?v=a6RB6Fmw9wI)
- **Benchmarks** · [Why a 3× gap in token use disappeared when I repeated the test](https://www.youtube.com/watch?v=-xjdjWtSGOY)
- **Local models** · [Why Claude Code only saw 4K tokens](https://www.youtube.com/watch?v=FmIE9HJAS7g) · [Claude Ollama Doctor](https://github.com/RawBench/claude-ollama-doctor)
- **Agent access** · [What OpenClaw can reach on your machine](https://www.youtube.com/watch?v=_aauar91em0) · [OpenClaw Local Shield](https://github.com/RawBench/openclaw-local-shield)
