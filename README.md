<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=220&section=header&text=capri&fontSize=90&fontColor=ff2e8a&fontAlignY=38&desc=AI%20Security%20Research&descAlignY=58&descSize=22&animation=fadeIn" width="100%"/>

<a href="https://x.com/capri207"><img src="https://img.shields.io/badge/@capri207-000000?style=for-the-badge&logo=x&logoColor=white"/></a>
<a href="https://caprisecurity.github.io/ai-security-writeups/"><img src="https://img.shields.io/badge/writeups-ff2e8a?style=for-the-badge&logo=githubpages&logoColor=white"/></a>
<a href="https://huntr.com/users/capri207"><img src="https://img.shields.io/badge/huntr-1a1a2e?style=for-the-badge&logo=bugcrowd&logoColor=white"/></a>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=IBM+Plex+Mono&size=16&duration=3000&pause=1000&color=FF2E8A&center=true&vCenter=true&multiline=true&width=600&height=70&lines=red-teaming+LLMs%2C+RAG+%26+autonomous+agents;finding+attack+surfaces+before+anyone+audits+them" alt="Typing SVG"/>

</div>

---

<div align="center">

```
  ██████╗ █████╗ ██████╗ ██████╗ ██╗
 ██╔════╝██╔══██╗██╔══██╗██╔══██╗██║
 ██║     ███████║██████╔╝██████╔╝██║
 ██║     ██╔══██║██╔═══╝ ██╔══██╗██║
 ╚██████╗██║  ██║██║     ██║  ██║██║
  ╚═════╝╚═╝  ╚═╝╚═╝     ╚═╝  ╚═╝╚═╝
```

</div>

---

## `> confirmed findings`

| 🎯 target | 🔍 vulnerability | 🏁 status |
|-----------|-----------------|-----------|
| [**AgentFlow**](https://github.com/PHclaw/agentflow) | Eval injection via LLM tool call — arbitrary code execution (CWE-95) | ✅ fixed · **credited** |
| [**sap-data-mcp**](https://github.com/w1ccc/sap-data-mcp/pull/4) | Incomplete blocklist — SAP SECSTORE & SAPUSER readable with no auth | ✅ fixed · PR merged |
| [**NexusDesk**](https://www.nexusdesk.ai) | Customer memory injected unescaped into system-role message | 🔄 fix in progress |
| [**ai-real-estate-assistant**](https://github.com/AleksNeStu/ai-real-estate-assistant) | BOLA on lead routes + public capture endpoint writing cross-account | ✅ fixed · **credited** |
| **concilium/web-server** (×2) | Path traversal — arbitrary file read via `../` sequences | ✅ fixed |
| **concilium/server** | Open redirect — unvalidated target parameter | ✅ fixed |

<div align="center">

> 🧬 **pattern mapped across 20+ repos:** user-controlled memory injected unescaped into system-role messages  
> the most widespread unaudited attack surface in LLM agent codebases today

</div>

---

## `> attack surface`

<div align="center">

```python
class CapriResearch:
    
    targets = [
        "LLM agents with tool access",
        "RAG pipelines with external data ingestion", 
        "multi-agent frameworks (CrewAI, AutoGPT, ...)",
        "MCP servers with file/command access",
        "AI SaaS with memory / personalization",
    ]
    
    techniques = [
        "indirect prompt injection via processed documents",
        "user memory → system-role privilege escalation",  # 20+ instances found
        "tool-call hijacking in agentic pipelines",
        "guardrail bypass: multi-turn / encoding / fragmentation",
        "path traversal & BOLA in AI backend routes",
        "eval injection via LLM-generated code (CWE-95)",
    ]
    
    method = "static code audit → trace full data flow → prove exploit → propose fix"
```

</div>

---

## `> stats`

<div align="center">

![](https://img.shields.io/badge/confirmed%20vulns-6-ff2e8a?style=flat-square&labelColor=0d1117&logo=shield&logoColor=ff2e8a)
![](https://img.shields.io/badge/pattern%20instances-20%2B-ff2e8a?style=flat-square&labelColor=0d1117)
![](https://img.shields.io/badge/public%20credits-2-ff2e8a?style=flat-square&labelColor=0d1117)
![](https://img.shields.io/badge/repos%20audited-6-ff2e8a?style=flat-square&labelColor=0d1117)
![](https://img.shields.io/badge/disclosure-responsible-39ffb0?style=flat-square&labelColor=0d1117)

<br/>

<img src="https://github-readme-stats.vercel.app/api?username=caprisecurity&show_icons=true&theme=radical&bg_color=0d1117&border_color=ff2e8a&title_color=ff2e8a&icon_color=ff2e8a&text_color=ffffff" height="150"/>

</div>

---

<div align="center">

📩 **available for audit engagements** · DM on X or email via writeups site

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=120&section=footer" width="100%"/>

</div>
