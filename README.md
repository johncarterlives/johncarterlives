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
| Screen time (Mac) | 14.5h | 107.9h | 372.9h | ~3919h* |
| Input activity (Mac) | unavailable | unavailable | unavailable | unavailable |
| Interactive human attention | 2.3h | 33.5h | 320.5h | 820.1h |
| Interactive AI generation | 7.4h | 72.3h | 393.9h | 1525.5h |
| Worker-classified human attention | 0.0h | 2.5h | 2.5h | 131.2h |
| Worker/headless AI generation | 2.6h | 22.0h | 60.4h | 392.2h |
| Additive observed work | 12.3h | 128.8h | 776.0h | 2,825.0h |
| Interactive sessions | 235 | 1,837 | 2,982 | 5,045 |
| Worker sessions | 67 | 434 | 1,305 | 11,492 |

_Screen time from screen-time-history:daily-observations; collection status: ok. *365-day estimate uses observed calendar coverage._

_Input activity from macos-input-activity (time from each keyboard, mouse or trackpad input until 5 idle minutes); collection status: unavailable (no-input-activity-samples)._

_Periods are completed local calendar days ending at midnight; today is excluded._

_Human attention is unioned wall-clock time, so overlapping sessions are not double-counted. AI generation is additive machine work across sessions; it is not wall-clock concurrency._

_AI session 365-day totals cover 257 days of local assistant session history (not extrapolated)._

_Assistant session sources: OpenCode, OpenCode 2._

## AI Model Usage (last 7 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5-5 | 12,780 | 195K | 5.9M | 1,485.0M | 92.3M | 94.1% | 353 | 45.5h |
| studio-glm-5.3-flash | 822 | 1.8M | 156K | 51.1M | 0 | 96.5% | 46 | 3.8h |
| claude-sonnet-5-5 | 675 | 158K | 356K | 8.4M | 5.0M | 62.1% | 588 | 2.4h |
| claude-opus-5-6 | 338 | 4K | 337K | 41.7M | 6.3M | 86.7% | 16 | 3.6h |
| claude-fable-5-2 | 287 | 1K | 245K | 20.1M | 5.7M | 77.9% | 68 | 4.3h |
| claude-sonnet-5-6 | 223 | 556 | 104K | 23.9M | 2.6M | 90.1% | 20 | 1.9h |
| deepseek-v4.1-flash | 177 | 347K | 30K | 1.1M | 0 | 76.4% | 156 | 0.9h |
| claude-haiku-5-5 | 150 | 600 | 35K | 0 | 138K | 0.0% | 150 | 0.2h |
| gpt-6-luna | 96 | 288 | 18K | 5.5M | 819K | 87.2% | 26 | 0.4h |
| gemini-4-argon | 75 | 318K | 20K | 0 | 0 | 0.0% | 75 | 0.2h |
| kimi-k3.1-pro | 11 | 125K | 151 | 0 | 12K | 0.0% | 11 | 0.0h |
| openai/gpt-6.1-sol | 9 | 27 | 2K | 0 | 28K | 0.0% | 9 | 0.0h |
| minimax-m4 | 1 | 13K | 4 | 128 | 0 | 1.0% | 1 | 0.0h |
| **Total** | **15,644** | **3.0M** | **7.2M** | **1,637.3M** | **113.1M** | **93.4%** | **1,514** | **63.1h** |

_1,760.7M total tokens processed. 93.4% cache hit rate._

## AI Model Usage (last 30 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5-5 | 48,988 | 313K | 19.7M | 6,487.7M | 391.5M | 94.3% | 1,369 | 266.2h |
| studio-glm-5.3-flash | 7,767 | 12.7M | 1.0M | 774.4M | 0 | 98.4% | 181 | 15.2h |
| claude-fable-5-2 | 3,283 | 7K | 2.3M | 525.4M | 37.7M | 93.3% | 97 | 124.6h |
| claude-sonnet-5-5 | 3,125 | 229K | 1.7M | 140.3M | 19.2M | 87.8% | 1,575 | 11.3h |
| gpt-6.2-astra-fast | 1,326 | 27.3M | 372K | 171.1M | 0 | 86.2% | 5 | 6.2h |
| gpt-6-luna | 1,078 | 19.9M | 1.1M | 41.6M | 819K | 66.8% | 139 | 9.3h |
| claude-opus-5-6 | 338 | 4K | 337K | 41.7M | 6.3M | 86.7% | 16 | 3.6h |
| gpt-6.1-sol | 298 | 467K | 22K | 4.1M | 0 | 89.8% | 238 | 0.4h |
| deepseek-v4.1-flash | 269 | 838K | 73K | 2.7M | 0 | 76.6% | 218 | 1.5h |
| kimi-k3.1-pro | 252 | 2.0M | 81K | 32.2M | 12K | 94.0% | 28 | 4.5h |
| claude-sonnet-5-6 | 223 | 556 | 104K | 23.9M | 2.6M | 90.1% | 20 | 1.9h |
| gemini-4-argon | 169 | 702K | 32K | 0 | 0 | 0.0% | 169 | 0.5h |
| claude-haiku-5-5 | 162 | 648 | 53K | 0 | 302K | 0.0% | 162 | 0.3h |
| gpt-6.2-sol-fast | 159 | 3.5M | 56K | 21.1M | 0 | 85.6% | 3 | 0.7h |
| qwen4-max | 94 | 652 | 91K | 12.0M | 444K | 96.4% | 4 | 0.4h |
| gpt-6.2-sol | 88 | 1.8M | 36K | 10.7M | 0 | 85.1% | 3 | 1.0h |
| openai/gpt-6.1-sol | 25 | 75 | 8K | 0 | 122K | 0.0% | 25 | 0.1h |
| big-pickle | 16 | 76K | 3K | 595K | 0 | 88.6% | 1 | 0.1h |
| gpt-6-sol | 3 | 8K | 20 | 0 | 0 | 0.0% | 3 | 0.0h |
| claude-haiku-4-5 | 2 | 3K | 1K | 0 | 30K | 0.0% | 2 | 0.0h |
| gpt-5.5 | 2 | 0 | 0 | 0 | 0 | 0.0% | 2 | 0.0h |
| gpt-6-astra | 2 | 8K | 21 | 0 | 0 | 0.0% | 2 | 0.0h |
| gpt-6.2-astra | 2 | 38K | 415 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-5.6-sol | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-6.1-sol-fast | 1 | 28K | 479 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-6.1-terra | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| minimax-m4 | 1 | 13K | 4 | 128 | 0 | 1.0% | 1 | 0.0h |
| **Total** | **67,675** | **70.2M** | **27.3M** | **8,290.3M** | **459.2M** | **94%** | **4,166** | **447.9h** |

_8,847.1M total tokens processed. 94% cache hit rate._

## AI Model Usage (all time)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5-5 | 90,848 | 402K | 37.0M | 12,954.6M | 714.4M | 94.8% | 2,154 | 499.7h |
| gpt-5.6-sol | 54,087 | 245.8M | 12.5M | 7,425.8M | 0 | 96.8% | 520 | 440.4h |
| gpt-6.1-sol | 38,695 | 220.9M | 8.1M | 4,031.8M | 0 | 94.8% | 2,399 | 216.8h |
| gpt-6.1-sol-fast | 24,246 | 84.2M | 6.9M | 3,587.5M | 0 | 97.7% | 99 | 195.2h |
| gpt-5.6-terra | 16,886 | 284.7M | 3.0M | 1,283.6M | 0 | 81.8% | 1,615 | 58.0h |
| gpt-6-luna | 14,656 | 329.2M | 5.1M | 1,000.6M | 819K | 75.2% | 4,395 | 59.5h |
| gpt-6-astra | 12,815 | 62.3M | 3.8M | 2,130.0M | 0 | 97.2% | 399 | 128.9h |
| studio-glm-5.3-flash | 8,681 | 15.1M | 1.1M | 827.4M | 0 | 98.2% | 211 | 16.6h |
| gpt-5.5 | 7,078 | 45.3M | 2.0M | 717.6M | 0 | 94.1% | 129 | 33.4h |
| claude-sonnet-5-5 | 5,051 | 250K | 3.1M | 261.2M | 45.3M | 85.1% | 2,279 | 26.4h |
| claude-fable-5-2 | 4,104 | 9K | 2.9M | 659.1M | 48.2M | 93.2% | 106 | 135.0h |
| gpt-6-sol | 2,982 | 26.8M | 437K | 233.2M | 0 | 89.7% | 328 | 14.7h |
| gpt-5.6-luna | 2,180 | 46.4M | 530K | 186.8M | 0 | 80.1% | 471 | 31.8h |
| gpt-6.2-astra-fast | 1,326 | 27.3M | 372K | 171.1M | 0 | 86.2% | 5 | 6.2h |
| claude-haiku-5-5 | 467 | 1K | 986K | 5.6M | 19.7M | 22.4% | 385 | 3.6h |
| claude-opus-5-6 | 338 | 4K | 337K | 41.7M | 6.3M | 86.7% | 16 | 3.6h |
| deepseek-v4.1-flash | 269 | 838K | 73K | 2.7M | 0 | 76.6% | 218 | 1.5h |
| kimi-k3.1-pro | 252 | 2.0M | 81K | 32.2M | 12K | 94.0% | 28 | 4.5h |
| claude-sonnet-5-6 | 223 | 556 | 104K | 23.9M | 2.6M | 90.1% | 20 | 1.9h |
| gemini-4-argon | 169 | 702K | 32K | 0 | 0 | 0.0% | 169 | 0.5h |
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
| gpt-6.1-terra | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| minimax-m4 | 1 | 13K | 4 | 128 | 0 | 1.0% | 1 | 0.0h |
| mtplx-qwen38-27b-optimized-quality | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| nemotron-3.5-lightning-30b-a3b | 1 | 49K | 107 | 0 | 0 | 0.0% | 1 | 0.0h |
| qwen/qwen3.8-flash | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| **Total** | **286,000** | **1,404.5M** | **89.3M** | **35,636.1M** | **838.2M** | **94.1%** | **15,517** | **1,882.7h** |

_37,968.2M total tokens processed. 94.1% cache hit rate._

## AI Harness Usage

| Harness | Requests (30d) | Tokens (30d) | Requests (all time) | Tokens (all time) | Sessions (all time) |
| --- | ---: | ---: | ---: | ---: | ---: |
| OpenCode | 13,116 | 1,369.0M | 213,303 | 27,554.0M | 12,775 |
| OpenCode 2 | 54,559 | 7,478.0M | 72,697 | 10,414.2M | 2,742 |
| **Total** | **67,675** | **8,847.1M** | **286,000** | **37,968.2M** | **15,517** |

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
_Stats auto-updated 2026-12-22 06:00 UTC by [aidevops](https://aidevops.sh) pulse._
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
