# Deepak Prashad Shukla

**Founder, Pearl Lemon Group · Open-source tools for practical AI and business intelligence**

I run a group of businesses spanning digital marketing, software and professional services. This is where I share reusable tools and experiments drawn from real operational problems — with an emphasis on useful software, reproducible tests and transparent limitations.

[Personal website](https://deepakshukla.com/) · [Pearl Lemon](https://pearllemon.com/) · [Public repositories](https://github.com/deepakprashadshukla?tab=repositories&type=public)

## Featured open-source projects

| Project | What you can do with it |
| --- | --- |
| [**Bluesky PR Monitor**](https://github.com/deepakprashadshukla/bluesky-pr-monitor) | Discover public journalist requests, podcast invitations and relevant conversations using a Python CLI or MCP client. Includes optional filtering for explicitly invited email replies, source coverage and live test evidence. |
| [**PIP Chatbot Evaluation Kit**](https://github.com/deepakprashadshukla/pip-chatbot-eval-kit) | Evaluate chatbot behaviour against 100 synthetic cases. Run the dependency-free Node.js toolkit or use the documented read-only MCP service. Synthetic fixtures, not a measured vendor ranking. |
| [**UK Heating Cost Sensitivity**](https://github.com/deepakprashadshukla/uk-heating-cost-sensitivity) | Compare useful heat demand, tariffs, heat-pump COP and occupied-zone assumptions using a dependency-free Python calculator. |

**Ecosystem reference:** [Awesome Remote MCP Servers](https://github.com/deepakprashadshukla/awesome-remote-mcp-servers) is my fork of an upstream community list of hosted MCP tools, not an original project.

## What I am exploring

- **AI agents and MCP:** useful, narrowly scoped interfaces to real tools and data.
- **Search and discovery:** transparent, source-linked research and media monitoring.
- **Evaluation and evidence:** synthetic test cases, reproducible examples and honest reporting of failure modes.
- **Business intelligence:** practical models that make operational decisions easier to understand.

## Try something in five minutes

```bash
git clone https://github.com/deepakprashadshukla/bluesky-pr-monitor.git
cd bluesky-pr-monitor
python monitor.py --demo
python monitor.py --source feeds --query '#journorequest' --hours 48
```

The demo uses synthetic data. Public feed mode reads selected public accounts; it does not claim complete network-wide search. The [live verification report](https://github.com/deepakprashadshukla/bluesky-pr-monitor/blob/main/LIVE_VERIFICATION.md) documents what actually worked, including the limits of unauthenticated indexed search.

## Working principles

Publish the useful, reusable part. Keep private customer data and credentials private. Prefer documented public interfaces, minimal dependencies and read-only defaults. Test actual integrations rather than relying solely on mock success. Make uncertainty explicit.

If you try a tool and find a problem, open an issue on its repository with a reproducible example. Thoughtful feedback, fixes and contributions are welcome. Each repository carries its own licence and reuse terms.

---

**Built from business problems. Shared for developers and operators.**
