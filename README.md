# HydroCaption Desktop

**Listen once per song. Caption, curate, invert, and compare your audio library locally — with zero Python runtime required.**

HydroCaption Desktop is a native **macOS** and **Windows** audio and music captioning workbench built on Tauri v2 and pure Rust, featuring a built-in **JSON-RPC 2.0 stdio MCP Operator Seat (26 tools)** and the **Prompt Gen** audio-inversion studio.

This repository ([github.com/MushroomFleet/hydrocaption-desktop](https://github.com/MushroomFleet/hydrocaption-desktop)) is the **official public release distribution** for HydroCaption Desktop installers (macOS Apple Silicon & Windows x64). Active source development continues privately under [MushroomFleet](https://github.com/MushroomFleet/).

---

## What HydroCaption Is For

Training music models, building audio LoRAs, organizing large sound libraries, and iterating on generative music prompts all hit the same bottleneck: turning raw audio files into consistent, verified, model-ready descriptions without re-uploading tracks for every downstream format.

HydroCaption solves this with a **listen-once, format-many** local architecture:

1. **Measure locally offline** — scans nested audio folders, deduplicates identical recordings by SHA-256 content hash, ingests artist metadata (`catalog.csv`, `.meta.json`) and lyrics (`.lyrics.txt`, `.lrc`), and computes objective DSP measurements locally (**tempo BPM**, **musical key**, **integrated EBU R128 LUFS**, and **peak dBFS**) with zero network calls.
2. **Write model-agnostic Caption Records** — stores a structured `<filename>.hydro.json` sidecar beside each audio file (or in a mirrored directory tree) capturing summaries, genres, moods, energy arcs, instrumentation, vocals, timestamped structure, production/mix traits, sound design, tags, and confidence scores.
3. **Operate API-key-free via MCP or via Gemini API** — let **Antigravity** (using Gemini Neon, Helium, Hydrogen, or any audio-capable agent model) attach directly to HydroCaption's built-in **MCP Operator Seat (`--mcp`)** with **no API key**, or run concurrent interactive and bulk Gemini Batch jobs with a stored `GEMINI_API_KEY`.
4. **Curate, invert, and evaluate** — organize tracks into **Output Collections** for dataset export (`lora_folder`, `jsonl`, `txt_only`, `sidecars`), translate saved captions into target-model generation prompts via **Markdown Rulebooks** (`11 · Prompt Gen`), and score generated audio back against its prompt in **Compare** (`05 · Compare`).

---

## Downloads & Installation

Download the latest installers from **[GitHub Releases](https://github.com/MushroomFleet/hydrocaption-desktop/releases)**. Both platforms ship as standalone native apps with static `ffmpeg` and `ffprobe` sidecars bundled — no Python or external FFmpeg installation required.

### macOS (Apple Silicon — `aarch64`)
- **Signed, Apple-notarized, and stapled disk image:** `HydroCaption_<version>_aarch64.dmg`
- Open the `.dmg` and drag **HydroCaption.app** into `/Applications`.
- API keys (when used) are stored securely in **macOS Keychain**.

### Windows (64-bit — `x64`)
- **NSIS Setup Installer:** `HydroCaption_<version>_x64-setup.exe` *(~62 MB LZMA-compressed; lets you choose Per-User `%LOCALAPPDATA%\HydroCaption` or Per-Machine `C:\Program Files\HydroCaption` installation)*
- **WiX MSI Installer:** `HydroCaption_<version>_x64_en-US.msi` *(~85 MB; standard Windows Installer package for per-machine `C:\Program Files\HydroCaption` installation)*
- API keys (when used) are stored securely in **Windows Credential Manager**.
- Microsoft Edge WebView2 Runtime is preinstalled on Windows 10/11 (and automatically bootstrapped if absent).

> **Windows SmartScreen Notice:** Windows installers are **unsigned by design**. On first run, Windows Defender SmartScreen will show *"Windows protected your PC"* — click **More info → Run anyway** to install.

---

## Workbench Overview (11 Views)

| # | View | What It Does |
|---|---|---|
| `01` | **Library** | Initialize `.hydrocaption/`, recursively scan audio (`.wav`, `.flac`, `.mp3`, `.m4a`, `.aac`, `.ogg`, `.aiff`, `.aif`), deduplicate by SHA-256, run offline DSP measurement (tempo, key, LUFS, peak), estimate token cost, and inspect `.hydro.json` sidecars. |
| `02` | **Caption & Batch** | Run concurrent interactive captioning with live progress, cancellation, optional verification pass, and dry-run previews — or submit, poll, and collect bulk Gemini Batch jobs. |
| `03` | **Review** | Stratified human QA review with native audio playback, clickable timestamped section seeking, keyboard scoring (`←`/`→`, `Space`, `1`–`5`), hallucination flags, SQLite persistence, and `ratings.json` import/export. |
| `04` | **Formatters** | Preview and batch-render `prose`, `tags`, custom Jinja2 `template:<name>`, and cached `restyle:<name>` captions directly from stored sidecars without re-sending audio. |
| `05` | **Compare** | Evaluate a generated audio clip against its original prompt (adherence score, matches, misses, extras, rationale, and revised prompt). |
| `06` | **Quality & Report** | Track prompt coverage, token usage, failure diagnostics, per-section review scorecards, hallucination rates, primary-genre agreement, and multi-run consistency checks. |
| `07` | **Settings** | Manage `GEMINI_API_KEY` in macOS Keychain / Windows Credential Manager (with env fallback), inspect bundled `ffmpeg`/`ffprobe` diagnostics, and edit `.hydrocaption/config.toml`. |
| `08` | **Operator Seat** | Live monitor for the built-in **API-key-free 26-tool MCP Operator Seat**, active instruction & collection sync, Force Release Seat recovery, and one-click Antigravity MCP config JSON copy. |
| `09` | **Instructions** | Custom Instructions Studio for authoring, editing, and versioning `.hydrocaption/prompts/*.toml` profiles in normative `listening` mode or lightweight `custom` output mode with drift-guard warnings. |
| `10` | **Collections** | Group captioned tracks into named Output Collections, preview captions across formatters, and export curated training bundles (`lora_folder`, `jsonl`, `txt_only`, `sidecars`). |
| `11` | **Prompt Gen** | Audio-inversion studio translating saved Caption Records into target-model prompts guided by selectable **Markdown Rulebooks** — including three built-in guides (**ACE Music V1 Flash**, **Google Lyria 3.5**, **Stable Audio Signatures**) plus custom `.md` guides (import, create, edit, delete), per-run Steering Notes, 4-layout export (`markdown_sheet`, `jsonl`, `txt_folder`, `beside_audio`), and one-click **Send to Compare →** handoff. |

---

## Connecting Antigravity (API-Key-Free MCP Operator Seat)

Open **08 · Operator Seat** inside HydroCaption and click **Copy MCP Config JSON** to copy the exact installed binary path automatically, or add one of the entries below to your Antigravity `mcp_config.json`:

**Windows (Per-Machine Install):**
```json
{
  "mcpServers": {
    "hydrocaption": {
      "command": "C:\\Program Files\\HydroCaption\\hydrocaption-desktop.exe",
      "args": ["--mcp"]
    }
  }
}
```
*(For Windows per-user NSIS installs, use `C:\\Users\\<YourName>\\AppData\\Local\\HydroCaption\\hydrocaption-desktop.exe`.)*

**macOS (Apple Silicon):**
```json
{
  "mcpServers": {
    "hydrocaption": {
      "command": "/Applications/HydroCaption.app/Contents/MacOS/hydrocaption-desktop",
      "args": ["--mcp"]
    }
  }
}
```

When HydroCaption is open, `--mcp` automatically syncs to your currently loaded library, active instruction profile, active Prompt Gen rulebook, and target Output Collection via SQLite WAL + `active_session.json`. Headless sessions can also pass `--library <PATH>` or call the `open_library` MCP tool.

---

## Privacy & Local-First Design

- **Local storage:** All indexes, measurements, captions, collections, and reviews live inside your music folder's `.hydrocaption/` directory and adjacent `.hydro.json` sidecars.
- **No forced cloud API key:** Use the built-in MCP Operator Seat to keep captioning, verification, comparison, and Prompt Gen inside your existing Antigravity workflow without configuring `GEMINI_API_KEY`.
- **Artist & lyrics safeguards:** Real artist names are redacted during captioning and Prompt Gen inversion; verbatim lyric transcription is disallowed and lyrics can be disabled per library in Settings.
- **OS-native credential storage:** Optional Gemini API keys are stored only in macOS Keychain or Windows Credential Manager — never written to `config.toml` or logs.

---

## License & Third-Party Notices

- **HydroCaption Desktop:** Licensed under the terms in [LICENSE](LICENSE) (`Copyright (c) 2026 Drift Johnson (MushroomFleet). All rights reserved.`). Official unmodified installers are free to use for personal, academic, research, and commercial end-use.
- **Third-Party Software Attributions:** Complete open-source attributions, bundled `ffmpeg`/`ffprobe` (GPL-3.0-or-later, invoked solely as separate external subprocesses) source links, and runtime license notices are published in:
  - [3RD_PARTY_NOTICES_WINDOWS.md](3RD_PARTY_NOTICES_WINDOWS.md)
  - [3RD_PARTY_NOTICES_MACOS.md](3RD_PARTY_NOTICES_MACOS.md)

---

## 📚 Citation

### Academic Citation

If you use this codebase in your research or project, please cite:

```bibtex
@software{hydrocaption_desktop,
  title = {HydroCaption Desktop: Dedicated Music and Audio Captioning Workbench with Built-In MCP Operator Seat and Prompt Gen Studio},
  author = {Drift Johnson},
  year = {2026},
  url = {https://github.com/MushroomFleet/hydrocaption-desktop},
  version = {1.0.5}
}
```

### Donate:

[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)
