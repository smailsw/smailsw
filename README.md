[![Ismail Assoualma · AI tools, local models and experiments · Morocco](./field.svg)](https://smailsw.github.io/)

<p align="center"><strong>If two agents do the same chore, the third gets a script.</strong></p>

[![How I work with AI. Weigh the trade-offs, trace one request, plan in phases, test each phase and reuse the tools.](./workflow.svg)](https://smailsw.github.io/#workflow)

<details>
<summary>Who plans, who codes, and what gets reused?</summary>

- **Before a build** · Give each priority a weight, then ask an agent to make the case against the front-runner.
- **New architecture** · Follow one click all the way to the database. Stop when I can explain the trip back.
- **Model handoff** · A frontier model plans the phases. Other models implement them. For a bug fix, the test has to fail first.
- **Repeat work** · Turn a reliable sequence of steps into a script any agent can run on the next project.

[Change the weights and see which idea wins →](https://smailsw.github.io/#workflow)

</details>

### [SlimAgent](https://github.com/smailsw/slimagent) · Why pay a model to copy rows?

The model sees a compact table and replies `[2, 4]`. Python already has the rows.

[![Minified JSON used 96,071 billed tokens with 56 of 60 exact matches. SlimAgent used 57,594 with 57 of 60.](./tokens.svg)](https://smailsw.github.io/#experiment)

**40% fewer billed tokens** across five synthetic tasks. [Compare models](https://smailsw.github.io/#experiment) · [Run it locally](https://github.com/smailsw/slimagent/blob/main/examples/quickstart.py)

<p align="center">
  <a href="https://www.youtube.com/@rawbench"><img src="./rawbench.svg" width="49%" alt="RawBench · Watch AI experiments on YouTube"></a>
  <a href="https://smailsw.github.io/#trajetmaroc"><img src="./trajetmaroc.svg" width="49%" alt="TrajetMaroc · Explore routes and fares in Morocco"></a>
</p>

<details>
<summary><strong>RawBench</strong> · What happens when you run the benchmark again?</summary>

A 3× difference in token use [disappeared over four runs](https://www.youtube.com/watch?v=-xjdjWtSGOY). That made a better episode than the original result.

- [Keeping parallel coding agents off the same branch](https://www.youtube.com/watch?v=a6RB6Fmw9wI)
- [Why Claude Code only saw 4K tokens with Ollama](https://www.youtube.com/watch?v=FmIE9HJAS7g) · [Diagnostic tool](https://github.com/RawBench/claude-ollama-doctor)
- [Three OpenClaw settings worth checking](https://www.youtube.com/watch?v=_aauar91em0) · [Local Shield](https://github.com/RawBench/openclaw-local-shield)

</details>

<details>
<summary><strong>TrajetMaroc</strong> · Six train tickets, one grand taxi, one missed flight</summary>

[Which fare changes when a friend misses the flight?](https://smailsw.github.io/#trajetmaroc) A scraper can get the price exactly right and still miss the two words that matter. *Per person* or *per journey*?

On [TrajetMaroc](https://www.trajetmaroc.ma/en), an agent collects public fares. Scripts clean the data and check the route, direction and fare unit before human review.

Google Search clicks rose from **788** (Nov 19–Dec 2) to **1,567** (Dec 3–16, 2026). [Outlook →](https://smailsw.github.io/#outlook)

</details>

<p align="center"><a href="https://smailsw.github.io/">Explore the interactive portfolio →</a></p>
