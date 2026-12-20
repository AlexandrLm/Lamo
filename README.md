<div align="center">

<img src="docs/icon.png" alt="Lamo" width="112">

<h1>Lamo</h1>

### An AI assistant that lives on your iPhone.

Chat with Gemma 4 or Apple Intelligence completely offline. It can use tools,
remember things about you, and read your files and photos. No API keys, no
cloud, and no data leaves the device.

![iOS 26.2+](https://img.shields.io/badge/iOS-26.2%2B-000000?style=flat-square&logo=apple&logoColor=white)
![Swift 5](https://img.shields.io/badge/Swift-5-F05138?style=flat-square&logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/UI-SwiftUI-0A84FF?style=flat-square)
![LiteRT-LM](https://img.shields.io/badge/runtime-LiteRT--LM-4285F4?style=flat-square&labelColor=000000)
![Foundation Models](https://img.shields.io/badge/also-Apple%20Foundation%20Models-FFFFFF?style=flat-square&labelColor=000000)
![On device](https://img.shields.io/badge/inference-100%25%20on%20device-FFFFFF?style=flat-square&labelColor=000000)

[Features](#features) ·
[Tools](#agentic-tools) ·
[Memory](#memory) ·
[Models](#models) ·
[Getting started](#getting-started) ·
[Architecture](#architecture)

</div>

---

## Why

Lamo runs the language model directly on your iPhone or iPad, on the GPU
through Metal. After you download a model, chatting needs no internet. The
network is used only by the tools that need it, such as web search and
weather.

## Features

<table>
<tr>
<td width="50%" valign="top">

**Two engines**<br>
Google Gemma 4 runs through LiteRT-LM, or you can use the built-in Apple
Intelligence through Foundation Models. You switch between them in Settings.

</td>
<td width="50%" valign="top">

**Native tool calling**<br>
Web search, page reading, calendar, weather, location and memory.
Constrained decoding guarantees valid JSON, so there are no prompt hacks.

</td>
</tr>
<tr>
<td valign="top">

**Images and files**<br>
Camera, photo library and drag-and-drop on iPad. Lamo reads PDF, DOCX, XLSX,
PPTX, CSV, JSON and text on device. PDFs are also rendered as images, so the
model can see their layout.

</td>
<td valign="top">

**Context that manages itself**<br>
`ContextTracker` measures the real fill of the KV cache with the model's
tokenizer. Once it passes 60%, older messages are compressed into a summary.

</td>
</tr>
<tr>
<td valign="top">

**Thinking mode**<br>
Chain-of-thought reasoning in a collapsible section with a live indicator.
Available on Gemma 4 E4B, and on Apple Intelligence on iOS 27.

</td>
<td valign="top">

**Guardrails**<br>
A streaming loop detector stops a degenerate generation. It uses three
checks: substring repeats, n-gram flooding and repeated lines.

</td>
</tr>
<tr>
<td valign="top">

**Rich Markdown**<br>
Code blocks with copy, tables, task lists and nested lists. HTML is shown as a
live preview with a source/rendered toggle and full-screen mode.

</td>
<td valign="top">

**Organized chats**<br>
A sidebar groups chats into Pinned, Today, Yesterday, Previous 7 days and
Older. You can search, rename, pin and delete chats with swipes or menus.

</td>
</tr>
</table>

## Agentic tools

The model calls tools on its own while it generates. Every tool has its own
SwiftUI card: a forecast for weather, a timeline for the calendar, sites with
their icons for search. Each tool can be turned off in Settings.

| Tool | What it does |
| :-- | :-- |
| `web_search` | Searches a SearXNG pool, then Brave, then DuckDuckGo. Opens pages automatically when the snippets are thin, and supports time-range filters. |
| `fetch_url` | Reads the article body and drops navigation, ads and cookie banners. Long text is cut at a sentence boundary. |
| `calendar` | Lists, searches and creates EventKit events with a 15-minute alarm. Dates are strictly validated, so an event is never booked on the wrong day. |
| `weather` | Open-Meteo current conditions and up to a 7-day forecast, with sunrise, sunset and wind. |
| `get_location` | CoreLocation with a 120-second cache. Falls back to IP geolocation, and has an IP-only mode. |
| `update_memory` | Stores, reads and deletes facts about the user across conversations. |

These rules keep the tools safe and within the context budget:

- **Failures don't break the answer.** When a city isn't found or a provider
  is down, the model gets a structured `error` with a `hint`, so it can retry.
  A tool error never aborts the response.
- **Results respect the budget.** `AgenticLoopBudget` splits the remaining
  context across loop iterations. It caps results by item count, not only by
  field length, so tool output can't overflow the KV cache.

## Memory

Memory works in a ChatGPT-like way, and everything stays on device:

1. During a reply, the model calls `update_memory` to save a fact.
2. Facts are stored as plain text in SwiftData. The limits are 50 entries and
   3000 characters in total.
3. A new fact is dropped as a duplicate when its similarity to an existing
   fact is above 0.85. Similarity comes from Apple `NLEmbedding` sentence
   embeddings.
4. A fact that contradicts an older one replaces it.
5. Before each request, all facts are added to the system prompt as
   `<memory>` XML.
6. Old facts are pruned by age (a 30-day half-life) and by how often they are
   used. Facts older than 90 days are removed on launch.

## Models

| Model | Size | Download | RAM | Can do |
| :-- | :-- | --: | :-- | :-- |
| **Gemma 4 E4B** | 4B | 3.65 GB | ~6 GB | text, images, tools, thinking |
| **Gemma 4 E2B** | 2B | 2.58 GB | ~3 GB | text, images, tools |
| **Apple Intelligence** | ~3B, built-in | — | system | text and tools; images and thinking on iOS 27 |

**Gemma models.** They come from
[Hugging Face `litert-community`](https://huggingface.co/litert-community) as
`.litertlm` files.

- Downloads run in the background and can resume.
- Each file is checked with SHA-256, and a failed download is retried up to
  3 times.
- You can also import your own `.litertlm`, `.bin` or `.tflite` file from
  Files.

**Apple Intelligence.** It needs an A17 Pro or M1 device or newer.

- The context window is about 4K tokens, so history is capped at ~800 tokens.
- Only temperature applies.
- When the model is unavailable, Lamo tells you why: the device isn't
  supported, Apple Intelligence is turned off, or the model is still
  downloading.

## Getting started

**You need** Xcode 26 or later with the iOS 26.2 SDK on an Apple Silicon Mac,
and a physical iPhone or iPad. The models need 3–6 GB of RAM.

```bash
git clone https://github.com/AlexandrLm/Lamo.git
open Lamo/Lamo.xcodeproj
```

1. Xcode resolves the two local packages on its own:
   `Packages/LiteRT-LM` and `Packages/swift-markdown`.
2. Select your device and run the app with **⌘R**.
3. Open **Settings → Models**. Download Gemma 4 E2B for speed or E4B for
   quality, or pick Apple Intelligence.
4. Start a chat with **⌘N**. **⌘.** stops the generation.

> [!NOTE]
> The repository stores the prebuilt LiteRT-LM binaries in Git LFS. Install
> [git-lfs](https://git-lfs.com) before you clone.

> [!TIP]
> To load large models, Lamo uses the
> `com.apple.developer.kernel.increased-memory-limit` entitlement. It is
> already in `Lamo.entitlements`.

## Architecture

```mermaid
flowchart TB
    U(["User input"]) --> VM["ChatViewModel"]
    VM --> MEM["MemoryService<br/>injects saved facts"]
    VM --> CT["ContextTracker<br/>fits history into the KV budget"]
    VM --> PM["ProviderManager"]
    PM --> L["LiteRTLMProvider<br/>Gemma 4 · Metal"]
    PM --> F["FoundationModelsProvider<br/>Apple Intelligence"]
    L --> S["Token stream<br/>text · thinking · tool call · tool result"]
    F --> S
    S --> RD["RepetitionDetector"]
    S --> TR["ToolRouter → tools"]
    TR -->|result back into context| L
    RD --> VM
```

The app uses MVVM with SwiftData models (`Conversation`, `Message`,
`MemoryEntry`). `ServiceContainer` provides dependencies through protocols
with `.live` and `.mock` implementations, so the view models can be tested.

`ProviderManager` loads the engine once and reuses it across chats:

- **Debounced reloads.** Settings changes within 300 ms are combined into one
  engine reload.
- **Pre-flight checks.** Before loading, it checks the file's size and magic
  bytes, available RAM, and that at least 1 GB of disk is free.
- **Memory pressure.** On a memory warning, the conversation caches are
  dropped.
- **Retries.** Engine creation is retried up to 3 times.
- **KV cache sized to memory.** The cache size comes from
  `os_proc_available_memory()`. It uses a safety factor from 25% to 55% of
  free memory.

### Project layout

| Path | What's inside |
| :-- | :-- |
| `Lamo/Models` | SwiftData models: conversations, messages, memory entries, attachments |
| `Lamo/ViewModels` | `ChatViewModel` (send, stream, retry, stop, edit), `SettingsViewModel` |
| `Lamo/Views` | Chat, tool cards, context panel, HTML preview, settings, sidebar |
| `Lamo/Services` | Providers, engine lifecycle, context and token budget, memory, downloads, attachments |
| `Lamo/Services/Tools` | Tool definitions, registry, router, search providers, web fetcher, calendar, location and weather |
| `Packages/LiteRT-LM` | Local package with the inference runtime (XCFramework) |
| `Packages/swift-markdown` | Local Markdown parsing package |
| `LamoTests` | Swift Testing suites |

## Testing

Run the tests with **⌘U**. They use Swift Testing and cover:

- models;
- token budget math;
- model discovery;
- the repetition detector;
- `ChatViewModel` flows on a mock provider;
- the memory service.

CI (`.github/workflows/ci.yml`) runs `swiftlint --strict`, a build and the
tests on an iPhone simulator.

> [!WARNING]
> The workflow still uses `macos-15` with Xcode 16.2, but the project needs
> the iOS 26.2 SDK. CI won't pass until the runner image is updated.

## Privacy

- Inference, embeddings and memory never leave the device. There is no
  analytics, telemetry or tracking.
- The network is used only by tools: search, page fetch, Open-Meteo, and IP
  geolocation as a fallback.
- Memory lives in SwiftData, settings in `UserDefaults`, and the Brave Search
  key in the Keychain.

## Acknowledgments

[Google LiteRT-LM](https://ai.google.dev/edge/litert-lm) ·
[Gemma](https://huggingface.co/litert-community) ·
[swift-markdown](https://github.com/apple/swift-markdown) ·
[Open-Meteo](https://open-meteo.com) ·
[SearXNG](https://searxng.org)

## Licenses

The Gemma models are licensed under Apache 2.0. The local packages carry
their own licenses: see `Packages/LiteRT-LM` and `Packages/swift-markdown`.

<div align="center">
<br>
<sub>Ask anything. It's running on your device.</sub>
</div>
