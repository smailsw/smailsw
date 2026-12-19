## Hi, I’m Ismail 👋

I’m a full-stack developer in Morocco. I build tools for AI agents. My starting question is always the same.

> **What does the model need to decide, and what can I leave to code?**

### [SlimAgent](https://github.com/smailsw/slimagent) · Give the model less to copy

If an agent picks two records out of a hundred, why pay it to type them back? I built a Python library that gives each record a short ID. The model can reply with `2` and `4`. Python looks up the originals, UUIDs and all.

Across five synthetic filtering tasks on four Gemini and OpenAI models, SlimAgent used **39–41% fewer billed tokens** than minified JSON. I checked every answer against the expected records. On one log task, the smallest model still missed 3 of 18 matches.

[Try it offline](https://github.com/smailsw/slimagent/blob/main/examples/quickstart.py) · [Inspect the benchmark](https://github.com/smailsw/slimagent/blob/main/METHODOLOGY.md#5-end-to-end-validation)

### [OpenClaw Local Shield](https://github.com/RawBench/openclaw-local-shield) · Check what a local agent can reach

A local agent can still have access to your entire home directory. For [RawBench](https://github.com/RawBench), I built a Python tool that checks Docker setups for OpenClaw and Ollama. It flags broad folder mounts, exposed ports and access to the Docker socket.

### How I use AI

When I’m exploring a product idea, I ask an agent to find evidence **against** it and save the exact passages so I can check the sources. When an agent proposes a bug fix, I want a test that fails before the change and passes after it.
