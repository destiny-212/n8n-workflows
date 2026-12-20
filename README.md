# n8n workflows

Importable n8n workflows, one folder per workflow. Each folder holds the workflow JSON
and a README that says what it does, what you have to fill in, and how it fails.

Built for **n8n 2.36 or newer**. They use **Gemini's free tier** and **Telegram**, so
nothing here needs a paid API plan.

**No credentials are included.** API keys and bot tokens go into n8n's own credential
store after import. No file in this repository contains a key, a token or a chat id.

Each workflow was validated offline: the JSON imports, the node configuration is
consistent, and the code nodes were checked by hand. None of them has been run against
live credentials, so expect to fix something small on the first manual run after import.
Run each workflow once by hand before you activate its schedule.

## Workflows

| Workflow | What it does |
|---|---|
| [morning-tech-brief-darija](morning-tech-brief-darija/) | Every day at 08:00 it reads three tech feeds, asks Gemini for a short brief in Moroccan Darija, and sends it to you on Telegram as one message. |
