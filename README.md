# Operations Intelligence

AI-powered operational excellence platform - Your Fractional COO.

## Features

- **Process Analytics**: Analyze process efficiency, identify bottlenecks, optimize cycle times
- **KPI Benchmarking**: Compare operational metrics against industry standards
- **Capacity Planning**: Forecast demand, allocate resources, plan capacity
- **Risk Assessment**: Multi-dimensional operational risk classification
- **AI Consultation**: Claude-powered COO consultant for instant advice

## Tech Stack

- **Backend**: Flask, SQLAlchemy, PostgreSQL
- **AI**: Anthropic Claude API
- **Frontend**: Bootstrap 5, Vanilla JS
- **Deployment**: Render

## Quick Start

```bash
# Install dependencies
pip install -r requirements.txt

# Set environment variables
# ANTHROPIC_API_KEY is the shared key (see "LLM API key" below)
export ANTHROPIC_API_KEY=$(az keyvault secret show --vault-name kv-demo-apps-shared --name Demo-Apps-Share-API-Key --subscription "Demo Apps" --query value -o tsv)
export SECRET_KEY=your-secret-key

# Run locally
python web/app.py
```

## Deployment

Deploy to Render using the included `render.yaml` blueprint.

## LLM API key

The app reads `ANTHROPIC_API_KEY`. The key is optional: without it the AI assistant is disabled and the chat returns a "not available" message. All apps share one key, stored as the secret `Demo-Apps-Share-API-Key` in Azure Key Vault `kv-demo-apps-shared` (subscription "Demo Apps", resource group `rg-demo-apps-shared`). Fetch it with:

```bash
az keyvault secret show --vault-name kv-demo-apps-shared --name Demo-Apps-Share-API-Key --subscription "Demo Apps" --query value -o tsv
```

On Render, set `ANTHROPIC_API_KEY` in the dashboard to that value. The model is `claude-sonnet-5-5` (Claude Sonnet 5.5), set in `src/ai_core/claude_client.py`.

## Part of Fractional C-Suite

This is the COO product in the Fractional C-Suite series:
- **CFO**: Cash Flow Intelligence
- **CTO**: App Rationalization Pro
- **COO**: Operations Intelligence (this project)
- **CSO**: AI Practice Platform

## License

Proprietary - Patriot Tech Systems Consulting LLC
