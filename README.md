
<img width="2560" height="712" alt="Frame 1710" src="https://github.com/user-attachments/assets/f8de800d-c745-4e12-b07d-90b270263e16" />


# Awesome OpenClaw Resources [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome open source projects, tools, tutorials, podcasts, and content creators for [OpenClaw](https://github.com/openclaw/openclaw), the open-source autonomous AI agent.

Contributions welcome! Read the [contribution guidelines](CONTRIBUTING.md) first.

## Contents

- [Open Source Projects](#open-source-projects)
  - [LLM Routers](#llm-routers)
  - [Observability](#observability)
  - [Hosting Platforms](#hosting-platforms)
  - [Security](#security)
  - [Skills and Plugins](#skills-and-plugins)
- [Tutorials](#tutorials)
- [Podcasts](#podcasts)
- [Content Creators](#content-creators)

## Open Source Projects

### LLM Routers

- [Manifest](https://github.com/mnfst/manifest) - Open source intelligent LLM router. Scores requests across 23 dimensions in under 2ms and routes to the cheapest capable model. Saves up to 70% on API costs.
- [claw-llm-router](https://github.com/donnfelker/claw-llm-router) - Local-only LLM router plugin that classifies prompts and routes to the cheapest capable model.
- [LLMRouter](https://github.com/ulab-uiuc/LLMRouter) - OpenAI-compatible API server bringing intelligent LLM routing to production OpenClaw environments.
- [iblai OpenClaw Router](https://github.com/iblai/iblai-openclaw-router) - Routes every request to the cheapest model that can handle it, claiming 70%+ savings.

### Observability

- [Manifest](https://github.com/mnfst/manifest) - Open source LLM router with built-in observability dashboard. Tracks input tokens, output tokens, cache reads, cost, latency, and model per call.
- [ClaWatch](https://github.com/GENWAY-AI/clawatch) - Real-time monitoring, cost tracking, and smart alerts for OpenClaw agents.
- [ClawMetry](https://github.com/vivekchand/clawmetry) - Real-time observability dashboard with token and cost tracking with daily, weekly, and monthly breakdowns.
- [OpenClaw Dashboard (tugcantopaloglu)](https://github.com/tugcantopaloglu/openclaw-dashboard) - Secure monitoring dashboard with auth, TOTP MFA, cost tracking, live feed, and memory browser.
- [OpenClaw Dashboard (mudrii)](https://github.com/mudrii/openclaw-dashboard) - Zero-dependency command center with cost cards and breakdowns.
- [OpenClaw Langfuse Plugin](https://github.com/MCKRUZ/openclaw-langfuse) - Langfuse LLM observability plugin. Traces every agent turn with sessions, token usage, latency, and cost.
- [Tokscale](https://github.com/junhoyeo/tokscale) - CLI tool tracking token usage across OpenClaw, Claude Code, Cursor, and more, with leaderboard and contribution graphs.
- [OpenClaw Observability Plugin](https://github.com/henrikrexed/openclaw-observability-plugin) - Observability plugin for integrating OpenClaw with monitoring stacks.
- [OpenClaw Studio](https://github.com/grp06/openclaw-studio) - Web dashboard to connect to your Gateway, see agents, manage approvals, and configure jobs.
- [OpenClaw Mission Control](https://github.com/abhi1693/openclaw-mission-control) - Centralized operations and governance platform for running OpenClaw across teams.

### Hosting Platforms

- [ClawHost](https://github.com/bfzli/clawhost) - One-click cloud hosting. Auto-provisions VPS, DNS, SSL, firewall, and OpenClaw install.
- [K8s Operator](https://github.com/openclaw-rocks/k8s-operator) - Kubernetes operator for production-grade OpenClaw deployment with auto-updates, backup/restore, and Prometheus.
- [OpenClaw Docker (khal3d)](https://github.com/khal3d/openclaw) - Docker and Helm chart packaging for running OpenClaw locally or on Kubernetes.
- [OpenClaw Docker (phioranex)](https://github.com/phioranex/openclaw-docker) - Pre-built Docker image that auto-builds daily and checks for new releases every 6 hours.
- [OpenClaw in Docker (ozbillwang)](https://github.com/ozbillwang/openclaw-in-docker) - Practical beginner guide to running OpenClaw safely with Docker.
- [OpenClaw Deploy](https://github.com/eratchev/openclaw-deploy) - Hardened single-VPS deployment with Docker Compose, Caddy TLS, Redis, Python guardrails, and automated S3 backups.
- [OpenClaw Docker (MadeByAdem)](https://github.com/MadeByAdem/openClaw-Docker) - Ready-to-use Docker setup with Chromium support for browser-based skills.

### Security

- [OpenGuardrails](https://github.com/openguardrails/openguardrails) - Real-time defense against prompt injection, data leaks, and dangerous actions.
- [ClawShield](https://github.com/kappa9999/ClawShield) - Security preflight and guardrails. Checks config for risky settings, warns on exposed gateways, protects skills from tampering.
- [SaferClaw](https://github.com/AbraKDobrey/SaferClaw) - Security-hardened deployment kit with locked-down config, sandboxed execution, and VPS deployment scripts.
- [APort Agent Guardrails](https://github.com/aporthq/aport-agent-guardrails) - Pre-action authorization framework with policy evaluation and allow/deny decisions before tools execute.
- [NemoClaw](https://github.com/NVIDIA/NemoClaw) - NVIDIA reference stack for running OpenClaw safely with managed inference and additional security layers.
- [OpenClaw MCP Bridge](https://github.com/freema/openclaw-mcp) - Secure bridge between Claude.ai and self-hosted OpenClaw with OAuth 2.1 authentication and CORS protection.

### Skills and Plugins

- [Manifest](https://github.com/mnfst/manifest) - Open source LLM router and observability plugin. One-command install with `openclaw plugin add manifest`.
- [ClawHub](https://github.com/openclaw/clawhub) - Official skill directory for OpenClaw with 13,700+ community-built skills.
- [Awesome OpenClaw Skills (VoltAgent)](https://github.com/VoltAgent/awesome-openclaw-skills) - 5,400+ skills filtered and categorized from the official registry.
- [Awesome OpenClaw Skills (Sundial)](https://github.com/sundial-org/awesome-openclaw-skills) - Curated top OpenClaw skills sorted by popularity and usefulness.
- [BankrBot Skills](https://github.com/BankrBot/openclaw-skills) - Skill library for crypto trading, DeFi operations, and Polymarket automation.
- [Advanced Skills Library](https://github.com/awiseguy88/openclaw-advanced-skills-library) - 2,510 production-ready skills for AI agent automation.
- [SkillNet](https://github.com/jaebit/skillnet) - Open source platform treating AI skills as shareable packages, like npm for AI capabilities.
- [Box Skill](https://github.com/box-community/openclaw-box-skill) - Integrates Box CLI for authenticated file operations and Box AI workflows.
- [OpenClaw MCP Adapter](https://github.com/androidStern-personal/openclaw-mcp-adapter) - Exposes MCP server tools as native OpenClaw agent tools.
- [OpenClaw MCP Plugin](https://github.com/lunarpulse/openclaw-mcp-plugin) - Connects OpenClaw to any MCP server via Streamable HTTP transport.
- [YouTube Skill](https://github.com/happynocode/openclaw-skill-youtube) - YouTube video transcript extraction and summarization.
- [OpenClaw-RL](https://github.com/Gen-Verse/OpenClaw-RL) - Reinforcement learning framework that turns conversations into training signals for personalized agents.
- [Awesome OpenClaw Agents](https://github.com/mergisi/awesome-openclaw-agents) - 162+ production-ready AI agent templates across 19 categories.

## Tutorials

- [freeCodeCamp Full Tutorial](https://www.freecodecamp.org/news/openclaw-full-tutorial-for-beginners/) - 60-minute video covering zero to autonomous agent deployment with 25+ modules.
- [freeCodeCamp Deploy Guide](https://www.freecodecamp.org/news/how-to-deploy-your-own-24x7-ai-agent-using-openclaw/) - How to deploy a 24/7 AI agent using OpenClaw.
- [Unleashing OpenClaw](https://dev.to/mechcloud_academy/unleashing-openclaw-the-ultimate-guide-to-local-ai-agents-for-developers-in-2026-3k0h) - Architecture, installation, and custom skills development for developers.
- [Build Your First Agent in 30 Minutes](https://dev.to/techfind777/openclaw-tutorial-build-your-first-ai-agent-in-30-minutes-6fl) - Beginner-friendly quick setup guide.
- [Self-Hosting Complete Guide](https://dev.to/miso_clawpod/self-hosting-openclaw-complete-guide-15hn) - End-to-end self-hosting walkthrough from scratch.
- [How to Actually Tame OpenClaw](https://medium.com/activated-thinker/stop-watching-openclaw-install-tutorials-this-is-how-you-actually-tame-it-f3416f5d80bc) - Beyond basic installation. Getting OpenClaw to perform real work without hallucinations.
- [Setting Up Your 24/7 AI Employee](https://travisnicholson.medium.com/openclaw-tutorial-2026-setting-up-your-24-7-ai-employee-step-by-step-guide-39f52a81707a) - Step-by-step guide to an always-on AI employee.
- [OpenClaw with Slack](https://medium.com/@milvusio/step-by-step-guide-to-setting-up-openclaw-previously-clawdbot-moltbot-with-slack-2bc25aed43bd) - Setting up OpenClaw with Slack integration.
- [Complete Guide (Towards AI)](https://pub.towardsai.net/openclaw-complete-guide-setup-tutorial-2026-14dd1ae6d1c2) - Setup, skills, memory, and architecture explained.
- [Cost Optimization Guide (LumaDock)](https://lumadock.com/tutorials/openclaw-cost-optimization-budgeting) - How to reduce OpenClaw API costs by 90%+ with model mixing, caching, and budget alerts.
- [Cut Costs by 95% (Daily Dose of DS)](https://blog.dailydoseofds.com/p/cut-openclaw-costs-by-95) - Three specific changes to cut OpenClaw costs by 95%.
- [Cost Management (LearnOpenClaw)](https://learnopenclaw.com/advanced/cost-management) - Running OpenClaw without going broke. Advanced cost management guide.
- [OpenClaw Cost Optimization (Zen Van Riel)](https://zenvanriel.com/ai-engineer-blog/openclaw-api-cost-optimization-guide/) - Smart model routing and API cost optimization deep-dive.
- [Claw's Newsletter](https://clawsnewsletter.substack.com/) - Weekly deep dives into the OpenClaw ecosystem covering optimization, costs, tooling, and interviews with builders.

## Podcasts

- [Lex Fridman #491 - Peter Steinberger](https://open.spotify.com/episode/0aM69uGff54ewQJzQxZVLf) - "OpenClaw: The Viral AI Agent that Broke the Internet."
- [Hanselminutes #1036](https://hanselminutes.com/1036/the-rise-of-the-claw-with-openclaws-peter-steinberger) - "The Rise of The Claw." Scott Hanselman interviews Peter Steinberger.
- [Bankless - Zero Human Company](https://www.bankless.com/podcast/building-a-million-dollar-zero-human-company-with-openclaw-nat-eliason) - Nat Eliason on building a million-dollar zero-human company with OpenClaw.
- [TWIML - AI Trends 2026](https://twimlai.com/podcast/twimlai/ai-trends-2026-openclaw-agents-reasoning-llms) - Sebastian Raschka on OpenClaw agents, reasoning LLMs, and 2026 trends.
- [IBM Security Intelligence](https://www.ibm.com/think/podcasts/security-intelligence/openclaw-claude-opus-4-6-ai-agent-security) - Where AI agent security is headed with OpenClaw and Claude Opus 4.6.
- [Round Table China](https://podcasts.apple.com/us/podcast/the-openclaw-craze/id793040690?i=1000755046222) - How the OpenClaw craze is transforming China's AI sector.
- [Wall Street Breakfast](https://podcasts.apple.com/us/podcast/openclaws-gamechanger-moment/id1358381502?i=1000755776511) - OpenClaw's game-changer moment from a financial and market perspective.
- [Y Combinator Startup Podcast - Personal AI Agents](https://podcasts.apple.com/us/podcast/openclaw-and-the-future-of-personal-ai-agents/id1236907421?i=1000748675694) - YC's Raphael Schaad interviews Peter Steinberger on local-first agents, memory and data ownership, and whether apps will disappear.
- [The Enterprise AI Show #1075 - OpenClaw Enterprise](https://podcasts.apple.com/us/podcast/openclaw-enterprise-making-ai-agents-safe-for-the/id417826820?i=1000798467694) - Red Hat's Derek Carr and Mrunal Patel on OpenClaw Enterprise and the OpenShell sandbox for running agents at enterprise scale.
- [Chain of Thought #86 - Vincent Koc](https://chainofthought.show/podcast/86-cutting-a-1-27m-ci-bill-by-95-and-unlocking-multiplayer-ai-with-openclaw-chief-architect-v/) - OpenClaw chief architect Vincent Koc on cutting an estimated $1.27M a month in CI compute by 95% and letting a team share the same agents.

## Content Creators

- [freeCodeCamp](https://www.youtube.com/@freecodecamp) - Comprehensive 60-minute beginner tutorial and deployment guides.
- [Fireship](https://www.youtube.com/@Fireship) - Short-form explainer covering OpenClaw's history, architecture, and significance.
- [Oliver Henry](https://gameplaydev.substack.com/p/how-his-openclaw-agent-larry-got) - Created "Larry," an OpenClaw agent that generated 500K+ TikTok views and $714 MRR in 5 days.
- [Avi Chawla](https://blog.dailydoseofds.com/) - Daily Dose of Data Science. Practical OpenClaw cost optimization guides.
- [Zen Van Riel](https://zenvanriel.com/ai-engineer-blog/) - AI engineering blog with OpenClaw cost optimization deep-dives and model routing analysis.
- [Velvet Shark](https://gist.github.com/velvet-shark/b4c6724c391f612c4de4e9a07b0a74b6) - Published prompts for 20 real OpenClaw workflows.
- [ququ123](https://www.ququ123.top/en/2026/02/openclaw-series-conclusion/) - 20-part OpenClaw tutorial series covering beginner to advanced topics.
- [Shane Collins](https://medium.com/activated-thinker/) - Activated Thinker. Practical Medium articles on getting real work done with OpenClaw.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, [Seb Conejo](https://github.com/SebConejo) has waived all copyright and related or neighboring rights to this work.

