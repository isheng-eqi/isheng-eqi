<p align="center">
  <img src="taiji.png" width="160" alt="Taiji" />
</p>

<h1 align="center">i晟 · isheng-eqi</h1>

<p align="center">
  <strong>AI-native engineer</strong><br>
  Reverse-engineering AI agents · Building tools for the agent ecosystem
</p>

<p align="center">
  <sub>I don't write code — I direct AI to produce it.</sub>
</p>

<p align="center">
  <a href="https://twitter.com/ishengeqi">Twitter</a> ·
  <a href="https://blog.csdn.net/2401_87426897">CSDN</a> ·
  <a href="mailto:ishengeqi@163.com">Email</a>
</p>

## Now

Currently building **DeepSeek Harness** plugins and writing about how agents actually work — mostly by taking them apart.

## Selected work

**Agent infrastructure**

- **[dsh-hermes-memory](https://github.com/isheng-eqi/dsh-hermes-memory)** — Hermes-style persistent memory for DeepSeek Harness: two bounded stores, frozen snapshots, and a background curator.
- **[dsh-educoder](https://github.com/isheng-eqi/dsh-educoder)** — EduCoder homework automation for DSH. Scans every unfinished assignment, then completes them; multiple-choice questions cost zero tokens.
- **[dsh-niulai-sound](https://github.com/isheng-eqi/dsh-niulai-sound)** — Approval sound effects for DeepSeek Harness.

**Skills & tools**

- **[media-crawler-easy](https://github.com/isheng-eqi/media-crawler-easy)** — Comment collection across seven Chinese social platforms, packaged as a Claude Code skill: scan a QR code, get an HTML report and CSV.
- **[gaokao-helper](https://github.com/isheng-eqi/gaokao-helper)** — College-application advisor for China's Gaokao: score and rank in, historical data and four-tier recommendations out.
- **[skill-builder-v3](https://github.com/isheng-eqi/skill-builder-v3)** — A self-evolving skill engine built on three layers and six primitives; it optimizes any skill, including itself.

**Reverse engineering**

- **[claude-code-reverse-engineering](https://github.com/isheng-eqi/claude-code-reverse-engineering)** — A binary-level teardown of Claude Code: PE analysis, VFS extraction, and 1,400+ remote feature flags.

## Open source

- **[hermes-agent](https://github.com/NousResearch/hermes-agent/commits?author=isheng-eqi)** — 10 authored commits · 1 co-authored · agent core, cron, gateway / voice
- **[pydantic-ai](https://github.com/pydantic/pydantic-ai/pulls?q=is%3Apr+author%3Aisheng-eqi+is%3Amerged)** — 4 merged PRs · tool and agent parameter validation
- **[Dify](https://github.com/langgenius/dify/pulls?q=is%3Apr+author%3Aisheng-eqi+is%3Amerged)** — 3 merged PRs · code execution, plugin daemon
- **[awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pulls?q=is%3Apr+author%3Aisheng-eqi+is%3Amerged)** — 3 merged PRs · plugin listings

<details>
<summary>All merged PRs</summary>

**hermes-agent**

- [#97167](https://github.com/NousResearch/hermes-agent/pull/97167) — fix(agent): tool-pair sanitizers (salvage #55845 + #78063 + #59434)
- [#60120](https://github.com/NousResearch/hermes-agent/pull/60120) — fix(interrupt/auth): prevent /stop swallow (incl. Bedrock) and empty-provider credential corruption
- [#83009](https://github.com/NousResearch/hermes-agent/pull/83009) — fix(process): reject non-positive wait timeouts (salvage #60004)
- [#121493](https://github.com/NousResearch/hermes-agent/pull/121493) — fix(streaming): back off between stream reconnects; retry Anthropic connection drops (my report #60029, co-authored)
- [#59524](https://github.com/NousResearch/hermes-agent/pull/59524) — fix(cron): durable run-claim prevents one-shot double-execution
- [#59447](https://github.com/NousResearch/hermes-agent/pull/59447) — fix(cron): reject past one-shot in update_job fallback + resume_job
- [#73517](https://github.com/NousResearch/hermes-agent/pull/73517) — fix(discord): voice correctness — callback wiring, warm-up clip fix, threading, drain, configurable timeouts

**pydantic-ai**

- [#6373](https://github.com/pydantic/pydantic-ai/pull/6373) — ConcurrencyLimit max_queued validation
- [#6375](https://github.com/pydantic/pydantic-ai/pull/6375) — Tool max_retries validation
- [#6377](https://github.com/pydantic/pydantic-ai/pull/6377) — ToolOutput max_retries validation
- [#6383](https://github.com/pydantic/pydantic-ai/pull/6383) — Agent tool_timeout validation

**Dify**

- [#38447](https://github.com/langgenius/dify/pull/38447) — drop redundant len(tag_ids)==0 check
- [#38448](https://github.com/langgenius/dify/pull/38448) — raise clear error on unsupported execute_code language
- [#767](https://github.com/langgenius/dify-plugin-daemon/pull/767) — dify-plugin-daemon: fallback to lowercase proxy env vars

**awesome-dsh-plugin**

- [#7036](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/7036) — dsh-educoder: EduCoder homework automation via the platform's own API
- [#1468](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/1468) — dsh-niulai-sound: approval sound effects
- [#1288](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/1288) — dsh-hermes-memory: memory plugin listing

</details>

## Writing

Essays on agent internals and LLM mechanics, in Chinese — [CSDN](https://blog.csdn.net/2401_87426897).

- [我花了半年才想明白，大多数 AI Agent 框架都在解决错误的问题](https://blog.csdn.net/2401_87426897/article/details/163040329)
- [我做了一个不能做任何事的工具，然后才看清了 LLM 到底是什么](https://blog.csdn.net/2401_87426897/article/details/162460230)
- [一切皆插件：DeepSeek Harness 核心机制与上手路径](https://blog.csdn.net/2401_87426897/article/details/163798092)
- [DeepSeek Harness 拆机报告：这台会改自己的 AI 机器](https://blog.csdn.net/2401_87426897/article/details/163744429)

---

<p align="center">
  <sub>From formlessness, form. Taiji yields two poles.</sub>
</p>
