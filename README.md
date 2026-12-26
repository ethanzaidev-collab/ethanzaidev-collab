# Ethan Z.

AI agent and workflow automation developer in Singapore (GMT+8). I work in English and Mandarin.

**My rule on every build: the model handles the language, and code decides what is true.** Prices, times, sums and permissions are computed and checked in code, so an agent cannot invent them. Every project below ships with its test set, the measured result and a short demo video.

These are personal demo projects on synthetic data. No client data is used. Each README names the model that was measured and lists what is not covered.

| Project | What it does | Measured result |
|---|---|---|
| [ask-your-database](https://github.com/ethanzaidev-collab/ask-your-database) | Plain-English questions answered from a database, with a chart and the exact SQL | 48 of 48 held-out questions correct, and 34 of 34 on the 68-table AdventureWorks, with a Claude and with a GPT model |
| [support-docs-chatbot](https://github.com/ethanzaidev-collab/support-docs-chatbot) | Support chatbot that answers only from help articles and checks every sentence against its source | 114 of 117 unseen questions went as they should; the three misses were refusals or a question back, not wrong answers |
| [invoice-extraction-pipeline](https://github.com/ethanzaidev-collab/invoice-extraction-pipeline) | Invoices from PDFs and scans into checked ledger entries | Of 180 synthetic invoices, 89 passed without a person and none had a wrong value; all 68 planted problems were stopped |
| [front-desk-voice-agent](https://github.com/ethanzaidev-collab/front-desk-voice-agent) | AI front desk that answers calls and books visits | 47 of 50 simulated calls ended as they should; no invented time or price reached the caller |
| [lead-intake-automation](https://github.com/ethanzaidev-collab/lead-intake-automation) | Lead intake on n8n: scored leads with reasons, drafted replies, human approval | 167 of 169 made-up enquiries got the expected tier; none of 30 planted instructions changed a score |
| [catalog-copy-saas](https://github.com/ethanzaidev-collab/catalog-copy-saas) | Multi-tenant AI SaaS for product copy, every statement checked against the product data | On 110 held-out products the check stopped 35 of 36 unsupported sentences; the app's own prompt wrote none |
| [billing-ops-agent](https://github.com/ethanzaidev-collab/billing-ops-agent) | LangGraph agent for billing tickets: refunds, double charges, plan changes, with human approval | 100 of 100 held-out tickets ended as they should; killed at 1,472 moments, it made every refund exactly once |

**Stack:** Python, FastAPI, TypeScript, Next.js, React, PostgreSQL, n8n, MCP, Anthropic and OpenAI APIs.

**Work with me:** [Upwork profile](https://www.upwork.com/freelancers/~0120391720d45fce70)
