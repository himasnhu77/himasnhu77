# <!-- Header -->
<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&pause=1000&color=1D9E75&center=true&vCenter=true&width=700&lines=Building+Voice+AI+%2B+Memory+Systems;Cascaded+%26+Speech-to-Speech+Voice+Agents;Agentic+AI+%7C+Graph+RAG+%7C+Neo4j;Final-year+CSE+%40+IIIT+Bhagalpur" alt="Typing SVG" />

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/himanshu-tiwari-97a738291/)
[![LeetCode](https://img.shields.io/badge/LeetCode-1000%2B_solved-FFA116?style=flat-square&logo=leetcode&logoColor=white)](https://leetcode.com/u/HimanshuTiwari206123/)
[![GitHub](https://img.shields.io/badge/GitHub-himasnhu77-181717?style=flat-square&logo=github)](https://github.com/himasnhu77)

</div>

---

## 🧠 Who I Am

I'm a final-year CSE student at **IIIT Bhagalpur (2027)** and an AI/Automation Engineer intern at a US-based startup. I build production-grade AI systems, not toy demos.

My core obsession: **voice AI + persistent memory**. I've been building calling and voice agents since mid-2025, from a Twilio + Deepgram + Ollama + ElevenLabs stack on EC2 to Pipecat-based agents running **1,000+ automated calls a day at sub-second latency**. Every conversation updates a live Neo4j knowledge graph, so the agent remembers callers across sessions.

I also collaborate with a research group on **agentic memory architecture** (dual-layer memory with Neo4j + Letta/Obsidian), and I've contributed architecture recommendations to YC-backed startups in the GenAI and Agentic AI space.

---

## 🎬 Demo

▶️ **[Watch the demo (screen recording)](https://drive.google.com/file/d/1hlaFxiDnC40bCi-7to06sG_dWLoFjaxN/view?usp=sharing)**

---

## 🎙️ Voice AI: What I've Built So Far

I've built voice agents on both major architectures and chosen between them per use case.

### 1. Cascaded pipeline (STT → LLM → TTS)

```mermaid
flowchart LR
    A[Caller / Browser] -->|audio stream| B[Twilio Media Streams<br/>or WebRTC]
    B --> C[VAD + Turn Detection]
    C --> D[Deepgram STT]
    D --> E[LLM + Tools<br/>RAG / KB / Memory]
    E --> F[ElevenLabs TTS]
    F -->|audio out| B
```

- **Telephony:** Twilio media streams (ulaw_8000), outbound calls over WebSockets
- **STT / TTS:** Deepgram nova-2-phonecall, ElevenLabs (including cloned voices), XTTS-v2 for self-hosted cloning
- **LLM:** Ollama (qwen2.5) in early builds, OpenAI gpt-4o-mini for live conversation, with a separate model for end-of-call memory extraction
- **Why choose it:** full control over every stage, swappable providers, easy to plug in tools, knowledge bases and memory between STT and TTS

### 2. Speech-to-speech / voice-to-voice pipeline

```mermaid
flowchart LR
    A[Caller / Browser] -->|audio| B[WebRTC / WebSocket]
    B --> C[Realtime S2S Model<br/>OpenAI Realtime-style]
    C -->|audio + tool calls| B
    C -.-> D[Tools / KB / Memory]
    B -->|optional| E[Simli video avatar]
```

- Single realtime model handles listening, reasoning and speaking, with no separate STT or TTS hop
- Built a dedicated speech-to-speech video-avatar codebase on an OpenAI realtime mini model with **Simli**
- **Why choose it:** lower latency and more natural interruptions for small, conversational sessions, at the cost of less control over individual stages

### 3. Video avatar + WebRTC agents (Simli-style)

A talking-avatar layer on top of either pipeline above. The agent's reply audio (TTS output, or the S2S model's audio) is streamed to an avatar provider such as **Simli** (similar services: HeyGen, Anam), which returns lip-synced video. The browser gets one audio + video stream, so the avatar feels like a live video call.

- Built with **Pipecat** and **LiveKit**, scaled with **STUN/TURN** servers
- Browser-based WebRTC replaces Twilio + ngrok; the same STT/LLM/TTS (or S2S) stack sits behind it
- Exposed as an API so the avatar agent can plug into other projects
- Written up in a Medium blog with call and screen recordings

#### Signaling architecture (WebRTC + WebSockets)

WebRTC carries the media, but it needs a signaling channel to set up the call. I use a **WebSocket** signaling server for that.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Signaling Server (WebSocket)
    participant A as Voice Agent (Pipecat / LiveKit)
    participant V as Avatar Provider (Simli-style)
    B->>S: connect + join room
    B->>S: SDP offer
    S->>A: forward offer
    A->>S: SDP answer
    S->>B: forward answer
    B-->>S: ICE candidates (STUN / TURN)
    S-->>A: ICE candidates
    B<<->>A: WebRTC media (Opus audio, optional video)
    A->>V: reply audio
    V->>A: lip-synced video frames
    A->>B: audio + avatar video track
```

- **Signaling (WebSocket):** SDP offer/answer, ICE candidate exchange, join/leave and session control
- **Media (WebRTC):** peer-to-peer audio/video over SRTP; **STUN** for NAT discovery, **TURN** as relay fallback when direct connection fails
- **Telephony path:** Twilio streams audio over a WebSocket (8 kHz mulaw), so the same agent serves phone calls and browser calls
- **Scaling:** agent workers run as separate processes/containers (PM2 + Docker on EC2), and the signaling layer stays stateless

### Cascaded vs Speech-to-Speech: how I decide

| | Cascaded (STT → LLM → TTS) | Speech-to-Speech |
|---|---|---|
| **Control** | Full control per stage, swap any provider | Fewer knobs, model-defined behaviour |
| **Latency** | Sum of three hops, needs tuning | One hop, naturally lower |
| **Tools / KB / memory** | Easy to inject between stages | Via the model's tool-calling interface |
| **Cost / scale** | Cheaper per minute with the right providers | Often pricier per minute |
| **Best for** | High-volume call centres, strict workflows | Conversational, interactive, avatar use cases |

### STT options I use and can swap in

| Option | Where it fits |
|---|---|
| **Deepgram (8 kHz)** | Phone calls. Telephony audio is 8 kHz mulaw, so I run Deepgram nova-2-phonecall at 8000 Hz without upsampling. Streaming, low latency, the default for production calls |
| **Whisper** | Accuracy-first, multilingual or offline use. Not natively streaming, so it needs chunking and VAD in front of it |
| **faster-whisper** | Self-hosted Whisper on CTranslate2: much faster inference and lower memory, with quantization (int8/fp16) and GPU or CPU support. A good fit when I want to avoid per-minute API costs or keep audio on my own infra |

**Rule of thumb:** match the sample rate to the source (8 kHz for telephony, 16 kHz+ for WebRTC/browser), keep STT behind an adapter, and pick the provider per deployment: Deepgram for low-latency streaming at scale, faster-whisper when I want self-hosted control.

---

### VAD and turn-taking (Pipecat)

Voice activity detection decides when the caller starts and stops speaking, which makes it the difference between a natural call and an agent that talks over people.

- **VAD:** Pipecat's Silero-based VAD analyzer runs on the incoming audio frames and tunes start/stop thresholds (confidence, minimum speech time, silence before end-of-turn) per use case
- **Turn detection:** VAD silence plus end-of-utterance signals from STT decide when the LLM should respond, so short pauses don't cut the caller off
- **Barge-in:** when the caller speaks over the agent, the pipeline cancels the in-flight TTS and queued audio, flushes buffers, and goes back to listening
- **Telephony tuning:** 8 kHz phone audio is noisier than browser audio, so thresholds are tuned separately for phone and WebRTC sessions

---

### Scaling with Go (goroutines + channels)

Python is great for the AI logic but hard to scale for concurrent call control. So a **Go service** sits in front as the call scaler, handling concurrency and rate limiting, with a target of **~1,000 calls per minute**.

```mermaid
flowchart LR
    A[Call requests / campaign queue] --> B[Go Dispatcher]
    B -->|jobs channel| C[Worker Pool<br/>goroutines]
    C --> R[(Redis shared counter<br/>rate limit)]
    C -->|Twilio outbound<br/>WebSocket media stream| D[Voice Agent Workers<br/>Pipecat]
    D -->|result / status| E[results channel]
    E --> B
```

- **One goroutine per call:** each call's lifecycle (dial, stream, status, hangup) runs in its own lightweight goroutine, so thousands can be in flight on a small machine
- **Channels for coordination:** a buffered `jobs` channel feeds a bounded worker pool, and a `results` channel carries call status back to the dispatcher. This gives natural backpressure, since the dispatcher blocks when workers are saturated
- **Rate limiting with Redis:** a shared counter (atomic increments with a per-window expiry) keeps the call rate under Twilio and provider limits across multiple Go instances
- **Context for cancellation:** `context.Context` propagates timeouts and cancellation, so a hung or hung-up call frees its goroutine and its slot immediately
- **Graceful shutdown:** the dispatcher stops accepting jobs, drains in-flight calls through the channels, then exits

```go
jobs := make(chan CallJob, 1000)      // buffered: backpressure when full
results := make(chan CallResult, 1000)

for i := 0; i < workers; i++ {        // bounded worker pool
    go func() {
        for job := range jobs {
            if !limiter.Allow(ctx) {  // Redis shared counter
                limiter.Wait(ctx)
            }
            results <- placeCall(ctx, job) // Twilio outbound + media stream
        }
    }()
}
```

---

### Redis rate limiting (protecting API quotas and costs)

Every call fans out to paid, rate-limited APIs: **Deepgram** (STT streams), **ElevenLabs** (TTS), **OpenAI** (LLM), plus Twilio and web search. At scale, one burst of calls can hit provider limits (429s, dropped streams) or burn through credits. So all Go and Python workers share one **Redis-backed limiter** that sits in front of every provider.

```mermaid
flowchart LR
    W1[Go worker 1] --> L{Redis limiter<br/>shared counters}
    W2[Go worker 2] --> L
    W3[Agent worker N] --> L
    L -->|allowed| DG[Deepgram STT]
    L -->|allowed| EL[ElevenLabs TTS]
    L -->|allowed| OA[OpenAI LLM]
    L -->|denied| Q[Wait / backoff / queue]
```

- **Shared across instances:** counters live in Redis, not in process memory, so the limit holds even with many Go instances and agent workers
- **Per-provider budgets:** each provider gets its own keys and limits, such as `rl:deepgram:streams`, `rl:elevenlabs:concurrent`, `rl:openai:rpm` and `rl:openai:tpm`, matching that provider's actual plan limits
- **Two kinds of limit:**
  - *Rate* (requests or tokens per window): atomic `INCR` with `EXPIRE`, or a sliding window
  - *Concurrency* (open streams at once): increment on acquire, decrement on release, with a TTL as a safety net so a crashed worker can't leak slots
- **Atomic with Lua:** check-and-increment runs as one Lua script, so two workers can't both slip under the limit at the same moment
- **Per-tenant fairness:** a second key per tenant stops one customer's campaign from using the whole provider budget
- **Token-aware for LLMs:** OpenAI usage is counted in tokens as well as requests, so long prompts count more than short ones
- **Graceful when denied:** workers wait with jittered backoff or re-queue the call instead of failing it, and calls shed load before the provider starts returning 429s
- **Cost control:** the same counters double as daily and monthly spend guards, so a runaway campaign hits a ceiling instead of a surprise bill

```go
// Fixed-window limiter: one atomic Lua script per check
var allow = redis.NewScript(`
local n = redis.call("INCR", KEYS[1])
if n == 1 then redis.call("EXPIRE", KEYS[1], ARGV[1]) end
if n > tonumber(ARGV[2]) then return 0 end
return 1
`)

func (l *Limiter) Allow(ctx context.Context, provider string, limit, windowSecs int) bool {
    key := "rl:" + provider
    ok, _ := allow.Run(ctx, l.rdb, []string{key}, windowSecs, limit).Int()
    return ok == 1
}
```

---

## 🧩 My General Approach

These are the principles I apply to every voice system:

- **Layered architecture:** `routes → controllers → services → adapters`, class-based, so providers (STT, TTS, LLM, telephony) can be swapped without touching business logic. I refactored my original monolith this way.
- **Real conversation mechanics, not just a pipeline:** VAD, turn detection and **barge-in handling** are first-class (Pipecat), since they decide whether a call feels human.
- **Tool calling decoupled from the agent:** tools run behind their own boundary, so a failing tool doesn't take the conversation down. Single agent, built harness-style.
- **Memory as a graph:** `Caller → REMEMBERS → Memory → ABOUT → Entity` in Neo4j, written at end of call by a dedicated extraction model, with per-tenant isolation.
- **Keep retrieval out of the routing path:** I tried Neo4j inside intent routing and it increased hallucinations, so routing stays lean and memory is used for context only.
- **Scale concurrency outside Python:** a **Go** service using goroutines and channels handles concurrency and rate limiting, with a **Redis** shared counter that also protects Deepgram, ElevenLabs and OpenAI quotas, targeting 1k calls/minute. Python on Lambda was hard to scale for voice, so agents run on EC2.
- **Deploy simply, observe everything:** AWS EC2 with PM2 + Nginx, Docker containers for scaling, and real prod debugging (Deepgram 1005 WebSocket closures, ElevenLabs stream buffering).

---

## 🏗️ Signature Projects

### 🎙️ [AI Calling Agent](https://github.com/himasnhu77/ai-calling-agent): Production Voice AI with Graph Memory

> A real-time voice AI system where the agent **remembers every caller** using a Neo4j knowledge graph.

```
Twilio (media stream) → Deepgram nova-2-phonecall (STT)
  → LLM reasoning (Ollama / OpenAI)
    → Neo4j (Caller + Entity + Memory graph nodes)
      → ElevenLabs cloned voice ulaw_8000 (TTS)
        → Tavily (real-time web search)
```

- Cross-call memory and multi-tenant architecture with per-tenant Neo4j isolation
- Deployed on AWS EC2 with PM2 + Nginx reverse proxy

---

### 🤖 [Multi-Agent Calling Orchestrator](https://github.com/himasnhu77/multi-calling-agent-with-knowledge-base-orchestrator-agent)

> Orchestrator agent that routes calls to specialist sub-agents based on intent, with a shared knowledge base.

- Intent classification → dynamic agent routing
- Zendesk knowledge base + Neo4j graph memory + web search (RAG)
- Multi-agent orchestration (Planner / Coder / Vision / Reviewer pattern)

---

### 🧑‍💻 Pipecat Voice + Video Avatar Agent

> WebRTC-based voice and video agent with a Simli avatar, in both cascaded and speech-to-speech modes.

- Pipecat pipeline with VAD, turn detection and barge-in
- STUN/TURN-backed WebRTC, no Twilio or ngrok dependency
- Exposed as an API so it can plug into other projects

---

### 🎤 [Voice Cloning Pipeline](https://github.com/himasnhu77/VOICE-CLONING)

> Custom voice cloning and synthesis using ElevenLabs with ulaw_8000 output for telephony.

---

## ⚡ Technical Depth

| Domain | Stack |
|--------|-------|
| **Voice AI** | Pipecat (Silero VAD, turn detection, barge-in), LiveKit, Twilio Media Streams, Deepgram STT (8 kHz telephony), Whisper / faster-whisper, ElevenLabs TTS, XTTS-v2, OpenAI Realtime, Simli-style avatars, WebRTC + WebSocket signaling (STUN/TURN) |
| **LLM & Memory** | OpenAI, Ollama, Neo4j Graph RAG, Qdrant, LangChain, MCP |
| **Agentic AI** | Multi-agent orchestration, n8n, tool-use pipelines |
| **Backend** | Node.js, Express, Python, FastAPI, Go (goroutines, channels), WebSockets |
| **Infra** | AWS EC2, PM2, Nginx, Docker, PostgreSQL, Redis (shared counters, rate limiting) |
| **Frontend** | React.js, TypeScript, Next.js |

---

## 🔭 Currently Exploring

- 🧠 **Agentic memory architectures:** dual-layer memory (Neo4j + Letta/Obsidian), multi-hop reasoning over graph + vector hybrid stores
- 🗣️ **Speech-to-Speech latency optimization:** sub-500ms end-to-end pipeline tuning
- 🔗 **MCP (Model Context Protocol):** custom MCP servers for domain-specific tooling
- 📡 **Real-time AI infra:** WebSocket orchestration, backpressure handling, Go + Redis scaling

---

## 🔍 What I'm Building Next

- 🎫 **Voice agents + service desks:** calling, video and voice-to-voice agents integrated with knowledge bases and ticketing/CRM systems (Zendesk, Freshdesk), including raising tickets and IVR (press 1 / press 2) flows
- 🔌 **CRM Copilot:** Chrome extension that auto-fills partner forms from CRM data during live calls
- 🎬 **Animano:** manga → cinematic shorts via a multi-agent AI pipeline

---

## 📬 Let's Connect

<div align="center">

| Platform | Link |
|----------|------|
| 💼 LinkedIn | [himanshu-tiwari-97a738291](https://www.linkedin.com/in/himanshu-tiwari-97a738291/) |
| 💻 GitHub | [himasnhu77](https://github.com/himasnhu77) |
| 🧩 LeetCode | [HimanshuTiwari206123](https://leetcode.com/u/HimanshuTiwari206123/) |

<br/>

<i>Open to full-time SDE, Backend and GenAI roles, plus referrals, collaborations, and conversations about AI infrastructure.</i><br/>
<b><a href="https://www.linkedin.com/in/himanshu-tiwari-97a738291/">Connect on LinkedIn ↗</a></b>

</div>
