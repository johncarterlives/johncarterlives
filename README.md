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
| Screen time (Mac) | 0.7h | 59.1h | 383.1h | ~3879h* |
| Input activity (Mac) | unavailable | unavailable | unavailable | unavailable |
| Interactive human attention | 8.0h | 30.8h | 328.7h | 841.4h |
| Interactive AI generation | 40.3h | 113.2h | 371.6h | 1607.5h |
| Worker-classified human attention | 0.0h | 2.2h | 4.6h | 133.4h |
| Worker/headless AI generation | 3.5h | 58.7h | 107.0h | 443.2h |
| Additive observed work | 51.8h | 203.2h | 809.0h | 2,979.7h |
| Interactive sessions | 947 | 5,015 | 7,288 | 9,439 |
| Worker sessions | 92 | 531 | 1,512 | 11,835 |

_Screen time from screen-time-history:daily-observations; collection status: ok. *365-day estimate uses observed calendar coverage._

_Input activity from macos-input-activity (time from each keyboard, mouse or trackpad input until 5 idle minutes); collection status: unavailable (no-input-activity-samples)._

_Periods are completed local calendar days ending at midnight; today is excluded._

_Human attention is unioned wall-clock time, so overlapping sessions are not double-counted. AI generation is additive machine work across sessions; it is not wall-clock concurrency._

_AI session 365-day totals cover 261 days of local assistant session history (not extrapolated)._

_Assistant session sources: OpenCode, OpenCode 2._

## AI Model Usage (last 7 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5-6 | 11,705 | 61K | 12.0M | 1,582.3M | 180.8M | 89.7% | 241 | 94.9h |
| claude-opus-5-5 | 8,645 | 43K | 4.5M | 1,101.2M | 52.6M | 95.4% | 159 | 32.1h |
| claude-sonnet-5-6 | 5,889 | 20K | 1.5M | 241.2M | 23.3M | 91.2% | 3,860 | 13.6h |
| claude-sonnet-5-5 | 707 | 234K | 448K | 9.1M | 6.5M | 57.3% | 600 | 3.2h |
| claude-fable-5-2 | 698 | 1K | 578K | 66.2M | 11.9M | 84.7% | 97 | 10.4h |
| studio-glm-5.3-flash | 610 | 1.3M | 110K | 33.3M | 0 | 96.0% | 36 | 2.5h |
| kimi-k3.2-flash | 251 | 31K | 129K | 7.9M | 730K | 91.2% | 74 | 0.9h |
| hy4-flash-free | 140 | 28K | 780 | 52K | 0 | 64.7% | 130 | 0.0h |
| hy4-flash | 108 | 3.6M | 35K | 172K | 0 | 4.5% | 103 | 0.8h |
| gemini-4-argon | 97 | 419K | 25K | 3K | 0 | 0.9% | 97 | 0.4h |
| gpt-6-luna | 96 | 288 | 18K | 5.5M | 819K | 87.2% | 26 | 0.4h |
| kimi-k3.1-pro | 87 | 356K | 20K | 4.0M | 208K | 87.7% | 19 | 0.3h |
| claude-haiku-5-5 | 18 | 72 | 2K | 0 | 20K | 0.0% | 18 | 0.0h |
| deepseek-v4.1-flash | 5 | 66K | 15 | 0 | 0 | 0.0% | 5 | 0.0h |
| minimax-m4 | 1 | 13K | 4 | 128 | 0 | 1.0% | 1 | 0.0h |
| **Total** | **29,057** | **6.2M** | **19.5M** | **3,051.4M** | **277.0M** | **91.5%** | **5,456** | **159.6h** |

_3,354.3M total tokens processed. 91.5% cache hit rate._

## AI Model Usage (last 30 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5-5 | 45,271 | 310K | 18.8M | 5,876.0M | 360.9M | 94.2% | 1,247 | 248.9h |
| claude-opus-5-6 | 11,705 | 61K | 12.0M | 1,582.3M | 180.8M | 89.7% | 241 | 94.9h |
| studio-glm-5.3-flash | 7,521 | 12.7M | 1.0M | 773.9M | 0 | 98.4% | 161 | 15.1h |
| claude-sonnet-5-6 | 5,889 | 20K | 1.5M | 241.2M | 23.3M | 91.2% | 3,860 | 13.6h |
| claude-sonnet-5-5 | 3,110 | 325K | 1.8M | 125.1M | 19.8M | 86.1% | 1,718 | 11.8h |
| claude-fable-5-2 | 1,753 | 4K | 1.3M | 225.3M | 31.2M | 87.8% | 157 | 117.3h |
| gpt-6.2-astra-fast | 807 | 17.2M | 192K | 118.2M | 0 | 87.3% | 3 | 3.4h |
| gpt-6-luna | 583 | 13.2M | 797K | 12.9M | 819K | 48.0% | 109 | 6.1h |
| kimi-k3.1-pro | 328 | 2.2M | 102K | 36.3M | 208K | 93.6% | 36 | 4.8h |
| deepseek-v4.1-flash | 269 | 838K | 73K | 2.7M | 0 | 76.6% | 218 | 1.5h |
| kimi-k3.2-flash | 251 | 31K | 129K | 7.9M | 730K | 91.2% | 74 | 0.9h |
| gpt-6.1-sol | 234 | 208K | 11K | 0 | 0 | 0.0% | 234 | 0.2h |
| gemini-4-argon | 221 | 905K | 43K | 3K | 0 | 0.4% | 221 | 0.9h |
| claude-haiku-5-5 | 180 | 720 | 56K | 0 | 323K | 0.0% | 180 | 0.3h |
| hy4-flash-free | 140 | 28K | 780 | 52K | 0 | 64.7% | 130 | 0.0h |
| hy4-flash | 108 | 3.6M | 35K | 172K | 0 | 4.5% | 103 | 0.8h |
| gpt-6.2-sol-fast | 106 | 2.4M | 30K | 13.6M | 0 | 84.7% | 2 | 0.3h |
| qwen4-max | 94 | 652 | 91K | 12.0M | 444K | 96.4% | 4 | 0.4h |
| openai/gpt-6.1-sol | 25 | 75 | 8K | 0 | 122K | 0.0% | 25 | 0.1h |
| big-pickle | 16 | 76K | 3K | 595K | 0 | 88.6% | 1 | 0.1h |
| claude-haiku-4-5 | 2 | 3K | 1K | 0 | 30K | 0.0% | 2 | 0.0h |
| gpt-5.5 | 2 | 0 | 0 | 0 | 0 | 0.0% | 2 | 0.0h |
| gpt-6-astra | 2 | 8K | 21 | 0 | 0 | 0.0% | 2 | 0.0h |
| gpt-6-sol | 2 | 0 | 0 | 0 | 0 | 0.0% | 2 | 0.0h |
| gpt-5.6-sol | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-6.1-sol-fast | 1 | 28K | 479 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-6.1-terra | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-6.2-sol | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| minimax-m4 | 1 | 13K | 4 | 128 | 0 | 1.0% | 1 | 0.0h |
| **Total** | **78,624** | **54.4M** | **38.2M** | **9,028.9M** | **618.8M** | **93.1%** | **8,649** | **521.6h** |

_9,740.5M total tokens processed. 93.1% cache hit rate._

## AI Model Usage (all time)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5-5 | 93,298 | 413K | 38.4M | 13,291.5M | 726.3M | 94.8% | 2,190 | 510.7h |
| gpt-5.6-sol | 54,087 | 245.8M | 12.5M | 7,425.8M | 0 | 96.8% | 520 | 440.4h |
| gpt-6.1-sol | 38,695 | 220.9M | 8.1M | 4,031.8M | 0 | 94.8% | 2,399 | 216.8h |
| gpt-6.1-sol-fast | 24,246 | 84.2M | 6.9M | 3,587.5M | 0 | 97.7% | 99 | 195.2h |
| gpt-5.6-terra | 16,886 | 284.7M | 3.0M | 1,283.6M | 0 | 81.8% | 1,615 | 58.0h |
| gpt-6-luna | 14,656 | 329.2M | 5.1M | 1,000.6M | 819K | 75.2% | 4,395 | 59.5h |
| gpt-6-astra | 12,815 | 62.3M | 3.8M | 2,130.0M | 0 | 97.2% | 399 | 128.9h |
| claude-opus-5-6 | 11,705 | 61K | 12.0M | 1,582.3M | 180.8M | 89.7% | 241 | 94.9h |
| studio-glm-5.3-flash | 8,822 | 15.3M | 1.2M | 834.0M | 0 | 98.2% | 217 | 16.8h |
| gpt-5.5 | 7,078 | 45.3M | 2.0M | 717.6M | 0 | 94.1% | 129 | 33.4h |
| claude-sonnet-5-6 | 5,889 | 20K | 1.5M | 241.2M | 23.3M | 91.2% | 3,860 | 13.6h |
| claude-sonnet-5-5 | 5,281 | 346K | 3.3M | 263.0M | 48.1M | 84.4% | 2,484 | 27.7h |
| claude-fable-5-2 | 4,557 | 10K | 3.3M | 705.5M | 56.8M | 92.5% | 167 | 142.6h |
| gpt-6-sol | 2,982 | 26.8M | 437K | 233.2M | 0 | 89.7% | 328 | 14.7h |
| gpt-5.6-luna | 2,180 | 46.4M | 530K | 186.8M | 0 | 80.1% | 471 | 31.8h |
| gpt-6.2-astra-fast | 1,326 | 27.3M | 372K | 171.1M | 0 | 86.2% | 5 | 6.2h |
| claude-haiku-5-5 | 485 | 1K | 989K | 5.6M | 19.7M | 22.4% | 403 | 3.6h |
| kimi-k3.1-pro | 328 | 2.2M | 102K | 36.3M | 208K | 93.6% | 36 | 4.8h |
| deepseek-v4.1-flash | 269 | 838K | 73K | 2.7M | 0 | 76.6% | 218 | 1.5h |
| kimi-k3.2-flash | 251 | 31K | 129K | 7.9M | 730K | 91.2% | 74 | 0.9h |
| gemini-4-argon | 221 | 905K | 43K | 3K | 0 | 0.4% | 221 | 0.9h |
| gpt-6.2-sol-fast | 159 | 3.5M | 56K | 21.1M | 0 | 85.6% | 3 | 0.7h |
| hy4-flash-free | 140 | 28K | 780 | 52K | 0 | 64.7% | 130 | 0.0h |
| hy4-flash | 108 | 3.6M | 35K | 172K | 0 | 4.5% | 103 | 0.8h |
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
| **Total** | **306,952** | **1,409.0M** | **104.6M** | **37,797.9M** | **1,057.6M** | **93.9%** | **20,269** | **2,008.4h** |

_40,369.2M total tokens processed. 93.9% cache hit rate._

## AI Harness Usage

| Harness | Requests (30d) | Tokens (30d) | Requests (all time) | Tokens (all time) | Sessions (all time) |
| --- | ---: | ---: | ---: | ---: | ---: |
| OpenCode | 11,748 | 1,226.9M | 213,405 | 27,558.1M | 12,853 |
| OpenCode 2 | 66,876 | 8,513.5M | 93,547 | 12,811.0M | 7,416 |
| **Total** | **78,624** | **9,740.5M** | **306,952** | **40,369.2M** | **20,269** |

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
_Stats auto-updated 2026-12-25 22:01 UTC by [aidevops](https://aidevops.sh) pulse._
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
