# Miri: A Local AI Assistant for iPhone — Roadmap

## What Miri is

A private AI assistant for iPhone that runs a local language model on-device, can use tools to do useful things (search the web, read your notes, set reminders, query your calendar), and is reachable through a chat interface and optional voice input.

The whole point is that the reasoning happens on your device. Your queries, your notes, your conversation history — none of it leaves the phone unless a specific tool (like web search) explicitly sends a request, and even then only the literal query goes out.

**Working name:** Miri.
**Target platform:** iPhone 15 Pro and up (need the neural engine + memory headroom).
**Target OS:** iOS 18+.
**Shipping target:** TestFlight, for personal use and a small group of friends.
**Time commitment:** Nights and weekends, ~year-long arc.

## Non-goals

- Replacing Siri at the system level (impossible: Apple owns the wake word, lock screen, AirPods, CarPlay).
- Beating frontier cloud models on raw quality. Local models in the 2-4B range are noticeably weaker reasoners than Opus or GPT-4. The product hypothesis is privacy + integration, not raw capability.
- Fine-tuning custom models (out of v1; could add later).
- Mac version (out of v1; the code will largely port, but iPhone-first focus is what makes the constraints interesting).
- Multimodal vision / image understanding (out of v1).

## Working approach with Claude Code

You're using AI to write the implementation and reviewing the output. The split that works:

**You own:** architecture decisions, library and model choices, prompt engineering for the agent (taste-driven, matters a lot), tool design (what tools exist, what their schemas look like), UX flows, scope decisions.

**You delegate:** Swift syntax, SwiftUI plumbing, MLX-Swift wiring, networking code, file I/O, build system, most boilerplate.

The pattern: write a short design doc for each phase or feature *before* asking Claude Code to implement. This forces the learning to happen at the architecture layer, which is where it matters most.

## Tech stack

- **Swift + SwiftUI** for the app
- **MLX-Swift** for on-device LLM inference (`ml-explore/mlx-swift`, `ml-explore/mlx-swift-examples`)
- **swift-transformers** (`huggingface/swift-transformers`) for tokenizers, comes with MLX examples
- **WhisperKit** for on-device speech-to-text (Phase D)
- **NaturalLanguage framework** (built into iOS) for initial embeddings, possibly swap for an MLX embedding model later
- **EventKit, Contacts, HealthKit** for system data access
- **AppIntents framework** for Shortcuts / Action Button integration (Phase E)

**Default model:** Start with Gemma 3 2B (Q4) or Qwen 2.5 3B Instruct (Q4) from `huggingface.co/mlx-community`. Both have good tool-calling behavior at this size. Gemma is smaller/faster; Qwen is a slightly stronger reasoner.

---

## Phase 0: Swift onboarding (1–2 weekends)

You've never written Swift. You don't need fluency — you need to *read* Swift confidently and know enough to debug what Claude Code produces.

### Mental model coming from Python/TS/Go/C++

Swift feels closest to TypeScript with a Rust-flavored memory model and a stronger type system.

- `struct` is a value type (copied), `class` is a reference type (ARC-counted). Default to struct unless you need identity or inheritance.
- `protocol` is like a Go interface but more powerful — supports associated types and default implementations via `extension`.
- Generics work like you'd expect from C++ / TS.
- `async/await` is essentially identical to TypeScript's.
- Optionals (`Type?`) are like Rust's `Option<T>`. Unwrap with `if let`, `guard let`, or `?.` chains.
- `@State`, `@Observable`, `@MainActor` are property wrappers / macros, not annotations. They generate code behind the scenes.
- Result builders are the DSL syntax that powers SwiftUI. Looks magical, isn't — just function composition with a specific shape.

### Goals

- Read Swift code without it feeling foreign.
- Know what `@State`, `@Observable`, `@Binding`, `@Environment` do.
- Understand SwiftUI's declarative model and how view updates work.
- Be able to navigate Xcode (build, run, debug, look at the simulator).

### Resources

- Apple's "A Swift Tour" (single-page overview at swift.org/documentation)
- Apple's SwiftUI tutorial (the Landmarks one — go through it end to end)
- Paul Hudson's *100 Days of SwiftUI* — skim the first 20 days; don't grind through it all

### Deliverable

A throwaway todo app: add items, mark complete, persist with `@AppStorage` or `SwiftData`. The point isn't the app, it's confirming you can read and reason about SwiftUI views, state, and lifecycle.

### What to skip

- Combine (mostly superseded by async/await for new code)
- UIKit (you'll only need SwiftUI for v1)
- Storyboards (dead, ignore)
- Deep dive into Swift concurrency models — surface understanding is enough

---

## Phase A: Text-only chat agent (4–6 weeks)

This is the foundation. Everything else sits on it. Don't rush.

### Goal

A working chat interface where you type a message, the local model streams a reply, the model can call tools to extend itself, and conversations persist across app launches.

### Key concepts to understand

**Chat templates.** Every instruct-tuned model has a specific format for system/user/assistant turns. Get this wrong and the model degenerates into nonsense. `swift-transformers` handles most of it via the tokenizer's chat template metadata.

**Tokenization.** Models think in tokens, not characters. You'll need a tokenizer that matches your model. `swift-transformers` provides this.

**KV cache.** The model's working memory during generation. Lives in RAM, grows with conversation length. You decide when to truncate (you will need to — phones don't have unbounded memory).

**Sampling parameters.** Temperature, top-p, top-k, repetition penalty. Defaults are fine to start (temp 0.7, top-p 0.95). Tune later if outputs feel off.

**Tool-calling loop.** Modern instruct models emit tool calls as structured text — usually JSON inside special tokens like `<tool_call>...</tool_call>` (format varies by model). The loop:
1. Send conversation + tool definitions to model
2. Stream output, watching for tool-call markers
3. If tool call detected: parse → dispatch the tool → append result as a tool message → resume generation
4. If no tool call: deliver the final response to the user
5. Continue until model emits a stop token without a pending tool call

### Architecture sketch

```
ChatView (SwiftUI)
    │
    ▼
ConversationManager
    - conversation history
    - persistence (start with JSON files in Documents)
    │
    ▼
AgentService
    - takes conversation + tool list
    - returns AsyncStream<AgentEvent>
    - events: .token, .toolCallStart, .toolCallResult, .finalAnswer, .error
    │
    ├──► LLMRunner (MLX-Swift)
    │    - loads model from disk
    │    - tokenize → generate → detokenize
    │    - streams tokens
    │
    └──► ToolDispatcher
         - registry of available tools
         - parses tool calls from text
         - executes and returns results
         - tools: DateTimeTool, CalculatorTool, NotesTool
```

### Starter tools (build all three)

- **DateTimeTool** — returns current date/time. Trivial, but tests the loop end-to-end.
- **CalculatorTool** — basic arithmetic. Tests parameter parsing.
- **NotesTool** — read and write markdown files in the app's Documents folder. Tests stateful tools and lays the groundwork for Phase C.

### Approach

1. Get `mlx-swift-examples` building and running on your Mac in the simulator. Read the LLMEval and LLMChat targets.
2. Strip a working example down to the smallest thing that loads a model and generates text.
3. Build the SwiftUI chat shell with streaming display (use `AsyncStream` for token delivery).
4. Add the tool-calling loop with a single tool (DateTime) first.
5. Add the other two tools.
6. Add conversation persistence and "new conversation" reset.
7. Test on a real device (the simulator doesn't represent real iPhone performance accurately).

### Resources

- `https://github.com/ml-explore/mlx-swift-examples` — clone this, study the examples
- `https://swiftpackageindex.com/ml-explore/mlx-swift/main/documentation/mlx` — API docs
- `https://rudrank.com/exploring-mlx-swift-getting-started-with-tool-use` — direct tool-calling walkthrough
- `https://huggingface.co/mlx-community` — quantized models ready to load
- Model card on Hugging Face for whichever model you pick — the chat template format is documented there

### Pitfalls

- **Chat template formatting.** If outputs are gibberish or the model refuses to use tools, this is almost always the culprit. Print the exact prompt being sent to the model and compare against the model card.
- **Tool-call parsing.** Small models occasionally emit malformed JSON. Build a forgiving parser. If parsing fails, append an error message to the conversation and let the model retry: "Your last tool call wasn't valid JSON. Please respond again with valid JSON matching this schema: ..."
- **Memory growth.** KV cache + conversation history will balloon. Plan for context truncation (drop oldest turns, or summarize them) before you ship.
- **Background eviction.** iOS will kill your app under memory pressure. Reload the model on app foreground; don't assume it's still resident.
- **Bundling vs downloading the model.** Don't bundle — the app would be 2GB. Download on first launch with a progress UI.

### Deliverable

You can have a multi-turn conversation, the model uses all three tools when appropriate, conversations save and reload, and it runs on your physical iPhone without crashing.

---

## Phase B: Useful tools (4–6 weeks)

This is where Miri stops being a toy and starts being something you actually open every day.

### Goal

Add the tools that unlock real utility: web search, URL reading, calendar, reminders, contacts.

### Tools to add

- **WebSearchTool** — query Brave Search API or Exa. Returns top results with titles, URLs, snippets. (Brave is free up to 2k/month; Exa has a generous free tier.) User provides API key in settings.
- **URLFetchTool** — fetch a URL, extract main content, return as markdown. Use `swift-markdown` or hand-roll with `NSAttributedString` HTML parsing.
- **CalendarTool** — query upcoming events, create events, check availability. EventKit.
- **RemindersTool** — list reminders, create new ones, mark complete. EventKit (same framework, different store).
- **ContactsTool** — search contacts by name, get phone/email. Contacts framework.

### Tool design principles

A 3B model is a worse function-caller than a frontier model. The tools you design have to compensate.

- **Clear, single-purpose tools.** "search_web" is good; "search_or_navigate_or_summarize" is bad.
- **6–10 tools maximum at any time.** More than that and selection accuracy drops sharply.
- **Descriptive names and concise descriptions.** The model picks tools based on the description. Write them as if explaining to a smart intern who has 5 seconds to decide.
- **Tight parameter schemas.** Required params should be obviously named (`query` not `q`). Use enums where possible.
- **Forgiving execution.** If a parameter is slightly wrong, try to recover rather than fail. If you fail, return a clear error the model can act on.

### Permissions

EventKit, Contacts, HealthKit all require Info.plist usage descriptions and runtime authorization prompts. Plan the onboarding so these are requested in context, not all at once on first launch.

### Resources

- EventKit docs: `https://developer.apple.com/documentation/eventkit`
- Contacts docs: `https://developer.apple.com/documentation/contacts`
- Brave Search API docs (or whichever search provider you pick)

### Pitfalls

- **Date and time handling.** "Tomorrow at 3pm" is hard. The model will produce ISO 8601 strings of varying quality. Validate and normalize. Consider a tool that returns the current date+timezone so the model has an anchor.
- **Authorization races.** Don't call EventKit before the user has granted permission. Handle the "denied" case explicitly.
- **Web fetch failures.** Many sites block crawlers. The tool should fail gracefully and the model should know to try a different result.

### Deliverable

You can say "what's on my calendar tomorrow," "search for X and summarize the top result," "remind me to do Y at 5pm," and Miri does the right thing.

---

## Phase C: Memory and search (3–4 weeks)

This is the feature that makes Miri feel like *your* assistant rather than a generic one.

### Goal

Miri can search across your past conversations, notes, and journal entries. It can answer questions like "what did I write about X last month" or "what did we decide in our conversation about Y."

### Storage decision: markdown files

All persistent text — notes, conversation logs, journal entries — stored as plain markdown files. The folder structure:

```
<storage root>/
├── conversations/
│   ├── 2026-05-18-1432.md
│   └── 2026-05-19-0917.md
├── notes/
│   ├── projects.md
│   └── ideas.md
└── journal/
    └── 2026-05-19.md
```

Where `<storage root>` lives depends on the user's setup, in this priority order:

1. **iCloud ubiquity container** if the user is signed into iCloud. Declared in app entitlements; resolved at runtime by checking `FileManager.default.ubiquityIdentityToken`. Files sync across the user's devices and appear in the Files app under iCloud Drive.
2. **Local `Documents/` fallback** if iCloud is unavailable or the user has signed out. Files are saved on-device, included in iTunes/Finder backups and iOS Device Backups, and visible in Files under "On My iPhone" (set `UIFileSharingEnabled` and `LSSupportsOpeningDocumentsInPlace` in Info.plist).
3. **User-selected folder** (advanced setting) via `UIDocumentPickerViewController`. The user picks any folder — including their existing Obsidian vault. Persist access with a security-scoped bookmark. Miri reads and writes there directly. This works regardless of whether the folder is in iCloud Drive, On My iPhone, or another cloud provider integrated with Files.

The app must work fully in all three cases. iCloud is a convenience, not a dependency.

This gives you: zero-config storage that just works, optional sync for iCloud users, Obsidian compatibility for power users who point Miri at their vault, no proprietary format, easy export and backup, Files-app visibility.

### Embeddings

Start with `NLContextualEmbedding` from Apple's NaturalLanguage framework:

- Built into iOS, no model download, no MLX plumbing
- Reasonable quality for English
- Fast on Apple Silicon

Store embeddings in a simple SQLite file alongside the markdown. One row per chunk: `(file_path, chunk_start, chunk_end, embedding_blob, content_hash)`.

Chunking strategy: split markdown by paragraph, target ~200-400 tokens per chunk with some overlap.

Search at query time: embed the query, cosine similarity against all chunks, return top K (start with K=5). Feed results as context into the model's next turn.

If quality feels insufficient later, swap to an MLX embedding model (`bge-small-en`, `nomic-embed-text` — both available in mlx-community). The interface stays the same; just the embedding function changes.

### New tool: SearchMemoryTool

The agent calls this when the user asks about something they've previously discussed or written. Returns a list of `(file_path, snippet, relevance_score)` results.

### Resources

- `https://developer.apple.com/documentation/naturallanguage/nlcontextualembedding`
- SQLite via `GRDB.swift` is the easiest Swift wrapper
- For chunking, the `swift-markdown` package can give you proper AST-aware splits

### Pitfalls

- **Embedding drift on long files.** Re-embed if file content hash changes; don't try to be clever about partial updates initially.
- **Search returning irrelevant results.** Cosine similarity alone isn't great. Consider rerunning the top-20 through the LLM with a "which of these are actually relevant" prompt, then taking the top-5 of those. Adds latency but improves quality a lot.
- **iCloud sync conflicts.** Two devices writing the same file at the same time produces `.icloud` conflict files. Handle them, or document that Miri is single-device for v1.

### Deliverable

You can ask "what did I write about X" and Miri retrieves the relevant note and answers about it. Same for past conversations.

---

## Phase D: Voice input (2–3 weeks)

The model and tool layer don't change. You're just adding another way to populate the input field.

### Goal

A mic button in the chat input. Hold to record, release to transcribe. The transcribed text is sent through the existing agent. Optional spoken response via system TTS.

### Components

- **AVAudioEngine** for capture. Sample rate matched to the Whisper model (16kHz).
- **VAD (voice activity detection)** for endpointing — knowing when the user stopped talking. WhisperKit has built-in options; alternatively use a simple energy-based threshold to start.
- **WhisperKit** for transcription. Picks the right CoreML-optimized Whisper variant for the device. Start with `openai_whisper-base.en` for speed; upgrade to `small` or `large-v3-turbo` if quality matters more.
- **AVSpeechSynthesizer** for spoken responses. Built into iOS, decent quality, free.

### Resources

- WhisperKit: `https://github.com/argmaxinc/WhisperKit` — has an iOS sample app
- AVAudioEngine docs: `https://developer.apple.com/documentation/avfaudio/avaudioengine`

### Pitfalls

- **Audio session conflicts.** Background music, other apps, AirPods. Configure `AVAudioSession.Category.playAndRecord` carefully.
- **Permission prompts.** Microphone permission needs Info.plist string and runtime request.
- **VAD tuning.** Too sensitive and it cuts you off mid-thought; not sensitive enough and it sits waiting after you've stopped. Worth iterating on.

### Deliverable

You can hold the mic button, speak a question, release, and have Miri respond. Speech-to-text is fast enough to feel responsive (~500ms for a short utterance on iPhone 16 Pro).

---

## Phase E: Action Button + Shortcuts integration (3–4 weeks)

Now Miri can be activated without opening the app, and Miri itself can drive other apps via user-configured Shortcuts.

### Goal

Two-way Shortcuts integration: (1) the Action Button (or a Siri phrase, or the Shortcuts app) can launch Miri with a query, and (2) Miri can run user-defined Shortcuts as tools.

### Direction 1: Miri as a Shortcut target

Define an `AppIntent` like `AskMiriIntent` with a `query: String` parameter and a `perform` method that runs the agent and returns the result. Register it via an `AppShortcutsProvider`.

This automatically gets you:
- The intent shows up in the Shortcuts app
- Siri can invoke it ("Hey Siri, ask Miri what's on my calendar")
- The Action Button can be bound to it (user does this in Settings → Action Button → Shortcut)
- Spotlight search surfaces it

Add a "Voice mode" intent variant that opens Miri in voice-recording state immediately, so the Action Button flow is: hold button → Miri opens with mic active → speak → release → response.

### Direction 2: Miri triggers user Shortcuts

Add a `RunShortcutTool` that takes a shortcut name and optional input. Implementation: open the URL `shortcuts://run-shortcut?name=<name>&input=<input>`. The Shortcuts app executes and (if configured) returns the result.

This is the workaround for the "Miri can't directly call other apps' intents" limitation. The user pre-builds Shortcuts for the things they want Miri to be able to do; Miri picks the right one and runs it.

Bonus tool: `ListShortcutsTool` that returns the user's installed shortcut names so the model knows what's available.

### App Intent assistant schemas (optional but interesting)

If Miri stores notes, you can conform your note entity and intents to Apple's `.journal` assistant schema. This means Siri's natural-language understanding can route requests like "find my Miri note about X" correctly. Worth doing for the integration polish.

### Resources

- AppIntents framework: `https://developer.apple.com/documentation/appintents`
- WWDC 2025 session 244 "Get to know App Intents"
- WWDC 2024 session 10210 "Bring your app's core features to users with App Intents"
- Assistant schemas: `https://developer.apple.com/documentation/appintents/app-intent-domains`

### Pitfalls

- **Intent must be in same target as `AppShortcutsProvider`.** Common gotcha when refactoring code into packages.
- **The intent code can't easily share runtime state with the app.** Plan for the intent to launch the app or pass data via shared storage (App Group).
- **Action Button binding is user-driven.** You can't bind it programmatically; you can only document how the user does it.

### Deliverable

User binds Action Button to Miri. Holds Action Button → Miri opens listening. Speaks query → answer. Separately: Miri can run a Shortcut the user has built ("post to Mastodon," "control HomeKit scene," etc.).

---

## Phase F: Polish and TestFlight (4–6 weeks)

### Goal

Something good enough to give to friends without embarrassment.

### Work items

- **Model picker.** Settings screen to choose from a curated list of mlx-community models (Gemma 3 2B, Qwen 2.5 3B, maybe a 7B option labeled "Pro Max only"). Download with progress, manage storage, switch active model.
- **Memory pressure handling.** Respond to `didReceiveMemoryWarning` by unloading the model. Reload on next use.
- **Onboarding flow.** First-launch experience: explain what Miri is, download default model, request permissions in context.
- **Settings.** API keys for search, model selection, voice on/off, default response style.
- **Error states.** Network failures, tool errors, model load failures — all need user-visible handling.
- **Conversation management.** Rename, delete, export to markdown, search across conversations.
- **App icon, launch screen, basic visual design.**
- **TestFlight setup.** Apple Developer account, App Store Connect, internal testers group, build upload via Xcode.

### Pitfalls

- **Privacy manifest.** iOS 17+ requires `PrivacyInfo.xcprivacy` declaring data usage. Local-only is the easy case but you still need the file.
- **TestFlight review.** Internal builds are basically instant; external testing requires a brief review. Don't claim "no data collection" if your search tool sends queries to Brave.
- **Crash reports.** Set up Xcode Organizer to receive them. You will get crashes you didn't see in development.

### Deliverable

A TestFlight build with onboarding, settings, error handling, and at least one friend successfully using it for a week.

---

## Deferred (out of v1)

- **Fine-tuning.** LoRA via `mlx-lm` in Python, ship the adapter in Swift. Plausible v2 work, no need now.
- **Mac version.** The same code mostly ports. Defer until iPhone version is solid.
- **Multimodal vision.** `mlx-vlm` exists for vision-language models on Apple Silicon, but it's earlier-stage. Defer.
- **Long-running background research.** "Go research this for an hour" — interesting but adds complexity around background execution that iOS makes hard.
- **Sharing or syncing across users.** Single-user, single-device for v1.

---

## Glossary

- **MLX** — Apple's array/ML framework, optimized for unified memory on Apple Silicon. Think PyTorch for M-series.
- **MLX-Swift** — Swift bindings for MLX. First-class peer of the Python version for inference.
- **Quantization** — compressing model weights from 16-bit floats to 4-bit integers (Q4) or similar. Trades a small quality hit for ~4x size reduction. Q4 is standard for on-device.
- **Chat template** — the specific string format a model expects for system/user/assistant turns. Lives in the model's tokenizer config.
- **KV cache** — key/value attention cache built during generation. Speeds up subsequent tokens by avoiding recomputation. Memory-resident, grows with sequence length.
- **Tool calling** — the pattern where a model emits a structured request for the host program to run a function, then resumes generation with the result.
- **App Intents** — Apple's framework for exposing your app's actions to Siri, Spotlight, Shortcuts, the Action Button, and widgets.
- **Assistant Schemas** — predefined intent shapes (journal, photos, mail, etc.) that Apple Intelligence models are trained to recognize. Conform to them for better Siri integration.
- **WhisperKit** — Swift framework for running Whisper speech-to-text on iOS with CoreML acceleration.
- **VAD** — voice activity detection. Knowing when speech starts and stops in an audio stream.

---

## Reference materials

### Apple WWDC sessions (transcripts on developer.apple.com)

- WWDC 2025: sessions 259, 286, 298, 301, 315 — local model / MLX / Foundation Models coverage
- WWDC 2025 session 244 — "Get to know App Intents"
- WWDC 2024 session 10133 — "Bring your app to Siri"
- WWDC 2024 session 10210 — "Bring your app's core features to users with App Intents"

### Documentation

- MLX framework: `https://mlx-framework.org/`
- MLX-Swift API: `https://swiftpackageindex.com/ml-explore/mlx-swift/main/documentation/mlx`
- Foundation Models: `https://developer.apple.com/documentation/FoundationModels/generating-content-and-performing-tasks-with-foundation-models`
- App Intents: `https://developer.apple.com/documentation/appintents`
- App Intent domains: `https://developer.apple.com/documentation/appintents/app-intent-domains`
- EventKit: `https://developer.apple.com/documentation/eventkit`

### Code repositories

- `https://github.com/ml-explore/mlx-swift`
- `https://github.com/ml-explore/mlx-swift-examples`
- `https://github.com/huggingface/swift-transformers`
- `https://github.com/argmaxinc/WhisperKit`

### Models (Hugging Face mlx-community)

- `mlx-community/gemma-3-2b-it-4bit` — default starter, smaller and faster
- `mlx-community/Qwen2.5-3B-Instruct-4bit` — slightly stronger reasoner
- Browse `https://huggingface.co/mlx-community` for more

### Other reading

- Rudrank's MLX-Swift tool-use post: `https://rudrank.com/exploring-mlx-swift-getting-started-with-tool-use`
- Adrien Grondin's *Locally AI* — reference iOS app showing what's achievable, worth installing and studying

---

## How to use this document

Each phase is independent enough that you can pick it up cold. When starting a phase:

1. Re-read its section here.
2. Open the linked resources.
3. Write a short design doc (one page) for the specific slice you're tackling.
4. Hand the design doc to Claude Code along with relevant code context.
5. Review what it produces, run it on a real device, iterate.

When something doesn't work, the failure is almost always in one of: chat template formatting, tool-call parsing, permissions/authorization, or memory pressure. Start there before going deeper.

Update this document as you learn things. The deferred list will shrink and the glossary will grow.
