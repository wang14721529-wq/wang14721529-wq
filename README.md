# Hi, I'm `wang14721529-wq` 👋

Student developer building **local-first AI tools, MCP servers, and lightweight Windows utilities** — zero bloat, privacy-first, cross-platform tested.

## Featured Projects

| Project | Category | What it does | Stack / Highlights |
| :--- | :--- | :--- | :--- |
| **[ctxslim](https://github.com/wang14721529-wq/ctxslim)** | MCP / Context | Local SQLite FTS5 context compressor & MCP server for Claude Code, Codex CLI, and Cursor | Zero deps · 99.6% reduction on 2,001-line build logs · BM25 recall |
| **[windive](https://github.com/wang14721529-wq/windive)** | Computer Use / MCP | Windows-first real-time desktop agent, per-line SSE action streaming & Reaction/FPS benchmark | Win32 SendInput · SafetyGuard · Esc×2 kill-switch · Web arena |
| **[funasr-web](https://github.com/wang14721529-wq/funasr-web)** | Offline ASR | Local Chinese speech-to-text web workbench & CLI (`Paraformer` + `FSMN-VAD` + `CT-Punc`) | Hotwords · timestamps · SRT/ASS/DOCX export · 8 GB VRAM friendly |
| **[filelink](https://github.com/wang14721529-wq/filelink)** | Networking | Cross-platform LAN file transfer with UDP discovery & resumable TCP streams | Zero-dep core · SHA-256 verification · CLI + PyQt6 UI |
| **[poem2image](https://github.com/wang14721529-wq/poem2image)** | Local AI Art | Classical Chinese poetry to ink-wash paintings via local ComfyUI & optional LLM | Imagery detection · storyboards · default 25 steps · Mock CI |
| **[qingting-player](https://github.com/wang14721529-wq/qingting-player)** | Desktop Audio | Lightweight PyQt6 local music player (`轻听`) with pinyin search & silent tray | Single-instance IPC · M3U/JSON playlists · zero popup balloons |
| **[matemirror](https://github.com/wang14721529-wq/matemirror)** | Android Tools | PyQt6 mirroring & control shell around `scrcpy` and `adb` | Wireless ADB helper · dry-run preview · zero binaries bundled |
| **[audiotrim](https://github.com/wang14721529-wq/audiotrim)** | Audio CLI | Envelope head/tail silence trim (keeps inner rests) + two-pass EBU R128 loudnorm | Zero Python deps · plain `ffmpeg` (no `ffprobe` needed) |
| **[diskscan](https://github.com/wang14721529-wq/diskscan)** | System CLI | Read-only disk usage & duplicate finder safe around Windows junctions & hard links | Zero deps · `blake2b` verification · NTFS accurate totals |

## Engineering Principles

- **Local-first & private**: No hidden telemetry, no mandatory cloud uploads, no bundled model weights or secrets.
- **Tested on CI**: Every repository runs automated `pytest` suites across **Windows and Ubuntu (Python 3.10 & 3.12)**.
- **Clean packaging**: Standard `src/` layout, MIT license, bilingual English / 简体中文 documentation, and tagged GitHub Releases.

## Links

- All Repositories: [github.com/wang14721529-wq?tab=repositories](https://github.com/wang14721529-wq?tab=repositories)
- PyPI packages: published [`windive`](https://pypi.org/project/windive/), [`filelink`](https://pypi.org/project/filelink/), [`audiotrim`](https://pypi.org/project/audiotrim/) · preparing release: `ctxslim`, `ntfs-diskscan`
