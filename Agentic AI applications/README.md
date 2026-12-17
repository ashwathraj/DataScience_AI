# Agentic AI applications

Small, self-contained demos that show the difference between a **rule-based application** and an **AI agent**.
Each demo is a single HTML file: open it in a browser, paste your own LLM API key, and try the same input on both sides.

| Application | What it shows | Folder |
|---|---|---|
| Refund desk | Keyword rules vs an LLM agent that looks up orders, checks a policy, and decides | [refund-desk](refund-desk/) |

## Rule-based vs agentic, in one line
- **Rule-based:** follows "if keyword X, reply Y" rules written in advance. Predictable and cheap, but it cannot look things up or handle unexpected wording.
- **Agentic AI:** an LLM reads the request, chooses tools (order lookup, policy check, refund, escalation), reads the results, and then decides. Flexible, but each call costs money and answers can vary.
