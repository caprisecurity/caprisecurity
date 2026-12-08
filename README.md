<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=ff2e8a&height=200&section=header&text=capri&fontSize=80&fontColor=ffffff&fontAlignY=38&desc=AI%20Security%20Research&descAlignY=58&descSize=20&animation=fadeIn" width="100%"/>

[![X](https://img.shields.io/badge/@capri207-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/capri207)
[![Site](https://img.shields.io/badge/writeups-ff2e8a?style=for-the-badge&logo=githubpages&logoColor=white)](https://caprisecurity.github.io/ai-security-writeups/)
[![Huntr](https://img.shields.io/badge/huntr-1a1a2e?style=for-the-badge&logo=bugcrowd&logoColor=white)](https://huntr.com/users/capri207)

</div>

---

```
red-teaming LLMs, RAG pipelines & autonomous agents
finding attack surfaces that ship before anyone audits them
```

---

## 🔴 confirmed findings

| target | vulnerability | status |
|--------|--------------|--------|
| [AgentFlow](https://github.com/PHclaw/agentflow) | Eval injection via LLM tool call — arbitrary code execution (CWE-95) | ✅ fixed · credited |
| [sap-data-mcp](https://github.com/w1ccc/sap-data-mcp/pull/4) | Incomplete blocklist — SAP secret tables readable with no extra auth | ✅ fixed · PR merged |
| [NexusDesk](https://www.nexusdesk.ai) | Customer memory injected unescaped into system-role message | 🔄 fix in progress |
| [ai-real-estate-assistant](https://github.com/AleksNeStu/ai-real-estate-assistant) | BOLA on lead routes + public capture endpoint writing cross-account | ✅ fixed · credited |
| concilium/web-server (×2) | Path traversal — arbitrary file read | ✅ fixed |
| concilium/server | Open redirect — unvalidated target | ✅ fixed |

> **pattern mapped across 20+ repos:** user-controlled memory injected unescaped into system-role messages — the most common unaudited attack surface in LLM agent codebases right now.

---

## ⚡ what i test

```python
attack_surface = [
    "prompt injection via processed documents (indirect)",
    "user memory → system-role privilege escalation",
    "tool-call hijacking in agentic pipelines",
    "guardrail bypass (multi-turn, encoding, fragmentation)",
    "path traversal / BOLA in AI backend routes",
    "eval injection via LLM-generated code",
]
```

---

## 📊 stats

<div align="center">

![](https://img.shields.io/badge/confirmed%20vulns-6-ff2e8a?style=flat-square&labelColor=0e0e13)
![](https://img.shields.io/badge/pattern%20instances%20mapped-20%2B-ff2e8a?style=flat-square&labelColor=0e0e13)
![](https://img.shields.io/badge/public%20credits-2-ff2e8a?style=flat-square&labelColor=0e0e13)
![](https://img.shields.io/badge/repos%20audited-6-ff2e8a?style=flat-square&labelColor=0e0e13)

</div>

---

## 🧠 method

Static code audit → trace the full data flow from **user input** to **system prompt**.  
No black-box guessing. Read the code, find the chain, prove the exploit, propose the fix.

Responsible disclosure only. Written report + regression test where possible.

---

<div align="center">

📩 **DM for audit engagements**

<img src="https://capsule-render.vercel.app/api?type=waving&color=ff2e8a&height=100&section=footer" width="100%"/>

</div>
