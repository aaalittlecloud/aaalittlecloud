# Yunkai Zhang · @aaalittlecloud

A dwelling, where my creations reside.

[中文](README.zh-CN.md)

## About

I build small, practical tools and plugins for AI agent runtimes, mainly
**OpenClaw** and **DeepSeek Harness**.

I care about auditable state modeling, zero runtime dependencies, clear module
boundaries, and documentation that states its evidence limits. When a system
grows complex, I prefer a pure, replayable computational core behind a thin
host adapter over piling on features.

Personal site: [aaalittlecloud.github.io](https://aaalittlecloud.github.io)

## Projects

| Project | Description |
| --- | --- |
| [openclaw-psyche-flow](https://github.com/aaalittlecloud/openclaw-psyche-flow) | Auditable inner-state simulation for OpenClaw agents: eight Plutchik emotions, two-process sleepiness, schedule-boundary integration, appraisal and relationship evolution, deterministic replay. |
| [openclaw-sticker-manager](https://github.com/aaalittlecloud/openclaw-sticker-manager) | Read-only sticker catalog plugin that lets agents send curated stickers through the message tool. |
| [openclaw-cloud-glide](https://github.com/aaalittlecloud/openclaw-cloud-glide) | Periodically wakes an agent to browse news and videos, then writes what it saw into its workspace's daily memory. |
| [dsh-psyche-flow](https://github.com/aaalittlecloud/dsh-psyche-flow) | Inner-state simulation for DeepSeek Harness sessions: persona, eight-emotion distribution, sleepiness, scoped schedules and cron events. |
| [dsh-response-injector](https://github.com/aaalittlecloud/dsh-response-injector) | Arms a canned reply for the next user turn; returned verbatim without calling the model. Zero runtime dependencies. |
| [dsh-loan-cal](https://github.com/aaalittlecloud/dsh-loan-cal) | Strict-convention loan math: real APR from installment fees, amortization schedules, prepayment break-even, offer comparison and LPR repricing. Zero dependencies. |

See [all repositories](https://github.com/aaalittlecloud?tab=repositories).
