# Ava Voice AI — How It Works

How retrieval, speech-to-text, text-to-speech and the vector database work in
this repo, with references to the code.

---

## 1. The Whole Pipeline in One Picture

```
Twilio call ─▶ WebSocket (/voice/stream) ─▶ CallSession (app/core/call_handler.py)
                                                  │
                    ┌─────────────────────────────┼─────────────────────────────┐
                    ▼                              ▼                             ▼
        STT: ElevenLabs Scribe          RAG: Qdrant + OpenAI embeddings   TTS: ElevenLabs
        (stt_elevenlabs.py)             (rag.py)                          (tts_elevenlabs.py)
                    │                              │                             │
                    └────────────▶ LLM: OpenAI gpt-4o-mini (llm_openai.py) ◀─────┘
                                          │
                                   Postgres (app/db.py)
                          conversation history, appointments, call summaries
```

Two entry points share the exact same "brain":
- **`/voice/stream`** (`app/routes/voice.py`) — the real phone call over a Twilio
  Media Streams WebSocket, fully streaming both directions.
- **`/chat`** (`app/routes/chat.py`) — a plain HTTP JSON endpoint that runs the
  same RAG → LLM → tools logic without audio, used for fast text-based testing.

---

## 2. How RAG Works Here

RAG = **Retrieval-Augmented Generation**: instead of baking every fact about
the surgery into the system prompt, facts live as Markdown files and are
pulled in *only when relevant*, per turn.

**Source of truth:** `app/knowledge_base/*.md` — `practice_info.md`,
`services.md`, `appointments.md`, `prescriptions.md`, `test_results.md`,
`doctor_schedules.md`.

### 2.1 Ingestion (happens once, at startup)

`ensure_ingested()` (`app/services/rag.py`) runs from the FastAPI
`lifespan` in `app/main.py`. It checks whether the Qdrant collection
already has points; if not, it calls `ingest_docs()`:

1. **Chunk** each `.md` file by `_chunk_markdown()` (`rag.py`) — splits on
   `## ` section headers, so each chunk is one complete topic (e.g. "Opening
   Hours"), not a random blob of text.
   - This was a deliberate fix: an earlier blank-line-based split produced
     near-empty fragments (a lone heading, a stray sentence) that crowded out
     the actually useful chunk once retrieval is capped at `top_k=3`.
2. **Embed** each chunk with OpenAI's `text-embedding-3-small` (`_embed()`,
   `rag.py`) → a 1536-dimension vector.
3. **Upsert** into Qdrant as a `PointStruct` with `payload = {"source": filename, "text": chunk}`.

### 2.2 Retrieval (happens every conversational turn)

`retrieve(query, top_k=3)` (`rag.py`):
1. Embeds the caller's message the same way (same model → same vector space).
2. Calls `qdrant.query_points(...)` for the top-3 nearest chunks by cosine
   similarity.
3. Returns their raw text.

`build_messages()` (`app/core/prompts.py`) inserts those chunks into the
system prompt as a clearly delimited **"PRACTICE INFORMATION"** block, so the
LLM only *sees* the facts relevant to this one question — not the entire
knowledge base every time.

### 2.3 The latency shortcut

In `call_handler.py`, RAG is **skipped entirely** for turns under 6 words
(`SHORT_TURN_WORD_THRESHOLD`). Replies like "yes", "book it", "cancel" are
confirmations, not questions — there's nothing to search for, so the
Qdrant + embedding round-trip is skipped for free latency.

### 2.4 Why RAG over just fine-tuning or a giant prompt?

- Facts (opening hours, policies) can be **edited in a `.md` file** and
  re-ingested — no retraining, no redeploy of prompt logic.
- Keeps the system prompt small and cheap per-call instead of stuffing every
  fact into every request regardless of relevance.
- Retrieval is **semantic**, not keyword match — "when can I come in?" still
  finds the "Opening Hours" chunk even without that exact wording.

---

## 3. How STT (Speech-to-Text) Works Here

**Provider:** ElevenLabs Scribe Realtime v2 (`app/services/stt_elevenlabs.py`),
chosen after a measured head-to-head against Deepgram (previous provider) —
ElevenLabs came out at **~1.0s** vs Deepgram's **~1.47s**, once a bug in the
first benchmark script was found and fixed (see `docs/CHALLENGES_AND_LATENCY.md`).

**Flow (`transcribe_stream()`, `stt_elevenlabs.py`):**
1. Twilio streams raw call audio (mulaw, 8kHz, mono — the format Twilio Media
   Streams always sends) over the WebSocket, 20ms frames at a time.
2. Each audio chunk is base64-encoded and sent to ElevenLabs over a
   **persistent realtime connection** (`client.speech_to_text.realtime.connect`) —
   not "record N seconds, then transcribe."
3. ElevenLabs runs **server-side VAD** (voice activity detection) with
   `commit_strategy=VAD` and `vad_silence_threshold_secs=0.3` — it auto-detects
   when the caller has stopped talking (0.3s of silence) and fires a
   `committed_transcript` event with the finalized text for that utterance.
4. `on_final(text)` is called for each committed segment, `on_utterance_end()`
   right after — the call handler joins these into one user turn
   (`_on_final` / `_on_utterance_end`, `call_handler.py`).

**Why realtime/streaming matters:** processing can start the instant the
caller stops talking, instead of "record the whole call, then transcribe it
after" — this is what makes it feel like a live phone call rather than a
walkie-talkie.

---

## 4. How TTS (Text-to-Speech) Works Here

**Provider:** ElevenLabs TTS, streaming mode
(`app/services/tts_elevenlabs.py`), model `eleven_flash_v2_5` — their
lowest-latency model, measured at **~0.30s** time-to-first-audio-chunk vs
~0.90s on the previous provider (Deepgram Aura).

**Flow:**
1. `chat_completion_stream()` (`llm_openai.py`) streams the LLM's reply
   **sentence-by-sentence** — as soon as a complete sentence (`.`/`!`/`?`
   followed by whitespace) is detected in the token stream, it's handed off.
2. Each sentence goes to `synthesize_speech_stream()` (`tts_elevenlabs.py`),
   which POSTs to ElevenLabs' streaming endpoint and yields audio bytes
   **as they arrive** — not buffered until the whole clip is done.
3. `CallSession._speak()` (`call_handler.py`) re-chunks that audio stream
   into exact 160-byte / 20ms mulaw frames (Twilio's required frame size) and
   sends them to Twilio, **paced to real time** (`anyio.sleep(0.02)` per
   frame) — sending faster than real time causes choppy playback on Twilio's
   end.

**Net effect:** the caller hears Ava's first sentence *while the LLM is
still generating the second one*, and hears the first *word* of that
sentence before the whole sentence has finished synthesizing.

---

## 5. How the Vector Database (Qdrant) Connects

**Client setup** (`rag.py`):
```python
_qdrant = AsyncQdrantClient(url=settings.qdrant_url, api_key=settings.qdrant_api_key or None)
```
- `qdrant_url` / `qdrant_api_key` come from `app/config.py` (env vars via
  `pydantic-settings`, default `http://localhost:6333` for local Docker).
- Locally it runs via `docker-compose.yml` (`qdrant/qdrant:v1.14.1` image,
  port 6333, persisted to a `qdrant_data` volume). In production it can point
  at Qdrant Cloud by swapping the URL + API key — no code change needed.

**Collection:** one collection, `ava_knowledge` (`rag.py`), created with
```python
VectorParams(size=1536, distance=Distance.COSINE)
```
1536 matches OpenAI's `text-embedding-3-small` output dimension; cosine
similarity is the standard choice for OpenAI embeddings.

**Every point stored:**
```json
{
  "id": "<uuid4>",
  "vector": [1536 floats],
  "payload": {"source": "practice_info.md", "text": "## Opening Hours\n..."}
}
```

**Query path:** `client.query_points(collection_name, query=vector, limit=top_k)`
— an approximate-nearest-neighbor search over the stored vectors, returning
the closest chunks by cosine distance.

**Connection lifecycle:** the client is a module-level singleton
(`get_qdrant()`), created once and reused for the app's lifetime — not
reconnected per request. `warm_up()` (`rag.py`) fires one throwaway
`retrieve()` call at startup specifically to pay the first-request TLS/connection
cost (~5s cold) at boot instead of during a real caller's first turn (~0.5s warm
after that).

There's also a standalone maintenance script, `scripts/seed_qdrant_schedules.py`,
that can re-embed just one knowledge-base file (`doctor_schedules.md`) without
re-touching everything else already ingested — it deletes old points for that
`source` via a Qdrant payload filter, then re-embeds fresh.

---

## 6. What This System Can Actually Do (Capabilities)

| Capability | How | Where |
|---|---|---|
| Answer general questions (hours, services, prescriptions, test-result policy) | RAG retrieval + LLM | `rag.py`, `prompts.py` |
| **Book a new appointment** | Function calling → `book_appointment` tool → parses natural time phrases ("tomorrow at 3pm") → checks a real Postgres `slots` table → atomically claims the slot | `llm_openai.py`, `appointments.py` |
| Check test results | Function calling → `check_test_results` (currently a mocked/templated response — no real lab-system integration) | `llm_openai.py` |
| Escalate a medical emergency | Keyword short-circuit **and** an output-side regex safety net force `escalate_urgent`, speaking a fixed 999/111 message | `llm_openai.py` |
| Transfer to a human receptionist | `escalate_human` tool → live Twilio call redirect (`<Dial>`) to `human_handoff_number` | `call_handler.py`, `llm_openai.py` |
| Hold a natural multi-turn conversation | Full turn history kept in memory per call and persisted to Postgres, replayed into every LLM call | `call_handler.py`, `db.py` |
| Generate a structured call summary after hangup | A dedicated forced-tool-call LLM request (`record_call_summary`) extracts patient name, intent, key details, escalation flag, next action | `app/core/notes.py` |
| Real-time voice conversation over a phone call | Twilio Media Streams WebSocket + streaming STT/LLM/TTS | `voice.py`, `call_handler.py` |
| Text-only equivalent for testing | `/chat` HTTP endpoint, same brain minus audio | `chat.py` |
| Never double-book a slot under concurrent callers | Atomic `UPDATE slots SET is_booked=TRUE WHERE ... AND is_booked=FALSE` inside a transaction | `appointments.py` |
| Never crash the conversation on a bad/ambiguous input | Every tool/validation path returns a structured status (`unclear_time`, `slot_taken`, etc.), never an exception | `llm_openai.py`, `appointments.py` |

**What it does *not* do:** book more than 1 day ahead (only today/tomorrow have
generated slots), reschedule or cancel an existing appointment, give clinical
advice, or integrate with a real NHS/EHR system — those are explicitly
out of scope and hand off to a human.

---

## 7. Quick Reference — File Map

| Concern | File |
|---|---|
| RAG (chunk/embed/store/retrieve) | `app/services/rag.py` |
| STT (ElevenLabs realtime) | `app/services/stt_elevenlabs.py` |
| TTS (ElevenLabs streaming) | `app/services/tts_elevenlabs.py` |
| LLM + tools + streaming | `app/services/llm_openai.py` |
| Live call orchestration | `app/core/call_handler.py` |
| System prompt + RAG injection | `app/core/prompts.py` |
| Appointment/slot logic | `app/services/appointments.py` |
| Call summary generation | `app/core/notes.py` |
| DB schema + queries | `app/db.py` |
| Config/env | `app/config.py` |
| Voice webhook + WS route | `app/routes/voice.py` |
| Text-only chat route | `app/routes/chat.py` |
| Knowledge base content | `app/knowledge_base/*.md` |
| Local infra (Postgres+Qdrant) | `docker-compose.yml` |
