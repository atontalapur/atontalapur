# Advaith Tontalapur

CS student at UC Riverside, class of 2027. I build AI agents and the tooling around them: prompt-injection testing, sandboxed coding agents, self-hosted inference. I'm also writing a Sigma detection engine in Go and replacing its core while traffic runs through it.

Open to Summer 2027 internships and new-grad roles. [Portfolio](https://atontalapur.vercel.app) · [LinkedIn](https://www.linkedin.com/in/advaith-tontalapur/)

## Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://www.gitskins.com/api/section/heatmap?username=atontalapur&theme=github-dark&style=aura">
  <img alt="Contribution activity for atontalapur" width="100%" src="https://www.gitskins.com/api/section/heatmap?username=atontalapur&theme=zen&style=aura">
</picture>

## What I've built

### [page.ai](https://github.com/atontalapur/page.ai) · TypeScript

page.ai takes first response to production errors off the on-call engineer. PostHog catches the error, an orchestrator triages it and pages on-call, and a coding agent works on a fix in a sandbox with no network. The agent starts with the least access and moves up a tier when it runs out of steps, money or time. Team of four; I built the sandbox, the agent's CLI toolkits, the demo app and the evaluation.

- In a preregistered eval, the tier ladder fixed 51 of 54 dev bug runs and all 9 held-out bugs. All 189 runs on those two sets cost $1.47 in model calls.
- On staging, a 500 on the demo app became a triaged issue 3 seconds later.

### [signalman](https://github.com/atontalapur/signalman) · Go

A Sigma detection engine. Events come in over Kafka, get checked against the SigmaHQ rule corpus, and alerts land in ClickHouse. The hard part is the cutover: a compiled engine (v2) replaces the original evaluator while traffic is live, and it has to prove it matches before v1 retires.

- v2 is about 125x faster than v1 on the benchmark event (in process, M1 Pro) and evaluates without allocating.
- Across 1,236 rules and 30.6 million generated verdicts, v2's verdicts are identical to v1's.
- The offline equivalence gate passed with matching replay digests on every partition and 133.6 million clean differential fuzz comparisons.

### [wonderland-court](https://github.com/atontalapur/wonderland-court) · Python

Puts an AI agent on trial for prompt injection. An attacker model hides instructions in emails, web pages and tool output, a judge flags every leaked secret or forbidden action, and defense stacks are ranked on safety and helpfulness together. It then recommends a fix and replays the same attacks against it. Runs locally on Ollama and exports SARIF for GitHub code scanning. Team project from CutieHack 2026.

- With llama3.1 as the target, every undefended stack issued the $400 refund the attacker asked for, on turn 1.
- The recommended stack took attack success on the same 8 seeds from 75% to 0%. Helpfulness dropped from 34.4% to 25.0%, which is what the guard costs.

### [vllm-chat-app](https://github.com/atontalapur/vllm-chat-app) · Python

A self-hosted LLM chat stack in one compose file: vLLM on a GPU, a FastAPI layer for auth and logging, a Streamlit UI, and Prometheus with Grafana watching all of it. I ran it end to end on a rented RTX 3090 with Qwen2.5-7B-Instruct.

- Peak generation was about 200 tokens/s under load. Cold start, from container up to serving, took 3 min 16 s.
- Every metric the Grafana dashboard queries was checked against the live `/metrics` endpoint.

### [fireline](https://github.com/atontalapur/fireline) · Python, TypeScript

Merges NASA's MODIS (2000 on) and VIIRS (2012 on) fire hotspots into one monthly series, so the 26-year MODIS record keeps going after Terra and Aqua retire. Built for NASA Space Apps 2026. [Live app](https://fireline-871372777909.us-central1.run.app/)

- In the 2012 to 2019 overlap, raw VIIRS counts run 2.18x to 4.44x MODIS. The harmonized series lands at 1.06x to 1.18x.
- Against ESA's Sentinel-3 fire detections over the Pantanal (64 months), the Spearman rank correlation is 0.87.

Smaller things with live links: [Chitralay](https://chitralay.vercel.app), a photo storefront with Stripe checkout; [Unifolio](https://unifolio-live.vercel.app), which tailors a resume to a job description from a LinkedIn profile; [Deadlinr](https://deadlinr-three.vercel.app), a task manager for side projects; and [PlaySense](https://github.com/atontalapur/PlaySense), a Chrome extension that explains live ESPN games to new fans.

## What I'm building now

- Taking signalman's v2 cutover through the live-traffic gates, with v2 running in a shadow lane beside v1 and a differ classifying every disagreement.
- Turning vllm-chat-app into a fine-tuning loop: capture what the served model gets wrong, train an adapter on it, and promote the adapter only if a held-out eval says it's better.
