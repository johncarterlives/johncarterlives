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
| Screen time (Mac) | 7.4h | 78.9h | 374.6h | ~3890h* |
| Input activity (Mac) | unavailable | unavailable | unavailable | unavailable |
| Interactive human attention | 4.5h | 27.5h | 321.7h | 828.2h |
| Interactive AI generation | 13.6h | 64.6h | 383.5h | 1547.1h |
| Worker-classified human attention | 1.3h | 2.8h | 3.8h | 132.6h |
| Worker/headless AI generation | 12.1h | 31.3h | 74.9h | 408.9h |
| Additive observed work | 30.5h | 124.4h | 781.7h | 2,871.5h |
| Interactive sessions | 686 | 1,612 | 3,685 | 5,826 |
| Worker sessions | 98 | 476 | 1,390 | 11,651 |

_Screen time from screen-time-history:daily-observations; collection status: ok. *365-day estimate uses observed calendar coverage._

_Input activity from macos-input-activity (time from each keyboard, mouse or trackpad input until 5 idle minutes); collection status: unavailable (no-input-activity-samples)._

_Periods are completed local calendar days ending at midnight; today is excluded._

_Human attention is unioned wall-clock time, so overlapping sessions are not double-counted. AI generation is additive machine work across sessions; it is not wall-clock concurrency._

_AI session 365-day totals cover 259 days of local assistant session history (not extrapolated)._

_Assistant session sources: OpenCode, OpenCode 2._

## AI Model Usage (last 7 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5-5 | 10,153 | 84K | 4.8M | 1,207.9M | 68.7M | 94.6% | 265 | 35.6h |
| claude-opus-5-6 | 3,943 | 28K | 4.3M | 523.5M | 57.4M | 90.1% | 98 | 29.2h |
| claude-sonnet-5-6 | 2,582 | 8K | 786K | 133.2M | 12.4M | 91.5% | 1,452 | 7.3h |
| claude-sonnet-5-5 | 866 | 254K | 505K | 10.0M | 6.5M | 59.6% | 765 | 3.2h |
| studio-glm-5.3-flash | 657 | 1.5M | 124K | 37.1M | 0 | 95.9% | 42 | 3.2h |
| claude-fable-5-2 | 489 | 1K | 384K | 39.9M | 10.6M | 79.0% | 91 | 7.3h |
| kimi-k3.2-flash | 251 | 31K | 129K | 7.9M | 730K | 91.2% | 74 | 0.9h |
| gpt-6-luna | 96 | 288 | 18K | 5.5M | 819K | 87.2% | 26 | 0.4h |
| gemini-4-argon | 94 | 405K | 27K | 3K | 0 | 0.9% | 94 | 0.3h |
| claude-haiku-5-5 | 18 | 72 | 2K | 0 | 20K | 0.0% | 18 | 0.0h |
| kimi-k3.1-pro | 12 | 146K | 164 | 0 | 12K | 0.0% | 12 | 0.0h |
| openai/gpt-6.1-sol | 9 | 27 | 2K | 0 | 28K | 0.0% | 9 | 0.0h |
| deepseek-v4.1-flash | 6 | 161K | 125 | 0 | 0 | 0.0% | 6 | 0.0h |
| minimax-m4 | 1 | 13K | 4 | 128 | 0 | 1.0% | 1 | 0.0h |
| **Total** | **19,177** | **2.7M** | **11.1M** | **1,965.4M** | **157.4M** | **92.5%** | **2,945** | **87.4h** |

_2,136.7M total tokens processed. 92.5% cache hit rate._

## AI Model Usage (last 30 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5-5 | 45,233 | 307K | 18.2M | 5,887.7M | 368.9M | 94.1% | 1,300 | 249.8h |
| studio-glm-5.3-flash | 7,656 | 12.6M | 1.0M | 768.9M | 0 | 98.4% | 181 | 15.1h |
| claude-opus-5-6 | 3,943 | 28K | 4.3M | 523.5M | 57.4M | 90.1% | 98 | 29.2h |
| claude-sonnet-5-5 | 3,155 | 325K | 1.8M | 128.5M | 19.5M | 86.6% | 1,734 | 11.8h |
| claude-fable-5-2 | 2,651 | 6K | 1.8M | 403.8M | 35.8M | 91.8% | 121 | 122.9h |
| claude-sonnet-5-6 | 2,582 | 8K | 786K | 133.2M | 12.4M | 91.5% | 1,452 | 7.3h |
| gpt-6.2-astra-fast | 1,326 | 27.3M | 372K | 171.1M | 0 | 86.2% | 5 | 6.2h |
| gpt-6-luna | 893 | 16.7M | 1.0M | 35.1M | 819K | 66.7% | 123 | 8.0h |
| deepseek-v4.1-flash | 269 | 838K | 73K | 2.7M | 0 | 76.6% | 218 | 1.5h |
| kimi-k3.1-pro | 253 | 2.0M | 81K | 32.2M | 12K | 93.9% | 29 | 4.5h |
| kimi-k3.2-flash | 251 | 31K | 129K | 7.9M | 730K | 91.2% | 74 | 0.9h |
| gpt-6.1-sol | 234 | 208K | 11K | 0 | 0 | 0.0% | 234 | 0.2h |
| gemini-4-argon | 208 | 859K | 41K | 3K | 0 | 0.4% | 208 | 0.8h |
| claude-haiku-5-5 | 180 | 720 | 56K | 0 | 323K | 0.0% | 180 | 0.3h |
| gpt-6.2-sol-fast | 106 | 2.4M | 30K | 13.6M | 0 | 84.7% | 2 | 0.3h |
| qwen4-max | 94 | 652 | 91K | 12.0M | 444K | 96.4% | 4 | 0.4h |
| gpt-6.2-sol | 88 | 1.8M | 36K | 10.7M | 0 | 85.1% | 3 | 1.0h |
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
| **Total** | **69,177** | **65.9M** | **30.0M** | **8,132.1M** | **496.7M** | **93.5%** | **5,912** | **460.3h** |

_8,724.8M total tokens processed. 93.5% cache hit rate._

## AI Model Usage (all time)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5-5 | 91,025 | 405K | 37.0M | 12,975.6M | 715.7M | 94.8% | 2,159 | 499.9h |
| gpt-5.6-sol | 54,087 | 245.8M | 12.5M | 7,425.8M | 0 | 96.8% | 520 | 440.4h |
| gpt-6.1-sol | 38,695 | 220.9M | 8.1M | 4,031.8M | 0 | 94.8% | 2,399 | 216.8h |
| gpt-6.1-sol-fast | 24,246 | 84.2M | 6.9M | 3,587.5M | 0 | 97.7% | 99 | 195.2h |
| gpt-5.6-terra | 16,886 | 284.7M | 3.0M | 1,283.6M | 0 | 81.8% | 1,615 | 58.0h |
| gpt-6-luna | 14,656 | 329.2M | 5.1M | 1,000.6M | 819K | 75.2% | 4,395 | 59.5h |
| gpt-6-astra | 12,815 | 62.3M | 3.8M | 2,130.0M | 0 | 97.2% | 399 | 128.9h |
| studio-glm-5.3-flash | 8,682 | 15.1M | 1.1M | 827.4M | 0 | 98.2% | 212 | 16.6h |
| gpt-5.5 | 7,078 | 45.3M | 2.0M | 717.6M | 0 | 94.1% | 129 | 33.4h |
| claude-sonnet-5-5 | 5,244 | 346K | 3.3M | 262.9M | 46.9M | 84.7% | 2,457 | 27.3h |
| claude-fable-5-2 | 4,309 | 9K | 3.1M | 678.9M | 53.1M | 92.7% | 131 | 138.1h |
| claude-opus-5-6 | 3,943 | 28K | 4.3M | 523.5M | 57.4M | 90.1% | 98 | 29.2h |
| gpt-6-sol | 2,982 | 26.8M | 437K | 233.2M | 0 | 89.7% | 328 | 14.7h |
| claude-sonnet-5-6 | 2,582 | 8K | 786K | 133.2M | 12.4M | 91.5% | 1,452 | 7.3h |
| gpt-5.6-luna | 2,180 | 46.4M | 530K | 186.8M | 0 | 80.1% | 471 | 31.8h |
| gpt-6.2-astra-fast | 1,326 | 27.3M | 372K | 171.1M | 0 | 86.2% | 5 | 6.2h |
| claude-haiku-5-5 | 485 | 1K | 989K | 5.6M | 19.7M | 22.4% | 403 | 3.6h |
| deepseek-v4.1-flash | 269 | 838K | 73K | 2.7M | 0 | 76.6% | 218 | 1.5h |
| kimi-k3.1-pro | 253 | 2.0M | 81K | 32.2M | 12K | 93.9% | 29 | 4.5h |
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
| **Total** | **292,849** | **1,404.8M** | **94.5M** | **36,277.5M** | **907.7M** | **94%** | **17,369** | **1,919.1h** |

_38,684.7M total tokens processed. 94% cache hit rate._

## AI Harness Usage

| Harness | Requests (30d) | Tokens (30d) | Requests (all time) | Tokens (all time) | Sessions (all time) |
| --- | ---: | ---: | ---: | ---: | ---: |
| OpenCode | 12,272 | 1,282.2M | 213,370 | 27,557.6M | 12,815 |
| OpenCode 2 | 56,905 | 7,442.5M | 79,479 | 11,127.0M | 4,554 |
| **Total** | **69,177** | **8,724.8M** | **292,849** | **38,684.7M** | **17,369** |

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
_Stats auto-updated 2026-12-23 18:00 UTC by [aidevops](https://aidevops.sh) pulse._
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
