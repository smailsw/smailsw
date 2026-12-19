![Ismail Assoualma · AI tools and experiments · Morocco](./field.svg)

[Explore my experiments](https://smailsw.github.io/) &nbsp; · &nbsp; [Watch RawBench](https://www.youtube.com/@rawbench) &nbsp; · &nbsp; [Try SlimAgent](https://github.com/smailsw/slimagent/blob/main/examples/quickstart.py)

I’m a full-stack developer in Morocco. When I build an AI tool, I start with one question.

> **What does the model need to decide, and what can I leave to code?**

### [SlimAgent](https://github.com/smailsw/slimagent) · Why pay a model to copy data?

If an agent picks two records out of a hundred, it can send back `2` and `4`. My Python library gives each record a short ID, packs the input and restores the originals from the reply.

[![60 trials per format. Minified JSON used 96,071 billed tokens with 56 exact matches. SlimAgent used 57,594 with 57 exact matches.](./tokens.svg)](https://smailsw.github.io/#experiment)

**40% fewer billed tokens overall** on five synthetic filtering tasks. The averages hide a failure worth seeing. On log triage, Gemini Flash Lite missed records in all three runs with both formats.

[Compare models and tasks](https://smailsw.github.io/#experiment) · [Check the methodology](https://github.com/smailsw/slimagent/blob/main/METHODOLOGY.md#5-end-to-end-validation)

### What I test at [RawBench](https://www.youtube.com/@rawbench)

| Question | Experiment | Tool |
| --- | --- | --- |
| Can my local agent read my whole home folder? | [OpenClaw with Ollama](https://www.youtube.com/watch?v=_aauar91em0) | [OpenClaw Local Shield](https://github.com/RawBench/openclaw-local-shield) |
| Why does Claude Code only see 4K tokens? | [Testing context limits](https://www.youtube.com/watch?v=FmIE9HJAS7g) | [Claude Ollama Doctor](https://github.com/RawBench/claude-ollama-doctor) |

My favorite result came from [testing MCP four times](https://www.youtube.com/watch?v=-xjdjWtSGOY). One run showed a 3× gap in token use. The gap disappeared when I repeated the experiment.

### How I work with AI

**Research** → I ask an agent to find evidence against my idea, save the exact passages and suggest the cheapest test that could change my mind.

**Code** → When an agent proposes a bug fix, I want a test that fails before the change and passes after it.
