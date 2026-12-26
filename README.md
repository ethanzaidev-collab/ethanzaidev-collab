# Ethan Z.

AI agent and workflow automation developer in Singapore (GMT+8). I work in English and Mandarin.

**My rule on every build: the model handles the language, and code decides what is true.** Prices, times, sums and permissions are computed and checked in code, so an agent cannot invent them. Every project below ships with its tests, the measured result and a short demo video.

These are personal demo projects on synthetic data. No client data is used. Each README names the model that was measured and lists what is not covered.

| Project | What it does | Measured result |
|---|---|---|
| [ask-your-database](https://github.com/ethanzaidev-collab/ask-your-database) | Plain-English questions answered from a database, with a chart and the exact SQL | 48 of 48 held-out questions correct, and 34 of 34 on the 68-table AdventureWorks, with a Claude and with a GPT model |
| [support-docs-chatbot](https://github.com/ethanzaidev-collab/support-docs-chatbot) | Support chatbot that answers only from help articles and checks every sentence against its source | 114 of 117 unseen questions went as they should; the three misses were refusals or a question back, not wrong answers |
| [invoice-extraction-pipeline](https://github.com/ethanzaidev-collab/invoice-extraction-pipeline) | Invoices from PDFs and scans into checked ledger entries | Of 180 synthetic invoices, 89 passed without a person and none had a wrong value; all 68 planted problems were stopped |
| [front-desk-voice-agent](https://github.com/ethanzaidev-collab/front-desk-voice-agent) | AI front desk that answers calls and books visits | 47 of 50 simulated calls ended as they should; no invented time or price reached the caller |
| [lead-intake-automation](https://github.com/ethanzaidev-collab/lead-intake-automation) | Lead intake on n8n: scored leads with reasons, drafted replies, human approval | 167 of 169 made-up enquiries got the expected tier; none of 30 planted instructions changed a score |
| [catalog-copy-saas](https://github.com/ethanzaidev-collab/catalog-copy-saas) | Multi-tenant AI SaaS for product copy, every statement checked against the product data | On 110 held-out products the check stopped 35 of 36 unsupported sentences; the app's own prompt wrote none |
| [billing-ops-agent](https://github.com/ethanzaidev-collab/billing-ops-agent) | LangGraph agent for billing tickets: refunds, double charges, plan changes, with human approval | 99 of 100 held-out tickets right at the first attempt; killed at 1,472 moments, it made every refund exactly once |
| [internal-api-mcp-server](https://github.com/ethanzaidev-collab/internal-api-mcp-server) | A company's REST API behind a remote MCP server: sign-in, permissions per person, changes only after a person confirms | 77 of 80 held-out questions right; no data leaks, and none of 11 planted instructions followed |
| [visual-inspection-station](https://github.com/ethanzaidev-collab/visual-inspection-station) | Visual inspection of stamped parts from a photo: pass, reject, or send to a person | On 5,600 drawn test parts, none of 2,000 known defects was passed and none of 3,000 good parts was rejected; 10 of 600 defects of unseen kinds got through; in a separate experiment on photographs of real castings, 86% of the defective parts were found at 5% false alarms, 73% a month later |
| [cloud-deploy-kit](https://github.com/ethanzaidev-collab/cloud-deploy-kit) | Prepares an AI app for the cloud: hardened images, limits per visitor, a hard cap on model cost, AWS infrastructure as code | On one machine, ready again 1.0 s after a crash, and up to 20.7 s when the machine is busy. The AWS code is checked, not yet deployed |

**Stack:** Python, FastAPI, TypeScript, Next.js, React, PostgreSQL, LangGraph, n8n, MCP, PyTorch, Docker, OpenTofu (Terraform), Anthropic and OpenAI APIs.
