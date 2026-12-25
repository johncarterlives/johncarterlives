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
| Screen time (Mac) | 16.5h | 71.4h | 383.9h | ~3907h* |
| Input activity (Mac) | unavailable | unavailable | unavailable | unavailable |
| Interactive human attention | 5.3h | 28.7h | 321.2h | 833.4h |
| Interactive AI generation | 20.1h | 75.8h | 374.0h | 1567.2h |
| Worker-classified human attention | 0.8h | 2.2h | 4.6h | 133.4h |
| Worker/headless AI generation | 30.8h | 58.5h | 103.7h | 439.8h |
| Additive observed work | 56.3h | 163.6h | 800.6h | 2,927.9h |
| Interactive sessions | 2,678 | 4,115 | 6,347 | 8,497 |
| Worker sessions | 97 | 504 | 1,428 | 11,745 |

_Screen time from screen-time-history:daily-observations; collection status: ok. *365-day estimate uses observed calendar coverage._

_Input activity from macos-input-activity (time from each keyboard, mouse or trackpad input until 5 idle minutes); collection status: unavailable (no-input-activity-samples)._

_Periods are completed local calendar days ending at midnight; today is excluded._

_Human attention is unioned wall-clock time, so overlapping sessions are not double-counted. AI generation is additive machine work across sessions; it is not wall-clock concurrency._

_AI session 365-day totals cover 260 days of local assistant session history (not extrapolated)._

_Assistant session sources: OpenCode, OpenCode 2._

## AI Model Usage (last 7 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5-6 | 10,228 | 51K | 10.4M | 1,381.8M | 149.0M | 90.3% | 210 | 83.4h |
| claude-opus-5-5 | 8,836 | 44K | 4.3M | 1,088.4M | 54.4M | 95.2% | 200 | 32.6h |
| claude-sonnet-5-6 | 5,552 | 19K | 1.4M | 205.9M | 20.6M | 90.9% | 3,836 | 12.0h |
| claude-sonnet-5-5 | 776 | 243K | 465K | 9.5M | 6.2M | 59.5% | 678 | 3.1h |
| claude-fable-5-2 | 678 | 2K | 543K | 66.2M | 10.6M | 86.1% | 84 | 8.3h |
| studio-glm-5.3-flash | 635 | 1.4M | 115K | 34.1M | 0 | 96.0% | 37 | 2.6h |
| kimi-k3.2-flash | 251 | 31K | 129K | 7.9M | 730K | 91.2% | 74 | 0.9h |
| gpt-6-luna | 96 | 288 | 18K | 5.5M | 819K | 87.2% | 26 | 0.4h |
| gemini-4-argon | 93 | 402K | 27K | 3K | 0 | 0.9% | 93 | 0.3h |
| kimi-k3.1-pro | 87 | 356K | 20K | 4.0M | 208K | 87.7% | 19 | 0.3h |
| claude-haiku-5-5 | 18 | 72 | 2K | 0 | 20K | 0.0% | 18 | 0.0h |
| deepseek-v4.1-flash | 5 | 66K | 15 | 0 | 0 | 0.0% | 5 | 0.0h |
| minimax-m4 | 1 | 13K | 4 | 128 | 0 | 1.0% | 1 | 0.0h |
| **Total** | **27,256** | **2.6M** | **17.5M** | **2,803.7M** | **242.8M** | **91.9%** | **5,273** | **143.8h** |

_3,066.8M total tokens processed. 91.9% cache hit rate._

## AI Model Usage (last 30 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5-5 | 44,799 | 309K | 18.3M | 5,800.6M | 363.3M | 94.1% | 1,269 | 248.1h |
| claude-opus-5-6 | 10,228 | 51K | 10.4M | 1,381.8M | 149.0M | 90.3% | 210 | 83.4h |
| studio-glm-5.3-flash | 7,520 | 12.7M | 1.0M | 773.9M | 0 | 98.4% | 160 | 15.1h |
| claude-sonnet-5-6 | 5,552 | 19K | 1.4M | 205.9M | 20.6M | 90.9% | 3,836 | 12.0h |
| claude-sonnet-5-5 | 3,118 | 325K | 1.8M | 127.9M | 19.4M | 86.6% | 1,710 | 11.7h |
| claude-fable-5-2 | 1,731 | 4K | 1.2M | 225.2M | 29.9M | 88.3% | 143 | 115.1h |
| gpt-6.2-astra-fast | 1,326 | 27.3M | 372K | 171.1M | 0 | 86.2% | 5 | 6.2h |
| gpt-6-luna | 836 | 14.4M | 818K | 35.1M | 819K | 69.8% | 117 | 6.8h |
| kimi-k3.1-pro | 328 | 2.2M | 102K | 36.3M | 208K | 93.6% | 36 | 4.8h |
| deepseek-v4.1-flash | 269 | 838K | 73K | 2.7M | 0 | 76.6% | 218 | 1.5h |
| kimi-k3.2-flash | 251 | 31K | 129K | 7.9M | 730K | 91.2% | 74 | 0.9h |
| gpt-6.1-sol | 234 | 208K | 11K | 0 | 0 | 0.0% | 234 | 0.2h |
| gemini-4-argon | 208 | 859K | 41K | 3K | 0 | 0.4% | 208 | 0.8h |
| claude-haiku-5-5 | 180 | 720 | 56K | 0 | 323K | 0.0% | 180 | 0.3h |
| gpt-6.2-sol-fast | 106 | 2.4M | 30K | 13.6M | 0 | 84.7% | 2 | 0.3h |
| qwen4-max | 94 | 652 | 91K | 12.0M | 444K | 96.4% | 4 | 0.4h |
| gpt-6.2-sol | 83 | 1.7M | 33K | 10.6M | 0 | 85.6% | 2 | 1.0h |
| openai/gpt-6.1-sol | 25 | 75 | 8K | 0 | 122K | 0.0% | 25 | 0.1h |
| big-pickle | 16 | 76K | 3K | 595K | 0 | 88.6% | 1 | 0.1h |
| claude-haiku-4-5 | 2 | 3K | 1K | 0 | 30K | 0.0% | 2 | 0.0h |
| gpt-5.5 | 2 | 0 | 0 | 0 | 0 | 0.0% | 2 | 0.0h |
| gpt-6-astra | 2 | 8K | 21 | 0 | 0 | 0.0% | 2 | 0.0h |
| gpt-6-sol | 2 | 0 | 0 | 0 | 0 | 0.0% | 2 | 0.0h |
| gpt-6.2-astra | 2 | 38K | 415 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-5.6-sol | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-6.1-sol-fast | 1 | 28K | 479 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-6.1-terra | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| minimax-m4 | 1 | 13K | 4 | 128 | 0 | 1.0% | 1 | 0.0h |
| **Total** | **76,918** | **63.8M** | **36.1M** | **8,805.8M** | **585.1M** | **93.1%** | **8,358** | **508.8h** |

_9,491.0M total tokens processed. 93.1% cache hit rate._

## AI Model Usage (all time)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5-5 | 92,267 | 410K | 37.7M | 13,146.0M | 721.5M | 94.8% | 2,176 | 507.8h |
| gpt-5.6-sol | 54,087 | 245.8M | 12.5M | 7,425.8M | 0 | 96.8% | 520 | 440.4h |
| gpt-6.1-sol | 38,695 | 220.9M | 8.1M | 4,031.8M | 0 | 94.8% | 2,399 | 216.8h |
| gpt-6.1-sol-fast | 24,246 | 84.2M | 6.9M | 3,587.5M | 0 | 97.7% | 99 | 195.2h |
| gpt-5.6-terra | 16,886 | 284.7M | 3.0M | 1,283.6M | 0 | 81.8% | 1,615 | 58.0h |
| gpt-6-luna | 14,656 | 329.2M | 5.1M | 1,000.6M | 819K | 75.2% | 4,395 | 59.5h |
| gpt-6-astra | 12,815 | 62.3M | 3.8M | 2,130.0M | 0 | 97.2% | 399 | 128.9h |
| claude-opus-5-6 | 10,228 | 51K | 10.4M | 1,381.8M | 149.0M | 90.3% | 210 | 83.4h |
| studio-glm-5.3-flash | 8,821 | 15.3M | 1.2M | 834.0M | 0 | 98.2% | 216 | 16.8h |
| gpt-5.5 | 7,078 | 45.3M | 2.0M | 717.6M | 0 | 94.1% | 129 | 33.4h |
| claude-sonnet-5-6 | 5,552 | 19K | 1.4M | 205.9M | 20.6M | 90.9% | 3,836 | 12.0h |
| claude-sonnet-5-5 | 5,260 | 346K | 3.3M | 262.9M | 47.3M | 84.7% | 2,472 | 27.3h |
| claude-fable-5-2 | 4,535 | 10K | 3.3M | 705.4M | 55.4M | 92.7% | 153 | 140.5h |
| gpt-6-sol | 2,982 | 26.8M | 437K | 233.2M | 0 | 89.7% | 328 | 14.7h |
| gpt-5.6-luna | 2,180 | 46.4M | 530K | 186.8M | 0 | 80.1% | 471 | 31.8h |
| gpt-6.2-astra-fast | 1,326 | 27.3M | 372K | 171.1M | 0 | 86.2% | 5 | 6.2h |
| claude-haiku-5-5 | 485 | 1K | 989K | 5.6M | 19.7M | 22.4% | 403 | 3.6h |
| kimi-k3.1-pro | 328 | 2.2M | 102K | 36.3M | 208K | 93.6% | 36 | 4.8h |
| deepseek-v4.1-flash | 269 | 838K | 73K | 2.7M | 0 | 76.6% | 218 | 1.5h |
| kimi-k3.2-flash | 251 | 31K | 129K | 7.9M | 730K | 91.2% | 74 | 0.9h |
| gemini-4-argon | 208 | 859K | 41K | 3K | 0 | 0.4% | 208 | 0.8h |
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
| **Total** | **303,802** | **1,405.2M** | **102.2M** | **37,416.1M** | **1,016.2M** | **93.9%** | **19,929** | **1,988.9h** |

_39,939.9M total tokens processed. 93.9% cache hit rate._

## AI Harness Usage

| Harness | Requests (30d) | Tokens (30d) | Requests (all time) | Tokens (all time) | Sessions (all time) |
| --- | ---: | ---: | ---: | ---: | ---: |
| OpenCode | 11,985 | 1,253.8M | 213,390 | 27,557.8M | 12,838 |
| OpenCode 2 | 64,933 | 8,237.1M | 90,412 | 12,382.0M | 7,091 |
| **Total** | **76,918** | **9,491.0M** | **303,802** | **39,939.9M** | **19,929** |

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
_Stats auto-updated 2026-12-25 02:00 UTC by [aidevops](https://aidevops.sh) pulse._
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
