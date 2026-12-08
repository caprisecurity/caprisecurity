# capri · AI security research

**Red-teaming LLMs, RAG pipelines & autonomous agents.**  
Finding the attack surfaces that ship before anyone audits them.

---

## findings

| target | type | status |
|--------|------|--------|
| [AgentFlow — eval injection (CWE-95)](https://github.com/PHclaw/agentflow) | arbitrary code execution via LLM tool call | ✅ fixed · credited |
| [sap-data-mcp — incomplete blocklist](https://github.com/w1ccc/sap-data-mcp/pull/4) | SAP secret table bypass (SECSTORE, SAPUSER) | ✅ fixed · PR #4 merged |
| [NexusDesk — memory injection in system role](https://www.nexusdesk.ai) | customer memory promoted to system-level authority | 🔄 fix in progress |
| [ai-real-estate-assistant — BOLA on lead routes](https://github.com/AleksNeStu/ai-real-estate-assistant) | broken object-level auth, public capture endpoint | ✅ fixed · credited |
| concilium/web-server — path traversal (×2) | arbitrary file read via directory traversal | ✅ fixed |
| concilium/server — open redirect | unvalidated redirect target | ✅ fixed |

> pattern tracked across 20+ repos: user-controlled memory injected unescaped into system-role messages.

---

## what i do

- **static code audit** — trace the full data flow from user input to system prompt
- **agent red-teaming** — multi-turn prompt injection, tool-call escalation, indirect injection via processed documents
- **black-box testing** — guardrail bypass, context extraction, agentic behavior manipulation
- **disclosure** — responsible, coordinated, with a written fix and regression test where possible

---

## numbers

- **6** confirmed vulnerabilities across production AI codebases
- **20+** instances of the memory→system-role injection pattern mapped
- **2** public credits in maintainer changelogs

---

## links

🔗 [writeups & advisories](https://caprisecurity.github.io/ai-security-writeups/) · [huntr profile](https://huntr.com/users/capri207) · [x / twitter](https://x.com/capri207)

📩 DM for audit engagements.
