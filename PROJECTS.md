# Public project guide

This is the navigation guide for [Deepak Prashad Shukla's public GitHub portfolio](https://github.com/deepakprashadshukla). The software repositories are canonical. Private business repositories are deliberately excluded.

| Goal | Start with | What it does not do |
| --- | --- | --- |
| Discover editorial requests or podcast invitations | [Bluesky PR Monitor](https://github.com/deepakprashadshukla/bluesky-pr-monitor) | Does not send pitches, guess addresses, or guarantee complete historical network coverage. |
| Evaluate a chatbot with repeatable cases | [PIP Chatbot Evaluation Kit](https://github.com/deepakprashadshukla/pip-chatbot-eval-kit) | Does not execute a vendor chatbot or certify its performance. |
| Compare annual heating cost scenarios | [UK Heating Cost Sensitivity](https://github.com/deepakprashadshukla/uk-heating-cost-sensitivity) | Does not size equipment, fetch current tariffs or include all installation and running costs. |

## Bluesky PR Monitor

- [Installable GitHub release v0.1.1](https://github.com/deepakprashadshukla/bluesky-pr-monitor/releases/tag/v0.1.1).
- [MCP configuration](https://github.com/deepakprashadshukla/bluesky-pr-monitor/blob/main/docs/MCP.md).
- [Live verification and limits](https://github.com/deepakprashadshukla/bluesky-pr-monitor/blob/main/LIVE_VERIFICATION.md).
- [Prompt recipes](https://github.com/deepakprashadshukla/bluesky-pr-monitor/blob/main/PROMPTS.md).
- [Glama directory listing](https://glama.ai/mcp/servers/deepakprashadshukla/bluesky-pr-monitor) and [accepted Awesome MCP Servers submission](https://github.com/AIAnytime/Awesome-MCP-Servers/pull/886).

Public feeds and bounded live sampling can work without credentials. Indexed search may require your own authorised Bluesky account. This is read-only discovery, not an outreach system. The project is MIT licensed.

## PIP Chatbot Evaluation Kit

```bash
git clone --branch v1.1.0 https://github.com/deepakprashadshukla/pip-chatbot-eval-kit.git
cd pip-chatbot-eval-kit
npm test
node cli.mjs validate
node scorecard.mjs template > my-review.json
node scorecard.mjs summarize my-review.json
```

Node.js 20+. The manual scorecard has 28 fictional benchmark cases; the separate original corpus has 100. Code is MIT licensed; the fictional data retains the stated evaluation-with-attribution terms. Keep real evaluation records private. Use the repository or published GitHub source release; check registry availability before attempting an npm registry install. The [remote MCP documentation](https://mcp.chatbotpricing.com/) describes four read-only tools. The [26 November 2026 registry publishing workflow](https://github.com/deepakprashadshukla/pip-chatbot-eval-kit/actions/runs/45838762594) verified the remote service and reported a successful official MCP Registry submission; consult the live registry for its current availability. Try the [browser benchmark workbench](https://chatbotpricing.com/lab/website-chatbot-benchmark/) without installing the toolkit.

## UK Heating Cost Sensitivity

```bash
git clone --branch v0.2.0 https://github.com/deepakprashadshukla/uk-heating-cost-sensitivity.git
cd uk-heating-cost-sensitivity
python heating_cost.py --heat-kwh 10000 --electric-pence 26.32 --gas-pence 7.97 --compare-cop 2 --compare-cop 3 --compare-cop 4 --json
```

The supplied tariffs are illustrative, not live quotes. The model compares useful heat demand and separates reduced-demand zoning from conversion efficiency. See the [README](https://github.com/deepakprashadshukla/uk-heating-cost-sensitivity#readme) for assumptions and formulas. MIT licensed.

## Community reference

[Awesome Remote MCP Servers](https://github.com/deepakprashadshukla/awesome-remote-mcp-servers) is a fork of a third-party community project; the upstream authors retain attribution. It is not included in the original software portfolio.

## Contributing

Choose the repository closest to your problem and open a reproducible issue or focused pull request. Keep credentials, private business data and identifiable customer records out of public issues and examples. Review the project-specific licence and safety guidance.
