# QuickWaiterz AI Agent

An AI agent for restaurants. It studies past orders, tells the restaurant what to prepare tomorrow, writes to regular customers who stopped coming, and answers the owner's questions.

**Live demo:** https://quickwaiterz-ai-demo.vercel.app (test site with sample orders)

![The AI Agent page](screenshots/run.png)

## How it works

1. The owner presses **Run agent** or types a question.
2. The server gives Gemini the task and a list of tools.
3. Gemini picks a tool. Our code runs it and sends the result back.
4. This repeats until Gemini writes its final answer.

Gemini never calculates. The database does, and `checkNumbers()` rejects any number that is not in the data.

## Tools

| Tool | What it does |
|---|---|
| `get_forecast` | How much of each dish to prepare: 8-week average of that weekday + 10% |
| `get_weekly_sales` | Sales of each dish this week and last week |
| `find_missing_customers` | Regulars who have not come for more than 14 days |
| `notify_restaurant` | Sends a notification to the dashboard |
| `write_customer_message` | Prepares a WhatsApp message for the owner to send |

## Files

| File | What it does |
|---|---|
| [`index.ts`](supabase/functions/ai-agent/index.ts) | Login checks and the agent loop |
| [`tools.ts`](supabase/functions/ai-agent/tools.ts) | The 5 tools and the number check |
| [`gemini.ts`](supabase/functions/ai-agent/gemini.ts) | Calls the Gemini API |
| [`ai_agent.sql`](supabase/migrations/20261229020000_ai_agent.sql) | The calculations |
| [`AiAgent.tsx`](src/components/agent/AiAgent.tsx) | The dashboard page |
| [`scripts/ai-test`](scripts/ai-test) | Sample orders and checks, for the test project only |

## About this repository

This is only the agent. It runs inside QuickWaiterz, a QR code ordering system whose code is private, so it does not start on its own. Use the live demo to see it work.

The Gemini key is a server secret (`GEMINI_API_KEY`) and is not in this repository.

Built with TypeScript, React, Supabase (PostgreSQL and Edge Functions) and the Google Gemini API.
