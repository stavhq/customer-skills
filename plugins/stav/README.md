# Stav

Skills for building on Stav AI, the EU-sovereign inference platform.

This plugin gives your agent two things:

- **The Stav MCP server** (`https://stav.ai/mcp`). Your agent can find models that
  fit a task and a data policy, set where requests may run, create API keys
  with spend caps, and see what each model and key costs.
- **The Stav skills**, which tell your agent how to do those jobs well.

## Set up

1. Install the plugin from your agent's plugin marketplace.
2. The first time your agent calls a Stav tool, sign in to Stav in your
   browser. You need a Stav account: https://stav.ai.

There is nothing else to configure: no API key goes in a file. Your agent
creates keys for your code through the MCP server, with your approval.

## Try

- "Where did my Stav credits go this month, and what could be cheaper?"
- "Find me a model that runs in the EU for answering support email."
- "Move this app's OpenAI calls onto Stav."
- "Make sure my workspace only uses providers in the EEA with zero data retention."

## Skills

- `cost-review`
- `find-a-model`
- `move-to-stav`
- `set-policy`

## Links

- Docs: https://stav.ai/docs/getting-started/agent-setup
- Privacy: https://stav.ai/legal/privacy
- Terms: https://stav.ai/legal/terms
- Support: support@stav.ai
