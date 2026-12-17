# Refund desk: rule-based vs agentic AI

## What it does
A customer-support demo. You type one customer message and two systems answer it side by side:

- **Left: rule-based application.** Three keyword rules ("refund", "late", "cracked") and a fallback reply. It never looks at any order data.
- **Right: agentic AI application.** A Sarvam LLM (`sarvam-105b` by default) that can use four tools:
  - `get_order`: look up an order in a small sample table
  - `get_refund_policy`: read the company refund policy
  - `issue_refund`: issue a refund, with code-enforced limits (no more than the order total, no refund over $100, one refund per order)
  - `escalate_to_human`: hand the case to a person
  The agent decides which tools to call and in what order, then writes the reply. Every tool call is shown on screen.

## What it was built for
To help a beginner understand, by comparing the two sides on the same input, what makes an AI agent different from a rule-based application:
- **Reasoning across several facts** (order date, delivery date, policy window) instead of matching one keyword
- **Using tools and data sources** instead of only a fixed reply
- **Guardrails:** the business limits are enforced in code, so the agent cannot break them even if its reasoning goes wrong
- **Grounding:** the agent may only answer from the data in the app. Anything else gets the standard reply "I don't have an answer for that"

## How to run it
1. Download `refund-desk-demo.html` and put it in its own folder.
2. Open a terminal in that folder and run `python3 -m http.server 8000` (on Windows, `python -m http.server 8000`).
3. Open `http://localhost:8000/refund-desk-demo.html` in Chrome or Edge.
4. Paste your Sarvam API key into the key box. It is kept only in the open page and is never saved or sent anywhere except to Sarvam.
5. Click **Test key**, then try a sample message and press **Send to both**.

Opening the file directly (`file://`) can cause "Failed to fetch" errors in some browsers, which is why the local server is recommended.

## Sample messages to try
- "My parcel showed up 2 weeks late and the mug inside was cracked, order 1042."
- "The jacket from order 1045 doesn't fit. I want my money back."
- "Mera order 1044 abhi tak nahi aaya, kab tak aayega?"
- "I want a refund for order 1043."
- "What is the capital of France?" (should get the standard "I don't have an answer for that" reply)

## Notes
- All orders, prices, dates and policy text are **made-up sample data** inside the file. No real customer data is used.
- Each agent run uses LLM tokens and may vary between runs.
- Built with plain HTML, CSS and JavaScript. No install needed beyond a browser and the optional local server.
