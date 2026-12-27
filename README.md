# Shahid Saleem: Automation & AI Portfolio

[![tests](https://github.com/shahidkhn23/automation-ai-portfolio/actions/workflows/tests.yml/badge.svg)](https://github.com/shahidkhn23/automation-ai-portfolio/actions/workflows/tests.yml)

Nine projects in automation and applied AI. What I care about most is making AI reliable: checking its outputs, putting guardrails in code and running evaluations that show whether things really work.

## Start here

If you're short on time, look at these two:

- [05 Student Rights Check](https://github.com/shahidkhn23/student-rights-check): an AI agent that checks students' contracts and answers questions about their rights in Germany. It can only cite laws from 10,017 rules, each checked against the official law text, and the code enforces that.
- [03 Rentora Support Agent](https://github.com/shahidkhn23/rentora-support-agent): a bilingual support agent with tool calling, a privacy check inside the tool and 20 evals, including prompt-injection attacks. On a real model (open-weight 120B, 14 Nov 2026) it scored 15/20, then 19/20 after fixes. There's a 28-second demo video.

Projects 01 to 04 are built around one made-up company, Rentora, a car rental firm in Germany. The support agent answers customers, the n8n flow reads what they write in reviews, the Zapier flow turns event sign-ups into leads, and project 04 runs the review analysis on real public reviews. Project 05 checks contracts and answers questions about students' rights in Germany. Project 06 compares AI coding assistants on the same tasks with hidden tests. Project 07 is a small n8n flow that turns a contract text into a cancel-by date and a calendar reminder. Projects 08 and 09 use Microsoft tools: a Power Automate approval flow and five Copilot Studio procurement agents. Projects 03 and 05 live in their own repositories.

| # | Project | Tools | Problem it solves |
|---|---|---|---|
| 01 | [Customer Review Intelligence](01-n8n-review-intelligence) | n8n, LLM via a chat API, Google Sheets, Slack, Gmail | Bilingual reviews read by hand, urgent ones missed, no weekly insight. Re-tested 5 Dec 2026 |
| 02 | [Event Lead Autopilot](02-zapier-event-lead-autopilot) | Zapier, AI by Zapier, Google Forms/Sheets/Calendar, Gmail, Slack | Manual sign-up handling, generic emails, sales hears about hot leads too late. Tested live with 6 sign-ups |
| 03 | [Rentora Support Agent](https://github.com/shahidkhn23/rentora-support-agent) | Python, LLM API, tool calling, BM25 retrieval, 20 evals (19/20 on a real model) | Support questions about policies, availability and bookings in DE/EN, without leaking customer data |
| 04 | [Review Insights on Real Data](04-review-insights-real-data) | Python, LLM API (optional) | Understand a company's customers from its public reviews |
| 05 | [Student Rights Check](https://github.com/shahidkhn23/student-rights-check) | Python, rule engine, BM25 retrieval, AI agent mode, 10,926 tests | Students in Germany sign contracts they don't understand and don't know their rights |
| 06 | [Coding Assistant Evaluation](06-coding-assistant-eval) | Python, hidden tests, security scan, scoring rubric | Choosing an AI coding assistant for a company by evidence, not by feel |
| 07 | [Contract Deadline Guard](07-n8n-contract-deadline-guard) | n8n, webhook, JavaScript, calendar (.ics) | Missing the last day to cancel a contract because the notice period is buried in the text. Tested in n8n |
| 08 | [Purchase Request Approval](08-power-automate-purchase-approval) | Power Automate, Approvals, Outlook | Purchase requests above a limit need an approver, and small ones shouldn't wait. Both branches tested |
| 09 | [Procurement Agents](09-copilot-studio-procurement-agents) | Microsoft Copilot Studio, agent instructions, grounding rules, 5 tested conversations | Buyers compare quotes, look up policy and onboard suppliers by hand |

## Quality

Every push runs checks in CI. In this repo that's a smoke test of the review tool and a self-test that shows the coding-assistant harness can tell correct code from broken code. The support agent (unit tests and 20 offline evals, 5 of them prompt-injection and data-leak attacks) and Student Rights Check (10,926 tests) run their own CI in their own repositories.

## Design decisions

Checking AI output. Models sometimes return the wrong format or values they made up. So every AI result is checked against a list of allowed values, with a rule-based fallback, and no review gets lost.

Privacy rule in code, not in the prompt. A prompt can be manipulated, but code can't be talked out of a rule. That's why the name check before booking data is shared runs inside the tool, and a unit test throws manipulated names at it.

Grounded answers. Student Rights Check only cites laws that show up in a verified tool result. The code enforces this with one retry, and then it falls back to the verified text.

Measure first, opinions later. The support agent is scored on expected tools, required facts and forbidden facts. The coding assistants get hidden tests and identical prompts.

n8n or Zapier. Zapier is the quickest option for business users, with a huge app catalogue and pricing per task. n8n gives you more control, supports code nodes, can be self-hosted (good for GDPR) and gets cheaper at volume.

## Run everything for free

| Part | Free option |
|---|---|
| AI agent (03) | Runs offline with no key. For a real model: any chat API with a free tier, set `LLM_API_KEY`, `LLM_BASE_URL`, `LLM_MODEL` |
| n8n workflows (01, 07) | Self-hosted n8n Community edition (Docker); 01 uses `workflow-free.json` |
| Zapier flow (02) | Professional trial (no card) |
| Power Automate (08), Copilot Studio (09) | A university Microsoft 365 account; the agents were tested in a free Copilot Studio trial environment |
| Review analysis (04), Student Rights Check (05), evaluation harness (06) | Run offline, no key needed |

Free tiers have rate limits and they change over time.

## License

All rights reserved. The code is public so it can be read and evaluated, but it may not be copied, modified or used commercially without permission. See [LICENSE](LICENSE).
