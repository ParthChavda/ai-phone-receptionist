# Ava: AI Phone Receptionist

Ava answers a phone call, talks with the caller in a natural voice, answers questions, and books appointments. If the caller describes an emergency or asks for a person, she hands over.

This demo is set in a doctor's surgery, but the same design fits any business that takes bookings by phone, such as a clinic, salon or garage.

> **Demo project.** The surgery, its staff and its contact details are fictional. Ava is not connected to the NHS and is not ready for real patients.

## What she can do

| The caller says | Ava |
|---|---|
| "Are you open on Saturday?" | Finds the answer in the surgery's own documents |
| "Can I see a nurse tomorrow at 3pm?" | Asks for any missing details, checks the slot and books it |
| "I have chest pain" | Skips the AI model, tells the caller to ring 999 or 111, then ends the call |
| "Can I speak to a person?" | Transfers the live call to a human |

After each call, she saves a short summary with the caller's name, the reason for the call and the next action.

## How it works

```mermaid
flowchart LR
    Caller([Caller]) <--> Twilio[Twilio<br/>phone line]
    Twilio -->|live audio| STT[ElevenLabs<br/>speech to text]
    STT --> LLM[OpenAI<br/>gpt-4o-mini]
    Docs[(Qdrant<br/>surgery documents)] --> LLM
    LLM <-->|book a slot| DB[(Postgres)]
    LLM -->|one sentence at a time| TTS[ElevenLabs<br/>text to speech]
    TTS -->|live audio| Twilio
```

**Built with:** Python, FastAPI, Twilio Media Streams, ElevenLabs, OpenAI, Qdrant and Postgres.

## Design choices

- **Fast replies.** Ava starts speaking her first sentence while the rest of the reply is still being written.
- **No double bookings.** One database update both checks and claims the slot, so two callers can't get the same one.
- **Emergencies don't rely on the AI model alone.** Known phrases trigger a fixed reply. A second check catches replies that mention an emergency or a transfer without starting one.
- **Failed bookings are handled.** A taken slot, a past time or an unclear date becomes a normal spoken reply.

Changing speech providers made two steps faster. These are the author's own development measurements, so your results will vary:

| Step | Deepgram (before) | ElevenLabs (now) |
|---|---|---|
| Speech to text | about 1.47s | about 1.0s |
| First audio of a reply | about 0.90s | about 0.30s |

[Challenges and Latency](docs/CHALLENGES_AND_LATENCY.md) explains how these were measured and which bugs came up.

## Run it

You need **Python 3.12**, Docker, an OpenAI key and an ElevenLabs key. Both services charge for use.

```bash
python3.12 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

cp .env.example .env                    # then add your two keys
docker compose up -d postgres qdrant
uvicorn app.main:app
```

Check that it's running: `curl http://localhost:8000/health` returns `{"status":"ok"}`.

Then choose how to talk to her:

| Way | How |
|---|---|
| Typing | `python scripts/chat_terminal.py` |
| Your microphone | `python scripts/talk_to_ava.py` (written for macOS) |
| HTTP | `POST /chat` with `{"message": "What are your opening hours?"}` |
| A real phone call | Follow the [Twilio and ngrok guide](scripts/ngrok_setup.md) |

If you edit the files in `app/knowledge_base/`, run `python scripts/reseed_knowledge_base.py` so Ava uses the new text.

## Check her answers

Two scripts run test conversations through the real AI pipeline and print pass or fail for each. They need the databases running and use your OpenAI key.

```bash
python scripts/eval_50_cases.py   # 48 text cases; 2 more need live audio
python scripts/eval_ava.py       # 16 harder cases, such as jailbreaks and privacy questions
```

## Current limits

- Test results are a fixed sample reply. There is no link to a real medical system.
- She books for today and tomorrow only, and those slots are created when the server starts.
- She can't move or cancel a booking. She offers a human instead.
- She doesn't stop talking if the caller interrupts.
- She doesn't verify who the caller is, and the server doesn't check that requests come from Twilio. Both are needed before real use.

## Project layout

| Path | What's inside |
|---|---|
| `app/core/` | Call handling, Ava's instructions, call summaries |
| `app/services/` | Speech, AI model, document search, bookings |
| `app/routes/` | Phone and chat endpoints |
| `app/knowledge_base/` | The surgery documents Ava answers from |
| `scripts/` | Test conversations, local chat, setup helpers |
| `docs/` | [Overview](docs/PROJECT_OVERVIEW.md), [system guide](docs/VOICE_AI_SYSTEM_GUIDE.md), [demo scripts](docs/DEMO_SCRIPTS.md) |
