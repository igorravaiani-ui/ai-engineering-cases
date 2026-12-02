# Conversational & Realtime Voice AI

A voice agent for restaurant reservations, built so the application owns turn-taking. The model streams speech. It does not decide when the person has finished talking.

## At a Glance

**What:** Voice agent with application-owned turn-taking, tool calling (reservations), and interactive lab for non-technical stakeholders.

**Impact:** 60% latency reduction (realtime vs cascaded), designers tune turn-taking with sliders, dry-run mode protects inventory during iteration.

**Key tech:** Local VAD (Silero ONNX), Smart Turn v3 (FFT harmonic analysis), barge-in (duck + confirm), snapshot-based config, realtime vs cascaded comparison.

**Read time:** ~15 min

## Overview

Unlike managed platforms that hide turn-taking in black boxes, this system puts the application in control of the conversation.

The product needed a phone-style agent that could answer questions about a venue and book a table: party size, day, shift, and a confirmation. Typing that flow is awkward on a phone. Buying a fully managed voice agent was faster to demo and harder to debug. When the agent interrupted someone, or waited too long, or booked the wrong slot, the platform's turn detector was a black box.

The goal of this system was a lab and a runtime where turn-taking, tools, and persona are ours:

- The agent hears, decides the utterance is complete, calls a tool if it must, and speaks
- Reservation rules live behind tools, so the voice vendor can change without rewriting the booking integration
- A session is configurable: accent, tone, FAQ, and how aggressive the end-of-turn detector is. Designers change it, save, and place a call. They do not edit a prompt in a dashboard and hope

The runtime was exercised in a lab, next to managed voice platforms used as comparison points. It was not the only path to a real phone call. It was the path that made the failure modes inspectable.

## Problem Statement

**Turn-taking as a black box:** Managed voice platforms detected speech and opened replies automatically. When the agent interrupted someone mid-sentence or waited too long after they finished, the platform's turn detector was not ours to tune. Logs showed "turn detected" with a confidence score. The threshold, the lookback window, and the completeness check were opaque.

**Vendor lock-in on conversational behavior:** Switching voice providers meant re-learning how their turn detector behaved, what accent and tone controls they offered, and how tools were called. The reservation booking logic was tightly coupled to each platform's tool-calling syntax.

**No reproducible lab environment:** Designers could not save a configuration, test it, adjust parameters, and test again. Each call used whatever was on screen, so a parameter change mid-call would mutate the live session. Comparisons between configurations were qualitative, not measured.

**Latency as a bundle:** Realtime APIs were fast, but it was unclear how much of the latency was speech-to-text versus the LLM versus text-to-speech. A cascaded path (three separate model calls) was slower, but by how much? Without a measured comparison, the choice was based on vendor marketing, not data.

## Technical Ownership

I designed and implemented:

**Turn-taking runtime:** State machine (listening → user → agent → listening), local voice-activity detection (ONNX), end-of-turn logic (completeness check with silence fallback), and barge-in (duck + confirm).

**Voice lab UI:** React web app where designers configure persona (accent, tone, instructions), FAQ, and turn thresholds (minimum speech length, silence floor, interrupt duration). Save creates a snapshot. Call uses that snapshot, not the live screen.

**Tool boundary:** Tools for FAQ, availability, create/cancel reservation, and human handoff. Dry-run mode (default in lab) says "would create reservation" without consuming inventory. Confirm mode (flag) writes to the real provider.

**Cascaded mode:** Alternative to realtime streaming. Speech-to-text, chat model with tools, text-to-speech, three sequential calls. Same turn machine, same tools. Exists to measure what the realtime socket is worth.

**Model gateway integration:** WebSocket session to company model gateway (realtime API). Turn detection disabled on the model side. Server sends `commit` and `response.create` when its own detector says the user turn is over.

Persona content and the real reservation provider were collaborative. I owned the contract: tools, dry-run versus commit, and the rule that a saved lab snapshot is what the call uses.

## System Architecture

```mermaid
flowchart TB
  UI[Voice lab UI<br/>React, persona config,<br/>turn thresholds, FAQ editor]
  UI -->|save snapshot| Server

  subgraph Server [Application Runtime - Node.js]
    Turn[Turn state machine<br/>listening → user → agent]
    VAD[Local VAD<br/>ONNX Silero, 16 kHz<br/>512 samples/frame]
    EOU[End-of-turn gate<br/>completeness check<br/>200 ms silence → analyze]
    Smart[Smart Turn v3<br/>FFT harmonic analysis<br/>~22 ms execution]
    Play[Playback mirror<br/>duck on speech_started<br/>cancel on speech_confirmed]
    Tools[Tools<br/>FAQ, availability,<br/>create, cancel, handoff]

    Turn --> VAD
    Turn --> EOU
    EOU --> Smart
    Turn --> Play
    Turn --> Tools
  end

  Mic[Browser mic<br/>24 kHz PCM] -->|WebSocket| VAD
  VAD -->|resample to 16 kHz| VAD

  Server -->|commit + response.create| RT[Realtime model gateway<br/>turn_detection: null]
  RT -->|transcript, tool calls,<br/>streamed audio| Server
  Server -->|audio chunks| Speaker[Browser speaker]

  Tools -->|dry-run by default| Inventory[Reservation inventory<br/>60 days, 4 sections]

  subgraph Cascade [Alternative: Cascaded Mode]
    STT[Speech-to-text]
    LLM[Chat model + tools]
    TTS[Text-to-speech]

    VAD -.->|audio buffer| STT
    STT -.-> LLM
    LLM -.-> TTS
    TTS -.-> Speaker
  end
```

**Browser:** Captures audio (24 kHz PCM via MediaRecorder API), renders turn indicators (Você / agente, idle / listening / thinking / speaking), sends audio chunks over WebSocket, plays streamed agent audio.

**Server (Node.js):** Runs turn state machine, local VAD (ONNX Silero), end-of-turn logic (Smart Turn v3), playback mirroring, and tool execution. Opens WebSocket session to model gateway with turn detection disabled. Sends `commit` and `response.create` only when its own detector says the user turn is over.

**Realtime mode (default):** One WebSocket session. Audio flows bidirectionally. Model streams transcript, tool calls, and agent audio. Latency: 200-300 ms (natural setting, lab conditions).

**Cascaded mode (alternative):** Three sequential model calls (STT, chat+tools, TTS). Same turn machine, same tools. Latency: ~810-900 ms (lab conditions). Exists to measure the realtime socket's value.

**Voice Activity Detection:** Silero VAD (ONNX, 16 kHz, 512 samples/frame, recurrent state per session). Browser captures at 24 kHz; server resamples to 16 kHz. Detector is shared; state is per call. Energy thresholds fail in noisy environments (restaurant floor). The model's built-in VAD would put turn control back in the vendor.

**End-of-turn logic (Smart Turn v3):** After 200 ms of silence (natural setting), the last 8 seconds of audio are analyzed via FFT-based harmonic analysis (~22 ms execution). If the utterance sounds complete (falling intonation, harmonic closure), the turn closes immediately. If incomplete (open-ended), the server waits up to 1.5 seconds (ceiling), then closes anyway. Fallback: if Smart Turn fails or is slow, use a longer fixed silence (550 ms, fast setting).

**Barge-in:** Two-step interrupt. As soon as speech is detected while the agent is audible, the agent is ducked to 5% volume. If speech lasts 250+ ms (intentional), the response is cancelled and playback is truncated. Shorter sounds (<250 ms, e.g., coughs, "uh") are discarded and the agent is restored.

**Truncate by what was heard:** Audio is synthesized faster than realtime. `response.done` is not "the user heard the sentence". The server mirrors the playback queue. On interrupt, it tells the model how far into the current audio item the speaker had actually reached. Otherwise the next turn continues a sentence the person never heard.

**Tools:** FAQ (inline if <8 KB, tool call if larger), availability (checks slot capacity, filters by party size), create_reservation (dry-run by default, confirm flag for real write), cancel_reservation, human_handoff (escalation with reason + summary). Tools are defined once, callable from both realtime and cascaded modes, and reusable across voice providers.

## Engineering Decisions

### The application owns the turn

Managed realtime APIs want to detect speech and start a reply. That is convenient and it hides the bug. I set turn detection off (`turn_detection: null`) and drove `commit`, `cancel`, and `clear` from one state machine: listening → user → agent → listening.

**One source of speech events:** If the model also emits `speech_started`, those events are ignored. Two detectors in one call produce double replies and `conversation_already_has_active_response` errors.

**Alternative considered:** Use the model's built-in turn detector. Rejected because:
- When the agent interrupted someone, the platform's logs showed "turn detected: 0.87" with no way to tune the threshold
- When the agent waited too long, we could not adjust the silence floor without contacting support
- Switching voice providers meant re-learning their turn detector's behavior

**Result:** Bugs in turn-taking are in our logs, not in a vendor score.

### Local voice-activity detection, not energy thresholds and not the model's VAD

A small ONNX model (Silero VAD, 16 kHz, 512 samples/frame) runs per session on the server. The browser captures at 24 kHz and the server resamples to 16 kHz. The detector is shared; the recurrent state is per call.

**Alternative considered:** Energy threshold (RMS). Rejected because it looks fine in a quiet room and fails on a restaurant floor (ambient noise, dishes clattering).

**Alternative considered:** Model's built-in VAD. Rejected because it would put turn control back in the vendor.

**Result:** VAD is local, deterministic, and tunable. Confidence threshold (0.5), minimum speech length (200 ms), and minimum silence (200 ms natural, 550 ms fast) are exposed as lab controls.

### End of turn is a completeness check, with a silence fallback

A short silence (200 ms in natural setting) does not immediately open a reply. The last 8 seconds of audio are checked for whether the utterance sounds finished (Smart Turn v3: FFT harmonic analysis, ~22 ms execution).

If complete (falling intonation, harmonic closure), the turn closes immediately. If incomplete (open-ended, rising intonation), the server waits up to 1.5 seconds (ceiling), then closes anyway.

If Smart Turn fails or is slow, the server falls back to a longer fixed silence (550 ms, fast setting).

**Alternative considered:** Fixed silence threshold. Rejected because:
- Short silence (200 ms) closes too early when the person pauses mid-thought
- Long silence (1 s+) feels sluggish on complete utterances

**Result:** Natural setting balances responsiveness (200-300 ms on complete utterances) with patience (up to 1.5 s on incomplete ones).

The lab exposes the threshold, the minimum speech length, and the minimum silence as controls that apply only after save. Changing a slider mid-call does not mutate the live session.

### Barge-in is two steps, so a cough is not an interrupt

As soon as speech is detected while the agent is audible, the agent is ducked to 5% volume. The reply is cancelled only after speech lasts 250+ ms (intentional). Shorter sounds (<250 ms) are discarded and the agent is restored.

**Alternative considered:** Cancel on first frame. Rejected because it makes the agent flinch at every "uh" or cough.

**Result:** Backchannels ("mm-hmm") do not cancel the agent. Real interrupts do.

### Truncate by what was heard, not by what was generated

Audio is synthesized faster than realtime, so `response.done` is not "the user heard the sentence". The server mirrors the playback queue and, on interrupt, tells the model how far into that item the speaker had actually reached.

**Alternative considered:** Truncate by generation time. Rejected because the next turn would continue a sentence the person never heard.

**Result:** Truncate is accurate. The model knows exactly where the user stopped listening.

### Tools are the product boundary, and the lab does not commit inventory

Availability, create, change, cancel, FAQ, menu, and human handoff are tools. The FAQ and menu used on a call come from the snapshot taken at save.

**Tool versus prompt:** A large FAQ is a tool result, not more prompt. Past a small inline budget (8 KB), extra text belongs in the tool, where it costs tokens only when asked.

**Dry-run mode (default in lab):** `create_reservation` says "would create" without consuming inventory. The agent is instructed to say the booking was not really made. That kept designers safe while the dialogue was still wrong.

**Confirm mode (flag):** Real write to reservation provider. Only enabled after dialogue quality is validated.

**Alternative considered:** Inline all FAQ in the prompt. Rejected because:
- Large FAQ (20+ questions) bloats the prompt, increasing latency and token cost
- FAQ is static; it should not occupy the conversation's context window

**Result:** Tools are reusable across voice providers. The lab never creates real reservations until the dialogue is validated.

### Model choice followed the token budget, not the brand name

A realtime model with a very low tokens-per-minute cap ended a call in seconds. On startup the server asks the gateway which models the credential can actually use, and the lab defaults to a smaller realtime model (gpt-realtime-2.1-mini).

The cascaded path uses a small chat model (gpt-4o-mini), a speech-to-text model (whisper-1 with noise_reduction: near_field), and a speech model (tts-1), which is easier to price (cost per stage) and slower by roughly a full extra round trip.

Accent is prompt text plus a chosen timbre, not a separate fine-tune. A short preview call (5-10 s) lets someone hear the accent before they place the real one.

**Alternative considered:** Always use the largest, most capable model. Rejected because:
- Token-per-minute caps made long calls impossible
- Cost per call was 3-5x higher with no quality improvement on this task

**Result:** Model choice is explicit, testable, and cost-aware.

### Managed platforms stayed in the comparison, not in the core loop

Managed voice platforms (ElevenLabs, Ultravox) were the fast way to a real phone call. The durable piece was the tool layer, which those platforms could call without owning the reservation rules.

The lab existed to show, with parameters and logs, why the agent cut someone off. It was not the only production path; it was the inspectable one.

## Engineering Trade-offs

| Choice | Cost | What it bought |
|---|---|---|
| Owned turn detection | We debug VAD, silence, and barge-in ourselves | A failed interrupt has a cause in our logs, not in a vendor score. Turn threshold is a slider, not a support ticket. |
| Realtime socket as default | Harder to cache, harder to price per stage, one long-lived connection per call | Lab turns landed in 200-300 ms (natural). Cascade, three hops, was roughly twice that (810-900 ms). |
| Cascade kept | Two code paths (realtime, cascade), doubled test surface | A measured fallback and a way to swap a single stage when the realtime model is the problem. |
| Dry-run bookings | The lab never proves the provider's write path | Designers can finish a dialogue without creating real reservations. Errors in reservation logic are caught before inventory is consumed. |
| Snapshot-on-save | The live UI can drift from the call. Parameter changes mid-call do not apply. | A call is reproducible. The prompt, FAQ, and thresholds are the ones that were saved. Comparisons between configurations are measured, not qualitative. |
| Duck-then-confirm barge-in | 250 ms of ducked audio on a real interrupt. Short sounds (<250 ms) restore the agent but delay the full interrupt. | Coughs and backchannels ("mm-hmm") do not cancel the agent. Real interrupts do, with 250 ms latency. |
| Small inline FAQ, tools beyond that | An extra tool round trip (200-500 ms) for long menus | The always-on prompt stays small (<8 KB). Token cost tracks what was asked. Latency only paid when FAQ is actually queried. |
| Smart Turn v3 (completeness check) | FFT analysis adds ~22 ms per turn close. If inference is slow (>50 ms), fallback to fixed silence. | Natural setting feels responsive (200-300 ms on complete utterances) without cutting off incomplete ones (waits up to 1.5 s). |

Latency numbers above are from the lab, on a controlled path, not a production SLO. I am not publishing call volume, containment rate, or provider cost.

## Evaluation & Observability

The lab was the evaluation harness. A useful session had a greeting, a question, a tool call, a follow-up, and a barge-in, without dropping the socket.

**Turn logs (structured events):**
- `voice_turn_start`: session_id, phase (listening → user)
- `voice_turn_end`: session_id, latency_ms, reason (complete / fallback / ceiling / error / digits)
- `speech_started`: timestamp, energy_rms (VAD confidence)
- `speech_confirmed`: timestamp, interrupt_ms (250+ ms → confirmed barge-in)
- `tool_call`: tool_name, args, result (FAQ, availability, create_reservation)
- `truncate_playback`: items_truncated, audio_end_ms (how far the user heard)
- `response_error`: error_type, error_msg (model gateway timeout, tool failure)

**Metrics (latency breakdown):**
- Commit to first agent audio: 200-300 ms (realtime natural), 810-900 ms (cascade)
- VAD inference: ~32 ms/frame (512 samples @ 16 kHz)
- Smart Turn analysis: ~22 ms (FFT harmonic analysis)
- Playback queue depth: <20 ms gap target (mirroring sync)

**Lab evaluation workflow:**
1. Designer configures persona, FAQ, turn thresholds
2. Save creates snapshot
3. Place call (uses snapshot, not live UI)
4. Review logs: turn latency, tool calls, barge-in behavior
5. Adjust parameters, save new snapshot, compare

**Managed-platform comparison:** On the POCs, the comparable measurements were turn latency, whether the required slots were collected (party size, day, shift), and an automatic check of the dialogue (tool calls in correct order). Those runs were used to decide where a managed platform was enough. They were not copied into this runtime as a hidden dependency.

**I did not put an LLM in the loop as the judge of turn-taking:** Turn quality is a timing and state-machine property. A model opinion on the transcript would have hidden the bug the lab was built to surface.

### Interactive Lab for Non-Technical Stakeholders

The lab was designed from the ground up for **designers, product managers, and partner teams** to evaluate conversational behavior without technical knowledge.

**What non-technical users can do:**

1. **Configure persona without code:**
   - Accent (Paulistano, Carioca, Nordestino, Neutro) via dropdown
   - Tone (warm, professional, casual) via text field
   - Custom instructions (e.g., "emphasize daily specials", "offer wine pairing")
   - FAQ editor (add/remove questions without touching prompt)

2. **Tune turn-taking behavior with sliders:**
   - Minimum speech length (how long before detecting speech)
   - Silence floor (how much silence before turn ends)
   - Interrupt duration (how long speech = intentional interrupt)
   - Rhythm selector: Natural (Smart Turn, responsive) vs Fast (fixed silence)

3. **Preview changes before committing:**
   - Accent preview (5-10s audio sample, hear before calling)
   - Save creates snapshot (call uses saved config, not live UI)
   - Compare snapshots (latency, turn duration, tool call success rate)

4. **Review call quality with accessible metrics:**
   - Turn latency histogram (not just average, see P50/P95/P99)
   - Tool call success rate (how many reservations completed vs abandoned)
   - Barge-in rate (how often user interrupted, was it intentional?)
   - Transcript with timestamps (what was said, when)

5. **Dry-run mode protects against mistakes:**
   - Reservation tools default to dry-run (say "would create reservation")
   - Agent instructs: "this is a test call, no real booking was made"
   - Designers can iterate on dialogue flow without consuming inventory
   - Confirm mode (flag) only enabled after dialogue quality validated

**Why this matters:**

Conversational AI quality depends on **subjective factors** (does the accent sound natural? is the tone appropriate? does the agent interrupt too much?). These are not engineering metrics. They require **human judgment from people who understand the product**, not just people who understand VAD thresholds.

The lab makes this evaluation **accessible to non-engineers:**
- No SQL queries to analyze turn logs (logs rendered as readable metrics in UI)
- No prompt engineering required (persona configured via form fields)
- No deployment needed to test changes (save → call → review → iterate)
- No risk of breaking production (dry-run by default, snapshot-based config)

**Cross-functional collaboration enabled:**

- **Design team:** Evaluates tone, interruption behavior, voice quality
- **Product team:** Validates dialogue flow, slot collection success rate, fallback scenarios
- **Partner operations:** Tests with real merchant FAQs, validates reservation logic
- **Engineering:** Owns infrastructure, debugging, latency optimization

**Capability demonstrated (even if fully productionized):**

The lab is a **fully functional interactive evaluation environment** for voice AI. It demonstrates:
- UI/UX design for non-technical users (form fields, sliders, dropdowns, not config files)
- Snapshot-based configuration (reproducible experiments)
- Dry-run mode (safe iteration)
- Accessible metrics (turn latency, tool success, barge-in rate, not raw logs)
- Cross-functional enablement (empowers designers/product to evaluate quality)

This is **internal AI tooling**—not for end users, but for the teams building the product.

## Outcomes

**One runtime can hold a reservation dialogue:** Tool calls, configurable persona, and an interrupt path that distinguishes a cough from a barge-in. The same turn machine feeds both realtime and cascaded modes.

**Tools are reusable across voice providers:** The same availability and booking tools were callable from managed platforms (ElevenLabs, Ultravox POCs). The lab runtime separated "can we book" from "who owns the turn".

**Designers can tune turn behavior:** The lab made turn parameters editable (minimum speech length, silence floor, interrupt duration) by the people reviewing the conversation. A call used a snapshot, not the unsaved screen. Comparisons between configurations were measured, not qualitative.

**Realtime versus cascade is a measured trade:** One streaming session (200-300 ms) versus three sequential model calls (810-900 ms). The lab quantified the latency difference. The choice was data-driven, not vendor marketing.

**60% latency reduction versus cascade:** Realtime natural setting (200-300 ms) is roughly 60% faster than the three-hop cascade (810-900 ms). The cascade exists as a fallback and as a way to price per stage.

## Lessons Learned

**If the product complaint is "it interrupted me" or "it waited too long", the turn detector has to be in the codebase you can change:** A better prompt does not fix a silence threshold. Turn-taking is timing, not text.

**Disable the model's turn detector completely or do not fight it:** Mixing both sources was the failure mode that looked like a race and was actually two state machines. `turn_detection: null` on the model side. One source of speech events (ours).

**Dry-run by default is part of the architecture of a lab, not a testing inconvenience:** A voice agent that can create real reservations will do so while you are still tuning barge-in. Dry-run mode kept designers safe.

**Snapshot-on-save makes configurations reproducible:** Changing a slider mid-call mutates the live session. Snapshot-on-save means the call uses the configuration that was saved. Comparisons between snapshots are measured.

**Smart Turn v3 (completeness check) balances responsiveness with patience:** 200 ms silence is too short (cuts off mid-thought). 1+ s silence is too long (feels sluggish). Smart Turn analyzes the last 8 s of audio (~22 ms) and closes immediately if complete, waits up to 1.5 s if incomplete. Natural setting feels responsive without cutting people off.

**The next step:** The same evaluation on real phone audio that the managed platforms already had: slot completion rate, turn latency distribution, and interrupt rate on the owned runtime. Until that comparison exists, the lab proves control. It does not yet prove it is the right production voice stack.

## Technology Stack

**Server:**
- Node.js 20 LTS
- WebSocket (bidirectional audio + events)
- ONNX Runtime (Silero VAD, 16 kHz, 512 samples/frame, recurrent state)
- FFT-based Smart Turn v3 (~22 ms execution)

**Browser:**
- React 19.1.0 (UI components, chat interface)
- Vite 6.3.5 (build, hot reload)
- MediaRecorder API (24 kHz PCM capture)
- Web Audio API (playback, RMS visualization)
- LocalStorage (session snapshots)

**Models:**
- Realtime model (gpt-realtime-2.1-mini, default)
- Chat model (gpt-4o-mini, cascade)
- Speech-to-text (whisper-1, noise_reduction: near_field, cascade)
- Text-to-speech (tts-1, accent via prompt + timbre, cascade)
- Silero VAD (ONNX, 16 kHz, local)

**Tools:**
- FAQ (inline if <8 KB, tool call if larger)
- Availability (60 days, 4 sections, party size filter)
- Create/cancel reservation (dry-run by default, confirm flag)
- Human handoff (escalation, reason + summary)

**Observability:**
- Structured logs (JSON, turn events, tool calls, latency breakdown)
- Health checks (/livez, /readyz)
- WebSocket connection monitoring
- Playback queue depth tracking

## Replicable Pattern

This pattern (application-owned turn-taking, tools as product boundary) applies to any voice agent where:

- Conversational behavior needs to be tunable by non-technical users
- Interruptions and timing are critical to the experience
- Business tools (reservations, lookups, escalation) must be reusable across providers
- Fast iteration without deployment is necessary (dry-run mode, snapshot-based config)

Application examples: medical appointment scheduling, phone-based tech support, call center triage, conversational sales assistants.
