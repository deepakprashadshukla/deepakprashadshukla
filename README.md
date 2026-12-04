# Deepak Prashad Shukla

**Founder, Pearl Lemon Group · Open-source AI, search and business intelligence**

I build and share small, practical tools drawn from the problems we encounter running a group of businesses: finding useful information, evaluating AI systems, and making operational decisions with transparent evidence.

[Personal website](https://deepakshukla.com/) · [Pearl Lemon](https://pearllemon.com/) · [Public projects](https://github.com/deepakprashadshukla?tab=repositories&type=public)

## Start here: tools you can actually run

| Project | Try it | Engineering |
| --- | --- | --- |
| [**Bluesky PR Monitor**](https://github.com/deepakprashadshukla/bluesky-pr-monitor) | Discover public editorial requests and podcast opportunities. Filter for expressly invited email replies. | Python CLI · local MCP · public feeds · Jetstream · [release](https://github.com/deepakprashadshukla/bluesky-pr-monitor/releases/tag/v0.1.1) · [![CI](https://github.com/deepakprashadshukla/bluesky-pr-monitor/actions/workflows/tests.yml/badge.svg)](https://github.com/deepakprashadshukla/bluesky-pr-monitor/actions/workflows/tests.yml) |
| [**PIP Chatbot Evaluation Kit**](https://github.com/deepakprashadshukla/pip-chatbot-eval-kit) | Inspect 100 synthetic chatbot cases and record manual results against a separate 28-case website benchmark. | Node.js · fictional test fixtures · read-only MCP · [release](https://github.com/deepakprashadshukla/pip-chatbot-eval-kit/releases/tag/v1.1.0) · [![CI](https://github.com/deepakprashadshukla/pip-chatbot-eval-kit/actions/workflows/tests.yml/badge.svg)](https://github.com/deepakprashadshukla/pip-chatbot-eval-kit/actions/workflows/tests.yml) |
| [**UK Heating Cost Sensitivity**](https://github.com/deepakprashadshukla/uk-heating-cost-sensitivity) | Compare heating costs under user-supplied tariffs, useful heat demand and heat-pump COP. | Dependency-free Python · JSON results · mathematical sensitivity model · [release](https://github.com/deepakprashadshukla/uk-heating-cost-sensitivity/releases/tag/v0.2.0) · [![CI](https://github.com/deepakprashadshukla/uk-heating-cost-sensitivity/actions/workflows/tests.yml/badge.svg)](https://github.com/deepakprashadshukla/uk-heating-cost-sensitivity/actions/workflows/tests.yml) |

These are early public projects, not claims of large adoption or independent vendor ratings. The [project guide](PROJECTS.md) explains the installation paths, scope and limitations.

### A one-minute example

Use Python 3.10+ and Git to install the tested Bluesky alpha release:

```bash
python -m pip install "git+https://github.com/deepakprashadshukla/bluesky-pr-monitor.git@v0.1.1"
bluesky-pr-monitor --demo
bluesky-pr-monitor --source feeds --query '#journorequest' --email-only
```

The demo is synthetic. Live feed searches cover selected public accounts; zero matching requests is a valid result, not a transport failure. Full indexed historical search may require an authorised account. The [verification report](https://github.com/deepakprashadshukla/bluesky-pr-monitor/blob/main/LIVE_VERIFICATION.md) records real endpoint and MCP tests.

## How I approach public software

- **Useful first:** solve a concrete problem and make the result easy to reproduce.
- **Evidence over claims:** distinguish fixtures, successful API calls, human-reviewed results and verified outcomes.
- **Privacy by default:** keep customer data, credentials and internal systems private; prefer read-only interfaces.
- **Maintainable by design:** small tools, clear assumptions, versioned releases and regression tests.

I am especially interested in MCP integrations, AI evaluation, search and discovery, and practical models for business decisions.

## Community

[Awesome Remote MCP Servers](https://github.com/deepakprashadshukla/awesome-remote-mcp-servers) is my fork of an upstream community directory, not an original project. I keep upstream attribution intact.

If you try a tool, a reproducible issue or thoughtful pull request is more useful than a vanity metric. Please keep bug reports free of secrets, private data and raw contact lists. Each project carries its own licence and reuse terms.

---

**Built from business problems. Shared for developers and operators.**
