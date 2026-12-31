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
| Screen time (Mac) | 3h | 6.1h | 323.5h | ~3718h* |
| Input activity (Mac) | unavailable | unavailable | unavailable | unavailable |
| Interactive human attention | 7.1h | 35.5h | 307.8h | 868.9h |
| Interactive AI generation | 11.6h | 102.2h | 325.3h | 1669.4h |
| Worker-classified human attention | 0.0h | 0.2h | 4.9h | 133.6h |
| Worker/headless AI generation | 2.1h | 20.7h | 116.9h | 460.5h |
| Additive observed work | 20.8h | 158.4h | 751.7h | 3,086.4h |
| Interactive sessions | 978 | 5,210 | 11,462 | 13,702 |
| Worker sessions | 49 | 441 | 1,648 | 12,184 |

_Screen time from screen-time-history:daily-observations; collection status: ok. *365-day estimate uses observed calendar coverage._

_Input activity from macos-input-activity (time from each keyboard, mouse or trackpad input until 5 idle minutes); collection status: unavailable (no-input-activity-samples)._

_Periods are completed local calendar days ending at midnight; today is excluded._

_Human attention is unioned wall-clock time, so overlapping sessions are not double-counted. AI generation is additive machine work across sessions; it is not wall-clock concurrency._

_AI session 365-day totals cover 267 days of local assistant session history (not extrapolated)._

_Assistant session sources: OpenCode, OpenCode 2._

## AI Model Usage (last 7 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5-6 | 9,337 | 72K | 9.5M | 1,215.4M | 165.2M | 88.0% | 442 | 60.1h |
| claude-opus-5-5 | 2,772 | 10K | 1.6M | 353.8M | 15.6M | 95.8% | 78 | 8.8h |
| hy41-fake | 2,619 | 15.5M | 4.2M | 0 | 0 | 0.0% | 2,488 | 0.4h |
| claude-sonnet-5-6 | 2,032 | 7K | 1.3M | 210.0M | 22.4M | 90.3% | 151 | 10.8h |
| muse-glimmer-1.5-30b | 546 | 762K | 108K | 0 | 0 | 0.0% | 546 | 0.3h |
| studio-glm-5.3-flash | 381 | 157K | 39K | 107K | 0 | 40.6% | 356 | 0.2h |
| claude-sonnet-5-5 | 284 | 2K | 157K | 16.1M | 3.6M | 81.3% | 136 | 1.2h |
| hy4-flash | 244 | 4.6M | 117K | 426K | 0 | 8.3% | 221 | 3.5h |
| claude-fable-5-2 | 204 | 1K | 211K | 19.2M | 5.0M | 79.3% | 56 | 6.0h |
| studio-hy41-flash | 144 | 400K | 131K | 251K | 0 | 38.6% | 144 | 3.4h |
| hy4-flash-free | 140 | 28K | 780 | 52K | 0 | 64.7% | 130 | 0.0h |
| gemini-4-argon | 94 | 253K | 8K | 0 | 0 | 0.0% | 94 | 0.6h |
| m | 17 | 700 | 1K | 0 | 0 | 0.0% | 6 | 0.0h |
| claude-haiku-4-5 | 3 | 13 | 216 | 51K | 25K | 66.5% | 1 | 0.0h |
| **Total** | **18,817** | **21.9M** | **17.6M** | **1,815.6M** | **212.1M** | **88.6%** | **4,847** | **95.3h** |

_2,067.3M total tokens processed. 88.6% cache hit rate._

## AI Model Usage (last 30 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5-5 | 43,225 | 309K | 18.3M | 5,506.7M | 338.6M | 94.2% | 1,145 | 190.5h |
| claude-opus-5-6 | 19,066 | 121K | 19.5M | 2,529.1M | 306.6M | 89.2% | 630 | 139.0h |
| studio-glm-5.3-flash | 7,901 | 12.8M | 1.0M | 774.0M | 0 | 98.4% | 516 | 15.3h |
| claude-sonnet-5-6 | 7,551 | 27K | 2.7M | 413.5M | 42.8M | 90.6% | 3,983 | 22.7h |
| claude-sonnet-5-5 | 3,093 | 326K | 1.8M | 119.7M | 20.5M | 85.1% | 1,771 | 11.8h |
| hy41-fake | 2,619 | 15.5M | 4.2M | 0 | 0 | 0.0% | 2,488 | 0.4h |
| claude-fable-5-2 | 1,028 | 3K | 871K | 94.4M | 19.1M | 83.2% | 196 | 16.8h |
| muse-glimmer-1.5-30b | 546 | 762K | 108K | 0 | 0 | 0.0% | 546 | 0.3h |
| gpt-6-luna | 430 | 8.7M | 417K | 11.8M | 819K | 55.3% | 92 | 3.7h |
| kimi-k3.1-pro | 328 | 2.2M | 102K | 36.3M | 208K | 93.6% | 36 | 4.8h |
| gemini-4-argon | 302 | 1.1M | 50K | 3K | 0 | 0.3% | 302 | 1.3h |
| deepseek-v4.1-flash | 269 | 838K | 73K | 2.7M | 0 | 76.6% | 218 | 1.5h |
| kimi-k3.2-flash | 251 | 31K | 129K | 7.9M | 730K | 91.2% | 74 | 0.9h |
| hy4-flash | 244 | 4.6M | 117K | 426K | 0 | 8.3% | 221 | 3.5h |
| gpt-6.1-sol | 234 | 208K | 11K | 0 | 0 | 0.0% | 234 | 0.2h |
| claude-haiku-5-5 | 180 | 720 | 56K | 0 | 323K | 0.0% | 180 | 0.3h |
| studio-hy41-flash | 144 | 400K | 131K | 251K | 0 | 38.6% | 144 | 3.4h |
| hy4-flash-free | 140 | 28K | 780 | 52K | 0 | 64.7% | 130 | 0.0h |
| qwen4-max | 94 | 652 | 91K | 12.0M | 444K | 96.4% | 4 | 0.4h |
| gpt-6.2-sol-fast | 45 | 1.1M | 13K | 7.6M | 0 | 86.4% | 1 | 0.2h |
| openai/gpt-6.1-sol | 25 | 75 | 8K | 0 | 122K | 0.0% | 25 | 0.1h |
| m | 17 | 700 | 1K | 0 | 0 | 0.0% | 6 | 0.0h |
| big-pickle | 16 | 76K | 3K | 595K | 0 | 88.6% | 1 | 0.1h |
| claude-haiku-4-5 | 5 | 3K | 1K | 51K | 55K | 46.3% | 3 | 0.0h |
| gpt-5.5 | 2 | 0 | 0 | 0 | 0 | 0.0% | 2 | 0.0h |
| gpt-6-sol | 2 | 0 | 0 | 0 | 0 | 0.0% | 2 | 0.0h |
| gpt-6.2-astra-fast | 2 | 163K | 95 | 129K | 0 | 44.2% | 1 | 0.0h |
| gpt-5.6-sol | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-6-astra | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-6.1-terra | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-6.2-sol | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| minimax-m4 | 1 | 13K | 4 | 128 | 0 | 1.0% | 1 | 0.0h |
| **Total** | **87,764** | **49.8M** | **50.0M** | **9,517.7M** | **730.5M** | **92.4%** | **12,881** | **417.1h** |

_10,348.1M total tokens processed. 92.4% cache hit rate._

## AI Model Usage (all time)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5-5 | 95,005 | 420K | 39.3M | 13,495.7M | 736.7M | 94.8% | 2,252 | 516.5h |
| gpt-5.6-sol | 54,087 | 245.8M | 12.5M | 7,425.8M | 0 | 96.8% | 520 | 440.4h |
| gpt-6.1-sol | 38,695 | 220.9M | 8.1M | 4,031.8M | 0 | 94.8% | 2,399 | 216.8h |
| gpt-6.1-sol-fast | 24,246 | 84.2M | 6.9M | 3,587.5M | 0 | 97.7% | 99 | 195.2h |
| claude-opus-5-6 | 19,066 | 121K | 19.5M | 2,529.1M | 306.6M | 89.2% | 630 | 139.0h |
| gpt-5.6-terra | 16,886 | 284.7M | 3.0M | 1,283.6M | 0 | 81.8% | 1,615 | 58.0h |
| gpt-6-luna | 14,656 | 329.2M | 5.1M | 1,000.6M | 819K | 75.2% | 4,395 | 59.5h |
| gpt-6-astra | 12,815 | 62.3M | 3.8M | 2,130.0M | 0 | 97.2% | 399 | 128.9h |
| studio-glm-5.3-flash | 9,202 | 15.4M | 1.2M | 834.1M | 0 | 98.2% | 572 | 17.1h |
| claude-sonnet-5-6 | 7,551 | 27K | 2.7M | 413.5M | 42.8M | 90.6% | 3,983 | 22.7h |
| gpt-5.5 | 7,078 | 45.3M | 2.0M | 717.6M | 0 | 94.1% | 129 | 33.4h |
| claude-sonnet-5-5 | 5,544 | 348K | 3.5M | 279.0M | 51.0M | 84.5% | 2,608 | 28.5h |
| claude-fable-5-2 | 4,739 | 11K | 3.5M | 724.7M | 60.5M | 92.3% | 209 | 146.5h |
| gpt-6-sol | 2,982 | 26.8M | 437K | 233.2M | 0 | 89.7% | 328 | 14.7h |
| hy41-fake | 2,619 | 15.5M | 4.2M | 0 | 0 | 0.0% | 2,488 | 0.4h |
| gpt-5.6-luna | 2,180 | 46.4M | 530K | 186.8M | 0 | 80.1% | 471 | 31.8h |
| gpt-6.2-astra-fast | 1,326 | 27.3M | 372K | 171.1M | 0 | 86.2% | 5 | 6.2h |
| muse-glimmer-1.5-30b | 546 | 762K | 108K | 0 | 0 | 0.0% | 546 | 0.3h |
| claude-haiku-5-5 | 485 | 1K | 989K | 5.6M | 19.7M | 22.4% | 403 | 3.6h |
| kimi-k3.1-pro | 328 | 2.2M | 102K | 36.3M | 208K | 93.6% | 36 | 4.8h |
| gemini-4-argon | 302 | 1.1M | 50K | 3K | 0 | 0.3% | 302 | 1.3h |
| deepseek-v4.1-flash | 269 | 838K | 73K | 2.7M | 0 | 76.6% | 218 | 1.5h |
| kimi-k3.2-flash | 251 | 31K | 129K | 7.9M | 730K | 91.2% | 74 | 0.9h |
| hy4-flash | 244 | 4.6M | 117K | 426K | 0 | 8.3% | 221 | 3.5h |
| gpt-6.2-sol-fast | 159 | 3.5M | 56K | 21.1M | 0 | 85.6% | 3 | 0.7h |
| studio-hy41-flash | 144 | 400K | 131K | 251K | 0 | 38.6% | 144 | 3.4h |
| hy4-flash-free | 140 | 28K | 780 | 52K | 0 | 64.7% | 130 | 0.0h |
| qwen4-max | 94 | 652 | 91K | 12.0M | 444K | 96.4% | 4 | 0.4h |
| gpt-6.2-sol | 88 | 1.8M | 36K | 10.7M | 0 | 85.1% | 3 | 1.0h |
| gemma4:26b-mlx | 82 | 4.1M | 26K | 0 | 0 | 0.0% | 5 | 1.1h |
| muse-spark-1.3-contributor-free | 63 | 906K | 23K | 7.6M | 0 | 89.4% | 3 | 0.2h |
| big-pickle | 60 | 334K | 18K | 3.6M | 0 | 91.7% | 4 | 0.3h |
| openai/gpt-6.1-sol | 25 | 75 | 8K | 0 | 122K | 0.0% | 25 | 0.1h |
| qwen3.8-flash | 22 | 87K | 2K | 1.3M | 0 | 93.9% | 1 | 0.1h |
| gemma4-agent | 17 | 314K | 4K | 0 | 0 | 0.0% | 2 | 0.1h |
| m | 17 | 700 | 1K | 0 | 0 | 0.0% | 6 | 0.0h |
| gpt-6-sol-fast | 9 | 206K | 4K | 1.6M | 0 | 88.8% | 1 | 0.0h |
| Qwen3.8-27B-oQ6e-mtp:qwen38-q6-stable | 7 | 63K | 1K | 249K | 0 | 79.7% | 1 | 0.3h |
| claude-sonnet-4-6 | 6 | 18 | 9K | 29K | 66K | 30.9% | 6 | 0.1h |
| gemma4-agent-mlx:latest | 6 | 170K | 3K | 0 | 0 | 0.0% | 2 | 0.1h |
| claude-haiku-4-5 | 5 | 3K | 1K | 51K | 55K | 46.3% | 3 | 0.0h |
| gpt-6.2-astra | 2 | 38K | 415 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-6.1-terra | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| minimax-m4 | 1 | 13K | 4 | 128 | 0 | 1.0% | 1 | 0.0h |
| mtplx-qwen38-27b-optimized-quality | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| nemotron-3.5-lightning-30b-a3b | 1 | 49K | 107 | 0 | 0 | 0.0% | 1 | 0.0h |
| qwen/qwen3.8-flash | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| **Total** | **322,053** | **1,427.2M** | **119.2M** | **39,157.0M** | **1,219.9M** | **93.7%** | **24,748** | **2,079.6h** |

_41,923.6M total tokens processed. 93.7% cache hit rate._

## AI Harness Usage

| Harness | Requests (30d) | Tokens (30d) | Requests (all time) | Tokens (all time) | Sessions (all time) |
| --- | ---: | ---: | ---: | ---: | ---: |
| OpenCode | 10,665 | 1,123.1M | 213,546 | 27,561.9M | 12,979 |
| OpenCode 2 | 77,099 | 9,225.0M | 108,507 | 14,361.6M | 11,769 |
| **Total** | **87,764** | **10,348.1M** | **322,053** | **41,923.6M** | **24,748** |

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
_Stats auto-updated 2026-12-31 22:00 UTC by [aidevops](https://aidevops.sh) pulse._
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
