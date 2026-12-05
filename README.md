# Deepak Prashad Shukla

**Founder, Pearl Lemon Group · AI agents, search and practical open-source software**

Running a group of businesses involves an astonishing number of spreadsheets, repetitive searches and things that ought to take five minutes but somehow take an afternoon. This is where I share small tools that tackle those problems.

I am particularly interested in making AI agents useful outside a demo: finding information, testing the answers they give, and making their results reproducible.

[Personal site](https://deepakshukla.com/) · [Pearl Lemon](https://pearllemon.com/) · [Project guide](PROJECTS.md)

## Three things to try

| Project | Start here |
| --- | --- |
| [**Bluesky PR Monitor**](https://github.com/deepakprashadshukla/bluesky-pr-monitor) | Find journalist requests, podcast invitations and public conversations. Python CLI and local MCP, with anonymous access to selected feeds. [Prompt recipes](https://github.com/deepakprashadshukla/bluesky-pr-monitor/blob/main/PROMPTS.md) · [Glama listing](https://glama.ai/mcp/servers/deepakprashadshukla/bluesky-pr-monitor) |
| [**PIP Chatbot Evaluation Kit**](https://github.com/deepakprashadshukla/pip-chatbot-eval-kit) | Put a chatbot through 100 fictional test cases or work through a separate 28-case manual benchmark. Node.js, read-only remote MCP and a [browser workbench](https://chatbotpricing.com/lab/website-chatbot-benchmark/). |
| [**UK Heating Cost Sensitivity**](https://github.com/deepakprashadshukla/uk-heating-cost-sensitivity) | Compare heating costs using your own assumptions instead of somebody else's sales pitch. Dependency-free Python and an [interactive calculator](https://infraredheatinginstallers.co.uk/tools/running-cost-calculator). |

## Try a tool in a minute

Python 3.10+ and Git:

```bash
python -m pip install "git+https://github.com/deepakprashadshukla/bluesky-pr-monitor.git@v0.1.1"
bluesky-pr-monitor --demo --format markdown
bluesky-pr-monitor --source feeds --query '#journorequest' --email-only
```

The first command after installation uses synthetic examples; the second queries selected public feeds. Finding nothing is a perfectly valid result. For historical network-wide search you may need your own authorised account. [See the live test evidence](https://github.com/deepakprashadshukla/bluesky-pr-monitor/blob/main/LIVE_VERIFICATION.md).

## Releases and tests

| Release | Automated tests |
| --- | --- |
| [Bluesky PR Monitor v0.1.1](https://github.com/deepakprashadshukla/bluesky-pr-monitor/releases/tag/v0.1.1) | [![CI](https://github.com/deepakprashadshukla/bluesky-pr-monitor/actions/workflows/tests.yml/badge.svg)](https://github.com/deepakprashadshukla/bluesky-pr-monitor/actions/workflows/tests.yml) |
| [PIP Chatbot Evaluation Kit v1.1.0](https://github.com/deepakprashadshukla/pip-chatbot-eval-kit/releases/tag/v1.1.0) | [![CI](https://github.com/deepakprashadshukla/pip-chatbot-eval-kit/actions/workflows/tests.yml/badge.svg)](https://github.com/deepakprashadshukla/pip-chatbot-eval-kit/actions/workflows/tests.yml) |
| [UK Heating Cost Sensitivity v0.2.0](https://github.com/deepakprashadshukla/uk-heating-cost-sensitivity/releases/tag/v0.2.0) | [![CI](https://github.com/deepakprashadshukla/uk-heating-cost-sensitivity/actions/workflows/tests.yml/badge.svg)](https://github.com/deepakprashadshukla/uk-heating-cost-sensitivity/actions/workflows/tests.yml) |

These are early public projects, with documented assumptions and limitations. The [project guide](PROJECTS.md) covers installation and scope. Client data, credentials and internal systems stay private.

## Open-source community

The Bluesky monitor was [added to Awesome MCP Servers](https://github.com/AIAnytime/Awesome-MCP-Servers/pull/886) on 4 December 2026. My [Awesome Remote MCP Servers fork](https://github.com/deepakprashadshukla/awesome-remote-mcp-servers) follows an upstream community directory; it is not an original project.

If something breaks, I'd much rather hear about it than have it quietly fail for the next person. Open a reproducible issue or a focused pull request in the relevant repository. Please use redacted examples rather than private data, secrets or contact lists.

If these are your kinds of problems too, feel free to follow along.
