<div align="center">

<a href="https://caprisecurity.github.io/ai-security-writeups/">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0d0d,50:1a001a,100:ff2e8a&height=240&section=header&text=CAPRI&fontSize=100&fontColor=ff2e8a&fontAlignY=40&desc=AI%20%2F%20LLM%20Security%20Research&descAlignY=60&descSize=18&descColor=cc99bb&animation=fadeIn&stroke=ff2e8a&strokeWidth=1" width="100%"/>
</a>

<img src="https://readme-typing-svg.demolab.com?font=Share+Tech+Mono&size=15&duration=2500&pause=800&color=FF2E8A&center=true&vCenter=true&multiline=true&width=620&height=80&lines=%5BSYSTEM%5D+scanning+LLM+attack+surface...;%5BFOUND%5D+6+confirmed+vulnerabilities;%5BSTATUS%5D+offensive+testing+before+anyone+else" alt="Typing SVG"/>

<br/>

<a href="https://caprisecurity.github.io/ai-security-writeups/"><img src="https://img.shields.io/badge/🌐_WRITEUPS-ff2e8a?style=for-the-badge&logoColor=white&labelColor=1a001a"/></a>
<a href="https://x.com/capri207"><img src="https://img.shields.io/badge/𝕏_@capri207-000000?style=for-the-badge&logo=x&logoColor=white&labelColor=111111"/></a>
<a href="https://huntr.com/users/capri207"><img src="https://img.shields.io/badge/🐛_HUNTR-1a001a?style=for-the-badge&logoColor=white&labelColor=1a001a&color=ff2e8a"/></a>
<a href="https://caprisecurity.github.io/ai-security-writeups/agent-breaker-lakera.html"><img src="https://img.shields.io/badge/🎮_AGENT_BREAKER-39ffb0?style=for-the-badge&logoColor=black&labelColor=001a0d&color=39ffb0"/></a>

</div>

<br/>

```
╔══════════════════════════════════════════════════════════════╗
║  red-teaming LLMs, RAG pipelines & autonomous agents         ║
║  static code audits · prompt injection · tool-call hijack    ║
║  finding attack surfaces that ship before anyone audits them ║
╚══════════════════════════════════════════════════════════════╝
```

---

## `❯ findings`

| target | vuln | impact | status |
|--------|------|--------|--------|
| [**AgentFlow**](https://github.com/PHclaw/agentflow) | Eval injection via LLM tool call | Arbitrary code execution (CWE-95) | ✅ **credited** |
| [**sap-data-mcp**](https://github.com/w1ccc/sap-data-mcp/pull/4) | Incomplete blocklist on SAP tables | SECSTORE + SAPUSER readable | ✅ PR merged |
| [**ai-real-estate-assistant**](https://github.com/AleksNeStu/ai-real-estate-assistant) | BOLA on lead routes | Cross-account read/write | ✅ **credited** |
| [**NexusDesk**](https://www.nexusdesk.ai) | Customer memory → system role | Persistent privilege escalation | 🔄 in progress |
| [**concilium/web-server**](https://caprisecurity.github.io/ai-security-writeups/opensource.html) ×2 | Path traversal | Arbitrary file read | ✅ fixed |
| [**concilium/server**](https://caprisecurity.github.io/ai-security-writeups/opensource.html) | Open redirect | Unvalidated target | ✅ fixed |

> `[!]` **pattern tracked across 20+ repos** — user memory injected into system-role with no trust label  
> the most widespread unaudited class in LLM agent codebases

---

## `❯ techniques`

```python
attack_surface = {
    "indirect_injection":   "payload hidden in documents the agent processes",
    "memory_escalation":    "user data promoted to system-role authority",   # 20+ repos
    "tool_hijacking":       "agent redirected to attacker-controlled calls",
    "guardrail_bypass":     "multi-turn / encoding / fragmentation / persona",
    "eval_injection":       "LLM-generated code executed unsandboxed (CWE-95)",
    "path_traversal":       "../ sequences in file-handling AI backends",
}

method = "read the code → trace the chain → prove it → fix it"
```

---

## `❯ stats`

<div align="center">

[![vulns](https://img.shields.io/badge/confirmed_vulns-6-ff2e8a?style=flat-square&labelColor=0d0d0d)](https://caprisecurity.github.io/ai-security-writeups/opensource.html)
[![pattern](https://img.shields.io/badge/memory→system_pattern-20%2B_repos-ff2e8a?style=flat-square&labelColor=0d0d0d)](https://caprisecurity.github.io/ai-security-writeups/opensource.html)
[![credits](https://img.shields.io/badge/public_credits-2-ff2e8a?style=flat-square&labelColor=0d0d0d)](https://caprisecurity.github.io/ai-security-writeups/opensource.html)
[![disclosure](https://img.shields.io/badge/disclosure-responsible-39ffb0?style=flat-square&labelColor=0d0d0d)](https://caprisecurity.github.io/ai-security-writeups/)

<br/>

<a href="https://caprisecurity.github.io/ai-security-writeups/">
<img src="https://github-readme-stats.vercel.app/api?username=caprisecurity&show_icons=true&theme=radical&bg_color=0d0d0d&border_color=ff2e8a&title_color=ff2e8a&icon_color=ff2e8a&text_color=cc99bb&ring_color=ff2e8a" height="140"/>
</a>

</div>

---

<div align="center">

**`📩 DM for audit engagements`**

<a href="https://caprisecurity.github.io/ai-security-writeups/">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:ff2e8a,50:1a001a,100:0d0d0d&height=120&section=footer" width="100%"/>
</a>

</div>
