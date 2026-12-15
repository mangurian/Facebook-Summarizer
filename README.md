# Facebook Page Summarizer

A zero-dependency Python desktop and CLI app (also packaged as standalone Windows `.exe` files) that reads a Facebook page open in a dedicated Chrome/Edge window, scrolls back through either the **last N posts** (default **15**) or the **last N days** (optional, e.g. 5), and writes a **one-line summary** of each post followed by its post link.

## Why a Dedicated Browser Window?

Modern Chrome and Edge block external scripts from attaching to tabs in your everyday profile. This app launches its own Chrome/Edge window with a persistent local profile (`chrome_profile/`) on Chrome DevTools port `9225`, so you sign into Facebook **once** and then browse to any page you want to summarize.

## Quick Start (Desktop Window)

1. Double-click **`FacebookPageSummarizer.exe`** (standalone Windows app, no Python required) — or **`Launch Facebook Summarizer.bat`** / `python fb_summarizer.py`.
2. Click **Open Facebook Browser**. Sign into Facebook the first time (your login stays saved in `chrome_profile/`).
3. Navigate to any Facebook Page, Group, or Profile feed in that window — any page or group you open is automatically added to **`saved_pages.json`** (shown in the **Saved Pages** bar).
4. Click **Summarize Open Page** for the current tab, or **Summarize All Saved** to open and examine every tracked page in turn. By default, the app summarizes the **Last 15 posts** (or switch the radio button to **Last N days**).

Summaries appear in the window in a **14pt** font with a clickable link after each summary and a **Keep checkbox before each summary**. Check the summaries you want to keep, then click **Delete All Unchecked** to remove the rest and update the saved reports. Reports are automatically saved to `reports/` as both `.md` and `.json`.

## Tracked / Saved Pages (`saved_pages.json`)

Every Facebook Page, Group, or Profile you open in the dedicated browser window is automatically canonicalized and recorded in `saved_pages.json` (ignoring utility views like notifications, settings, photos, or login pages). You can manage or batch-scan the list from either the GUI or CLI.

## Command-Line Usage

You can run either `dist\fb-summarizer.exe` or `python fb_summarizer.py`:

```bash
# 1. Launch the dedicated browser window (sign in once, open any Facebook page)
python fb_summarizer.py --open-browser

# 2. Summarize the currently open Facebook tab (default: last 15 posts)
python fb_summarizer.py --cli

# 3. Manage and batch-examine saved pages
python fb_summarizer.py --list-pages
python fb_summarizer.py --add-page "https://www.facebook.com/groups/770970497497556" --page-name "Tesla Owners Club"
python fb_summarizer.py --remove-page 1
python fb_summarizer.py --scan-saved

# Customize post count or switch to last N days
python fb_summarizer.py --cli --posts 25
python fb_summarizer.py --scan-saved --posts 15
python fb_summarizer.py --cli --days 5 --format markdown --output summary.md
python fb_summarizer.py --cli --days 5 --format csv --output posts.csv
python fb_summarizer.py --cli --url "https://www.facebook.com/SomePage"

# Offline fallback: summarize a page saved from your browser (Ctrl+S -> Webpage, Complete)
python fb_summarizer.py --cli --html-file saved_page.html
```

## Building Standalone Windows Executables

Run `build\build_exe.bat` from this folder (uses Python 3.13 + an isolated `build\venv`). It generates:

- `FacebookPageSummarizer.exe` (and `dist\FacebookPageSummarizer.exe`) — windowed desktop GUI
- `dist\fb-summarizer.exe` — console CLI

## One-Line Summarization Modes

- **`auto` (default):** If a local OpenAI-compatible server (such as LM Studio on `http://127.0.0.1:1234/v1`) has a model loaded, uses it to write crisp one-sentence summaries; otherwise uses the built-in zero-dependency extractive summarizer immediately.
- **`extractive`:** Fast, offline, deterministic one-line summaries with boilerplate/hashtag/URL cleanup.
- **`llm`:** Forces an OpenAI-compatible `/v1/chat/completions` endpoint (`--llm-url`, `--llm-model`, `--llm-api-key`, or `OPENAI_BASE_URL` / `OPENAI_MODEL` / `OPENAI_API_KEY`).

## Files

| File | Purpose |
|---|---|
| `FacebookPageSummarizer.exe` | Standalone Windows GUI executable (no Python needed) |
| `dist/fb-summarizer.exe` | Standalone Windows CLI executable |
| `fb_summarizer.py` | Main entry point (Tkinter GUI + CLI) |
| `cdp_client.py` | Pure-stdlib Chrome DevTools Protocol WebSocket client & browser launcher |
| `fb_extractor.py` | Live Facebook DOM reader (`See more` expansion, React fiber + deobfuscated timestamps, auto-scroll) |
| `fb_parser.py` | Timestamp parsing, post deduplication, pinned-post-aware filtering, saved-HTML parser |
| `saved_pages.py` | Persistent registry of opened Facebook pages/groups (`saved_pages.json`) |
| `summarizer.py` | Built-in extractive + optional LLM one-line summarizer and single/multi-page formatters |
| `FacebookPageSummarizer.spec` | PyInstaller build spec for GUI + CLI executables |
| `build/build_exe.bat` | One-command reproducible `.exe` builder |
| `Launch Facebook Summarizer.bat` | Windows Python launcher |
| `tests/test_fb_summarizer.py` | Unit + GUI + live headless Chrome CDP integration test suite |
| `tests/exe_test.py` | Standalone `.exe` stripped-environment CLI + GUI smoke test |
