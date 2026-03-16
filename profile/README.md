# Madness Lab AI

We build practical AI tools for indie hackers and solo founders.

## Projects

### [vLaunch](https://github.com/madnesslabai-ai/vlaunch)

[![CI](https://github.com/madnesslabai-ai/vlaunch/actions/workflows/ci.yml/badge.svg)](https://github.com/madnesslabai-ai/vlaunch/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GitHub release](https://img.shields.io/github/v/release/madnesslabai-ai/vlaunch)](https://github.com/madnesslabai-ai/vlaunch/releases)

Agent-first CLI for generating, reviewing, and refining launch assets with deterministic and AI-enhanced workflows.

**3 inputs** (URL, description, audience) &rarr; **8 launch-ready assets** (positioning, Product Hunt draft, Medium post, routing plan, directory listings, affiliate copy, checklist) + consistency report + refinement plan.

- Deterministic baseline — no API key needed
- AI-enhanced mode via Anthropic Claude (`--ai`)
- Cross-asset consistency checker and review planner
- 110 unit tests, CI on Node 18/20/22

```bash
npx vlaunch run --url "https://yourproject.com" --description "A tool that does X" --audience "indie hackers"
```

[Get started &rarr;](https://github.com/madnesslabai-ai/vlaunch)
