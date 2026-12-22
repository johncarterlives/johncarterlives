# johncarterlives

![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white)
> Shipping with AI agents around the clock -- human hours for thinking, machine hours for doing.
>
> Stats auto-updated by [aidevops](https://aidevops.sh).

<!-- STATS-START -->
## Work with AI

| Metric | Yesterday | Prior 7 Days | Prior 28 Days | Prior 365 Days |
| --- | ---: | ---: | ---: | ---: |
| Screen time (Mac) | 4.2h | 95.5h | 370.9h | ~3900h* |
| Input activity (Mac) | unavailable | unavailable | unavailable | unavailable |
| Interactive human attention | 3.6h | 29.6h | 320.2h | 823.7h |
| Interactive AI generation | 8.0h | 62.1h | 391.2h | 1533.5h |
| Worker-classified human attention | 0.0h | 2.5h | 2.5h | 131.3h |
| Worker/headless AI generation | 4.6h | 23.1h | 63.7h | 396.8h |
| Additive observed work | 16.2h | 115.9h | 776.3h | 2,841.0h |
| Interactive sessions | 111 | 1,347 | 3,053 | 5,149 |
| Worker sessions | 62 | 433 | 1,324 | 11,554 |

_Screen time from screen-time-history:daily-observations; collection status: ok. *365-day estimate uses observed calendar coverage._

_Input activity from macos-input-activity (time from each keyboard, mouse or trackpad input until 5 idle minutes); collection status: unavailable (no-input-activity-samples)._

_Periods are completed local calendar days ending at midnight; today is excluded._

_Human attention is unioned wall-clock time, so overlapping sessions are not double-counted. AI generation is additive machine work across sessions; it is not wall-clock concurrency._

_AI session 365-day totals cover 258 days of local assistant session history (not extrapolated)._

_Assistant session sources: OpenCode, OpenCode 2._

## AI Model Usage (last 7 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5-5 | 12,003 | 194K | 5.6M | 1,405.0M | 85.7M | 94.2% | 331 | 42.7h |
| studio-glm-5.3-flash | 785 | 1.7M | 150K | 49.6M | 0 | 96.6% | 45 | 3.7h |
| claude-sonnet-5-5 | 690 | 168K | 373K | 8.6M | 5.1M | 61.7% | 601 | 2.4h |
| claude-opus-5-6 | 571 | 11K | 548K | 68.7M | 10.7M | 86.5% | 34 | 5.4h |
| claude-fable-5-2 | 286 | 1K | 242K | 20.1M | 5.6M | 78.0% | 67 | 4.2h |
| claude-sonnet-5-6 | 251 | 861 | 116K | 25.2M | 3.0M | 89.4% | 24 | 2.3h |
| deepseek-v4.1-flash | 156 | 256K | 18K | 1K | 0 | 0.4% | 156 | 0.8h |
| claude-haiku-5-5 | 150 | 600 | 35K | 0 | 138K | 0.0% | 150 | 0.2h |
| gpt-6-luna | 96 | 288 | 18K | 5.5M | 819K | 87.2% | 26 | 0.4h |
| gemini-4-argon | 79 | 333K | 21K | 0 | 0 | 0.0% | 79 | 0.2h |
| kimi-k3.1-pro | 12 | 146K | 164 | 0 | 12K | 0.0% | 12 | 0.0h |
| openai/gpt-6.1-sol | 9 | 27 | 2K | 0 | 28K | 0.0% | 9 | 0.0h |
| kimi-k3.2-flash | 2 | 197 | 172 | 2K | 2K | 53.3% | 1 | 0.0h |
| minimax-m4 | 1 | 13K | 4 | 128 | 0 | 1.0% | 1 | 0.0h |
| **Total** | **15,091** | **2.8M** | **7.1M** | **1,583.1M** | **111.3M** | **93.3%** | **1,531** | **62.4h** |

_1,704.6M total tokens processed. 93.3% cache hit rate._

## AI Model Usage (last 30 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5-5 | 48,479 | 312K | 19.5M | 6,420.8M | 387.9M | 94.3% | 1,343 | 264.4h |
| studio-glm-5.3-flash | 7,767 | 12.7M | 1.0M | 774.4M | 0 | 98.4% | 181 | 15.2h |
| claude-fable-5-2 | 3,283 | 7K | 2.3M | 525.4M | 37.7M | 93.3% | 97 | 124.6h |
| claude-sonnet-5-5 | 3,142 | 239K | 1.7M | 140.5M | 19.4M | 87.7% | 1,589 | 11.4h |
| gpt-6.2-astra-fast | 1,326 | 27.3M | 372K | 171.1M | 0 | 86.2% | 5 | 6.2h |
| gpt-6-luna | 1,017 | 19.5M | 1.1M | 38.1M | 819K | 65.2% | 138 | 9.1h |
| claude-opus-5-6 | 571 | 11K | 548K | 68.7M | 10.7M | 86.5% | 34 | 5.4h |
| gpt-6.1-sol | 286 | 393K | 19K | 3.4M | 0 | 89.8% | 237 | 0.4h |
| deepseek-v4.1-flash | 269 | 838K | 73K | 2.7M | 0 | 76.6% | 218 | 1.5h |
| kimi-k3.1-pro | 253 | 2.0M | 81K | 32.2M | 12K | 93.9% | 29 | 4.5h |
| claude-sonnet-5-6 | 251 | 861 | 116K | 25.2M | 3.0M | 89.4% | 24 | 2.3h |
| gemini-4-argon | 173 | 717K | 33K | 0 | 0 | 0.0% | 173 | 0.5h |
| claude-haiku-5-5 | 162 | 648 | 53K | 0 | 302K | 0.0% | 162 | 0.3h |
| gpt-6.2-sol-fast | 106 | 2.4M | 30K | 13.6M | 0 | 84.7% | 2 | 0.3h |
| qwen4-max | 94 | 652 | 91K | 12.0M | 444K | 96.4% | 4 | 0.4h |
| gpt-6.2-sol | 88 | 1.8M | 36K | 10.7M | 0 | 85.1% | 3 | 1.0h |
| openai/gpt-6.1-sol | 25 | 75 | 8K | 0 | 122K | 0.0% | 25 | 0.1h |
| big-pickle | 16 | 76K | 3K | 595K | 0 | 88.6% | 1 | 0.1h |
| gpt-6-sol | 3 | 8K | 20 | 0 | 0 | 0.0% | 3 | 0.0h |
| claude-haiku-4-5 | 2 | 3K | 1K | 0 | 30K | 0.0% | 2 | 0.0h |
| gpt-5.5 | 2 | 0 | 0 | 0 | 0 | 0.0% | 2 | 0.0h |
| gpt-6-astra | 2 | 8K | 21 | 0 | 0 | 0.0% | 2 | 0.0h |
| gpt-6.2-astra | 2 | 38K | 415 | 0 | 0 | 0.0% | 1 | 0.0h |
| kimi-k3.2-flash | 2 | 197 | 172 | 2K | 2K | 53.3% | 1 | 0.0h |
| gpt-5.6-sol | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-6.1-sol-fast | 1 | 28K | 479 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-6.1-terra | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| minimax-m4 | 1 | 13K | 4 | 128 | 0 | 1.0% | 1 | 0.0h |
| **Total** | **67,325** | **68.7M** | **27.3M** | **8,240.2M** | **460.6M** | **94%** | **4,179** | **447.9h** |

_8,796.9M total tokens processed. 94% cache hit rate._

## AI Model Usage (all time)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5-5 | 90,873 | 402K | 37.0M | 12,957.6M | 714.6M | 94.8% | 2,154 | 499.7h |
| gpt-5.6-sol | 54,087 | 245.8M | 12.5M | 7,425.8M | 0 | 96.8% | 520 | 440.4h |
| gpt-6.1-sol | 38,695 | 220.9M | 8.1M | 4,031.8M | 0 | 94.8% | 2,399 | 216.8h |
| gpt-6.1-sol-fast | 24,246 | 84.2M | 6.9M | 3,587.5M | 0 | 97.7% | 99 | 195.2h |
| gpt-5.6-terra | 16,886 | 284.7M | 3.0M | 1,283.6M | 0 | 81.8% | 1,615 | 58.0h |
| gpt-6-luna | 14,656 | 329.2M | 5.1M | 1,000.6M | 819K | 75.2% | 4,395 | 59.5h |
| gpt-6-astra | 12,815 | 62.3M | 3.8M | 2,130.0M | 0 | 97.2% | 399 | 128.9h |
| studio-glm-5.3-flash | 8,681 | 15.1M | 1.1M | 827.4M | 0 | 98.2% | 211 | 16.6h |
| gpt-5.5 | 7,078 | 45.3M | 2.0M | 717.6M | 0 | 94.1% | 129 | 33.4h |
| claude-sonnet-5-5 | 5,068 | 259K | 3.2M | 261.4M | 45.5M | 85.1% | 2,293 | 26.5h |
| claude-fable-5-2 | 4,104 | 9K | 2.9M | 659.1M | 48.2M | 93.2% | 106 | 135.0h |
| gpt-6-sol | 2,982 | 26.8M | 437K | 233.2M | 0 | 89.7% | 328 | 14.7h |
| gpt-5.6-luna | 2,180 | 46.4M | 530K | 186.8M | 0 | 80.1% | 471 | 31.8h |
| gpt-6.2-astra-fast | 1,326 | 27.3M | 372K | 171.1M | 0 | 86.2% | 5 | 6.2h |
| claude-opus-5-6 | 571 | 11K | 548K | 68.7M | 10.7M | 86.5% | 34 | 5.4h |
| claude-haiku-5-5 | 467 | 1K | 986K | 5.6M | 19.7M | 22.4% | 385 | 3.6h |
| deepseek-v4.1-flash | 269 | 838K | 73K | 2.7M | 0 | 76.6% | 218 | 1.5h |
| kimi-k3.1-pro | 253 | 2.0M | 81K | 32.2M | 12K | 93.9% | 29 | 4.5h |
| claude-sonnet-5-6 | 251 | 861 | 116K | 25.2M | 3.0M | 89.4% | 24 | 2.3h |
| gemini-4-argon | 173 | 717K | 33K | 0 | 0 | 0.0% | 173 | 0.5h |
| gpt-6.2-sol-fast | 159 | 3.5M | 56K | 21.1M | 0 | 85.6% | 3 | 0.7h |
| qwen4-max | 94 | 652 | 91K | 12.0M | 444K | 96.4% | 4 | 0.4h |
| gpt-6.2-sol | 88 | 1.8M | 36K | 10.7M | 0 | 85.1% | 3 | 1.0h |
| gemma4:26b-mlx | 82 | 4.1M | 26K | 0 | 0 | 0.0% | 5 | 1.1h |
| muse-spark-1.3-contributor-free | 63 | 906K | 23K | 7.6M | 0 | 89.4% | 3 | 0.2h |
| big-pickle | 60 | 334K | 18K | 3.6M | 0 | 91.7% | 4 | 0.3h |
| openai/gpt-6.1-sol | 25 | 75 | 8K | 0 | 122K | 0.0% | 25 | 0.1h |
| qwen3.8-flash | 22 | 87K | 2K | 1.3M | 0 | 93.9% | 1 | 0.1h |
| gemma4-agent | 17 | 314K | 4K | 0 | 0 | 0.0% | 2 | 0.1h |
| gpt-6-sol-fast | 9 | 206K | 4K | 1.6M | 0 | 88.8% | 1 | 0.0h |
| Qwen3.8-27B-oQ6e-mtp:qwen38-q6-stable | 7 | 63K | 1K | 249K | 0 | 79.7% | 1 | 0.3h |
| claude-sonnet-4-6 | 6 | 18 | 9K | 29K | 66K | 30.9% | 6 | 0.1h |
| gemma4-agent-mlx:latest | 6 | 170K | 3K | 0 | 0 | 0.0% | 2 | 0.1h |
| claude-haiku-4-5 | 2 | 3K | 1K | 0 | 30K | 0.0% | 2 | 0.0h |
| gpt-6.2-astra | 2 | 38K | 415 | 0 | 0 | 0.0% | 1 | 0.0h |
| kimi-k3.2-flash | 2 | 197 | 172 | 2K | 2K | 53.3% | 1 | 0.0h |
| gpt-6.1-terra | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| minimax-m4 | 1 | 13K | 4 | 128 | 0 | 1.0% | 1 | 0.0h |
| mtplx-qwen38-27b-optimized-quality | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| nemotron-3.5-lightning-30b-a3b | 1 | 49K | 107 | 0 | 0 | 0.0% | 1 | 0.0h |
| qwen/qwen3.8-flash | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| **Total** | **286,310** | **1,404.5M** | **89.6M** | **35,667.5M** | **843.4M** | **94.1%** | **15,559** | **1,885.0h** |

_38,005.2M total tokens processed. 94.1% cache hit rate._

## AI Harness Usage

| Harness | Requests (30d) | Tokens (30d) | Requests (all time) | Tokens (all time) | Sessions (all time) |
| --- | ---: | ---: | ---: | ---: | ---: |
| OpenCode | 12,908 | 1,348.8M | 213,328 | 27,555.3M | 12,785 |
| OpenCode 2 | 54,417 | 7,448.1M | 72,982 | 10,449.8M | 2,774 |
| **Total** | **67,325** | **8,796.9M** | **286,310** | **38,005.2M** | **15,559** |

_Counts combine local harness logs across installed coding assistants (OpenCode, OpenCode 2, Antigravity, agy, Claude Code, Codex, Amp, Hermes, Pi, Gemini CLI). Terminal multiplexers such as Herdr attribute usage to each underlying harness without double-counting._
<!-- STATS-END -->

<!-- CONTRIBUTIONS-START -->
## Contributions

- **[aidevops](https://github.com/marcusquinn/aidevops)** -- Vibe-Coding is easy. DevOps is hard. OpenCode & Git token-efficient AI agent automation for your app, business, and personal development. Opinionated tools, services, CLI & API stack for speed, security, and 24/7 results. Open-source first. SOTA everything. Try on your repos for money-making magic.
- **[buzz-app](https://github.com/block/buzz-app)** -- A new desktop/web app experience for buzz
- **[opendesk](https://github.com/useopendesk/opendesk)** -- The open-source support inbox + live chat and inbox collaboration for teams
- **[playwriter](https://github.com/remorses/playwriter)** -- Chrome extension & CLI to let agents control your browser. Runs Playwright snippets in a stateful sandbox. Available as CLI or MCP
- **[warmbly](https://github.com/warmbly/warmbly)** -- The largest open-source B2B cold outreach and email warmup service.
<!-- CONTRIBUTIONS-END -->

## Connect

[![GitHub](https://img.shields.io/badge/-Follow-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/johncarterlives)
---

<!-- UPDATED-START -->
_Stats auto-updated 2026-12-22 17:07 UTC by [aidevops](https://aidevops.sh) pulse._
<!-- UPDATED-END -->

<!-- TOTAL-CONTRIBUTIONS-START -->
<div align="center">
  <a href="https://commit-history.com/johncarterlives?metric=total" target="_blank" rel="noopener noreferrer">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/contributions/total-dark.svg" />
      <img alt="johncarterlives's cumulative total GitHub contributions" src="assets/contributions/total-light.svg" width="960" />
    </picture>
  </a>
</div>

[Verify on commit-history.com](https://commit-history.com/johncarterlives?metric=total) · [Chart data](assets/contributions/total.json)

Includes commits, issues, pull requests, reviews, repositories, and restricted contributions. Refreshed daily through the prior UTC day; commit-history.com may use a different refresh cutoff. GitHub controls link navigation—Ctrl/Cmd-click opens verification in a new tab.
<!-- TOTAL-CONTRIBUTIONS-END -->
