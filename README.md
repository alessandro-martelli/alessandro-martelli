## Alessandro Martelli

I build AI automation systems and agents, and I keep them running. Operations background: three years running construction projects under regulatory pressure, which is where I learned that most solutions do not survive contact with real work.

In February 2026 I had built nothing. Since then: 390+ commits across 30+ projects, one multi-agent system handed over to an external AI engineer, and an email automation that has run in production twice a day since June.

Milan, Italy. Currently finishing a BA at IULM with a thesis on designing and validating AI agent systems. [LinkedIn](https://linkedin.com/in/alessandro-martelli-ai)

---

### What I have built

| What | What it shows | Status | Code |
|---|---|---|---|
| **[content-knowledge-mcp](https://github.com/alessandro-martelli/content-knowledge-mcp)** · an MCP server that gives content agents a company's editorial rules, with no vector database and an ID on every rule so each agent proposal stays auditable | I write code and can defend an architecture decision | working | public |
| **Multi-agent visual content system** · four subagents that take an approved caption to a validated design over a template library, with an acceptance suite whose pass conditions were written before the runs | I design multi-agent systems and evaluate them instead of demoing them | working | private: employer work |
| **Email digest in production** · runs twice a day since June with a failure alarm that reports instead of dying quietly. When the model provider deprecated the model without notice, that alarm caught it and the fix shipped verified | I maintain things, incidents included | working, in production | private: company mailbox |
| **[calendar-voice-agent](https://github.com/alessandro-martelli/calendar-voice-agent)** · answers the phone, checks real calendar availability mid-call, books a tentative slot a human confirms | I integrate systems and put the human in the right place | working prototype | public |
| **[claude-code-harness](https://github.com/alessandro-martelli/claude-code-harness)** · the governed development environment I work inside: hooks that enforce rules the model cannot skip, a subagent whose mandate is too narrow to drift, a checkpoint on a hidden git ref, a recurring audit | I do not just use the tools, I build the ones I am missing | working | public, generic half |
| **[atmos](https://github.com/alessandro-martelli/atmos)** · a weather app in vanilla JS with a hand-written nowcast engine, 343 tests | I can write and test a real front end without a framework | working, still growing | public |

Status labels mean what they say. Nothing here is called finished when it is not.

---

**Stack:** Python · JavaScript · n8n · MCP (Model Context Protocol) · Claude API · Google Apps Script · Docker · FastMCP · Vapi

**Working on:** a thesis on AI agents and workflow automation, and the parts of the systems above that are not done yet.
