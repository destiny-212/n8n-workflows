# Morning Tech Brief (Darija) — setup note

Workflow file: `morning-tech-brief-darija.json` (in this folder)
Import: open n8n, create a workflow, then the **...** menu in the canvas header > **Import from File** (called **Import JSON** on newer builds) > pick the JSON file.
Needs n8n **2.36 or newer** (Schedule Trigger node version 1.4). Latest image today is `2.50.16`; `docker pull n8nio/n8n:latest` is enough.

What it does: every day at 08:00 it reads 3 tech feeds, asks Gemini for a 3-4 item brief in Moroccan Darija, and sends it to you on Telegram as one message.

---

## What you must fill in

**1. Gemini API key**
Open node **Gemini brief** > *Credential to connect with* > *Create new* > credential type **Google Gemini(PaLM) API** > paste your free key from `aistudio.google.com/apikey`.
No secret is written inside the JSON file.

**2. Telegram bot token**
Open node **Send to Telegram** > *Credential* > *Create new* > **Telegram API** > paste the token from @BotFather.

**3. Telegram chat ID**
Same node, field **Chat ID** still contains `PUT_YOUR_TELEGRAM_CHAT_ID_HERE`.
Send `/start` to your bot, then read your numeric id from @get_id_bot (or from `https://api.telegram.org/bot<TOKEN>/getUpdates` after one message).

**4. The time**
Node **Every day 08:00** > *Trigger at Hour* = 8, *Trigger at Minute* = 0.
The workflow timezone is already `Africa/Casablanca` (Workflow Settings > Timezone), so 08:00 is 08:00 in Morocco and follows the Ramadan clock change on its own. If you change the hour, change it in this node only.

**5. Activate / publish the workflow**, otherwise the schedule never fires.

## Optional knobs

- **Model**: node *Gemini brief* > Model (ID mode) = `models/gemini-3.8-flash` (free tier). Swap to `models/gemini-3.5-flash-lite` if you hit quota or want the cheapest one.
- **Feeds**: node *Feed list*, one line per feed. Three are set up: The Register, Ars Technica (Biz & IT), BleepingComputer.
- **How many headlines reach the model**: `MAX_ITEMS` at the top of *Collect headlines* (12 now, round-robin across feeds).

## How it fails (by design)

- A feed that is down or slow does not stop the run: *RSS Read* continues, the other feeds still count.
- Gemini error, timeout or empty answer: *Build message* sends the raw headline list with a one-line Darija apology.
- No feed returns anything: a one-line Darija message instead of a dead run.
- Telegram retries 3 times, 10 s apart, before the execution is marked failed.

## Raspberry Pi 4 notes

- **RAM**: 4 GB model recommended. On 2 GB the editor plus a run can reach swap. n8n 2.x runs Code-node JavaScript in a task runner, which is a second Node process on the board.
- **Cap V8**: `NODE_OPTIONS=--max-old-space-size=2048` in the container, so Node cannot grow past the board.
- **Prune executions**: `EXECUTIONS_DATA_PRUNE=true` (default), `EXECUTIONS_DATA_MAX_AGE=168`, `EXECUTIONS_DATA_PRUNE_MAX_COUNT=500`. Without this, the SQLite file on the SD card grows and the UI gets slower every week.
- **Database**: SQLite (default) is right for one user; keep `/home/node/.n8n` on the USB SSD rather than the SD card if you can.
- **Timezone**: also set `GENERIC_TIMEZONE=Africa/Casablanca` and `TZ=Africa/Casablanca` on the container. The workflow timezone covers this workflow; the instance setting covers everything else.
- **Task runners**: keep `N8N_RUNNERS_MODE` at the default (`internal`). Do not add the separate `n8nio/runners` container on a 2 GB board.
- **Feeds**: each feed is one full HTTP fetch and parse. If the board struggles, cut to 2 feeds or lower `MAX_ITEMS`.
- **Model tokens**: `maxOutputTokens` is set to 8192 because thinking tokens count against it; a small budget is the usual reason a thinking model returns empty text.
