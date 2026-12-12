# B2B Lead Qualification & Sales Outreach Agent

A multi-tenant AI sales agent built with the **Google Gemini API (`google-genai`)** that you can customize and deploy for B2B client companies.

## What It Automates

1. **Inbound Lead Qualification (ICP + BANT)**: Scores incoming leads (`0–100`), assigns a tier (`HOT`, `WARM`, `COLD`), extracts buying signals, gaps/risks, and recommends the next CRM action.
2. **Multi-Turn Tool Calling**: Looks up existing CRM history, searches matching client case studies, checks qualification rules, and schedules follow-up reminders.
3. **Personalized Multi-Channel Outreach**: Generates a tailored first-touch email, LinkedIn DM, and a 3-step follow-up cadence matched to the client company's voice and ICP — held in a **human-in-the-loop approval queue** before dispatch or CRM webhook sync.
4. **Multi-Tenant Client Profiles**: Add a new client company in minutes by dropping a YAML file into `clients/`.

## Quick Start

```powershell
# 1. Install dependencies
uv sync --extra dev

# 2. Configure API key (optional — works in offline demo mode if omitted)
$env:GEMINI_API_KEY="your-api-key"

# 3. Run the web dashboard & webhook API
uv run uvicorn b2b_lead_agent.api:app --reload --port 8000

# 4. Or process sample leads via CLI
uv run lead-agent --client acme-saas --demo
```

Open `http://127.0.0.1:8000` for the live demo dashboard, or `http://127.0.0.1:8000/docs` for the interactive OpenAPI webhook docs.
