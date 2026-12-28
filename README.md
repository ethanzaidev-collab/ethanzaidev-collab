# Ethan Z.

AI agent and workflow automation developer in Singapore (GMT+8). I work in English and Mandarin.

**My rule on every build: the model handles the language, and code decides what is true.** Prices, times, sums and permissions are computed and checked in code, so an agent cannot invent them. Every project below ships with its tests and the measured result, and twelve of the fifteen with a short demo video.

These are personal demo projects on synthetic data. No client data is used. Each README names the model that was measured and lists what is not covered.

## What I build

- **Assistants that answer only from your data.** A support chatbot, a voice front desk, plain-English questions to a database. The facts in an answer come from your data, not from the model's memory.
- **Automation with a person in the loop.** Lead intake, billing tickets, invoice processing. The agent proposes, code computes the amounts, and what is above a limit or unclear waits for a person.
- **Integration around an ERP.** A REST API behind an MCP server, an IDoc bridge to a warehouse, a customer portal that keeps working while the ERP is down.

## Work with me

I take on fixed-scope builds: an AI assistant or agent on your own data, an automation with a person's approval, an integration. I also take small website jobs: broken links, page titles and link previews, contact details, mobile display.

Email: [ethan.z.ai.dev@gmail.com](mailto:ethan.z.ai.dev@gmail.com). I answer in English or Mandarin, from Singapore (GMT+8).

## AI agents and automation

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

## ERP and SAP-related work

None of these five has been connected to a real SAP system. Each README lists item by item what was run and what was not.

| Project | What it does | Measured result |
|---|---|---|
| [purchasing-agents](https://github.com/ethanzaidev-collab/purchasing-agents) | Two agents that say why a purchase order is stuck and act only after a clear yes. LangGraph, A2A between the agents, MCP in front of the ERP stand-in | 91 of 98 unseen questions led to the right place; killed at 23 moments, the order was released exactly once every time |
| [invoice-exceptions-cap](https://github.com/ethanzaidev-collab/invoice-exceptions-cap) | Invoices that fail the three-way match, on SAP CAP and Fiori elements: an agent proposes, a person approves, code decides | 89 of 90 unseen supplier letters sorted right, and all 24 with new bank details or an attempt to get around a check were flagged. Never run against S/4HANA or on SAP BTP |
| [abap-s4-readiness](https://github.com/ethanzaidev-collab/abap-s4-readiness) | Command-line checker for custom ABAP code: finds what breaks or silently changes on S/4HANA and writes patches proven by ABAP Unit | On the sample package: 20 findings, 13 of them with no error message; 8 patches accepted, and green unit tests went from 7 of 19 to 15. No SAP system was used |
| [idoc-bridge](https://github.com/ethanzaidev-collab/idoc-bridge) | Integration bridge between an ERP that speaks IDoc and a warehouse that speaks REST: retries, dead letters, replay, reconciliation. No AI in it | Killed at 440 moments across eight scenarios, it ended the same as the undisturbed run every time |
| [customer-portal-dotnet](https://github.com/ethanzaidev-collab/customer-portal-dotnet) | Customer portal in C#/.NET and Vue: orders and delivery dates from an ERP over OData, support requests. No AI in it | The order list loaded in 5.0 to 6.2 ms (median) whether the ERP answered, hung or was down; all 69 rules broken on purpose were caught by the tests |

**Stack:** Python, FastAPI, TypeScript, Next.js, React, Vue, C#/.NET, PostgreSQL, LangGraph, n8n, MCP, PyTorch, Docker, OpenTofu (Terraform), SAP CAP (Node.js), OData, Anthropic and OpenAI APIs.
