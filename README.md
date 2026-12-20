# Facebook Page Summarizer

A zero-dependency Python desktop and CLI app (also packaged as standalone Windows `.exe` files) that reads a Facebook page open in a dedicated browser window (Google Chrome when installed, or your system default browser such as Edge, Firefox, or Brave), scrolls back through either the **last N posts** (default **15**) or the **last N days** (optional, e.g. 5), and writes a **one-line summary** of each post followed by its post link. It also lets you **search all saved sites** for any word, phrase, or user via a popup window, and **post to selected saved groups**.

## Why a Dedicated Browser Window?

Modern browsers restrict external scripts from attaching to tabs in your everyday profile. This app prefers **Google Chrome** when installed, and automatically falls back to your **Windows default browser** (Edge, Firefox via WebDriver BiDi, Brave, Vivaldi, Opera, etc.) if Chrome is not installed. It launches a dedicated window with a persistent local profile (`chrome_profile/` for Chromium browsers or `firefox_profile/` for Firefox) on remote debugging port `9225`, so you sign into Facebook **once** and then browse to any page you want to summarize, search, or post to.

## Quick Start (Desktop Window)

1. Double-click **`FacebookPageSummarizer.exe`** (standalone Windows app, no Python required) — or **`Launch Facebook Summarizer.bat`** / `python fb_summarizer.py`.
2. Click **Open Facebook Browser**. Sign into Facebook the first time (your login stays saved in `chrome_profile/`).
3. Navigate to any Facebook Page, Group, or Profile feed in that window — any page or group you open is automatically added to **`saved_pages.json`** (shown in the **Saved Pages** bar).
4. Click **Summarize Open Page** for the current tab, **Summarize All Saved** to open and examine every tracked page in turn, **Search Saved Sites** to search across saved sites for a word, phrase, or user in a popup window, or **Post to Groups** to publish a post (text plus optional image(s) or video) to one or more checked saved groups/sites. By default, the app summarizes the **Last 15 posts** (or switch the radio button to **Last N days**).

Summaries appear in the window in a **14pt** font with a clickable link after each summary and a **Keep checkbox before each summary**. Check the summaries you want to keep, then click **Delete All Unchecked** to remove the rest and update the saved reports. Reports are automatically saved to `reports/` as both `.md` and `.json`.

## Search Saved Sites (Popup Window)

Click **Search Saved Sites** in the **Saved Pages** bar to open the search popup:

1. Enter a **word**, **phrase**, or **user / author name** to search for.
2. Choose the match mode: **All (Word, Phrase, or User)**, **Whole Word**, **Exact Phrase**, or **User / Author**, plus optional **Case-sensitive** matching.
3. Choose the source: **Live Browser** (searches each checked saved site in your dedicated browser, using Facebook's native group search when available with automatic feed fallback) or **Saved Reports (Offline)** (searches all previously saved JSON reports in `reports/` instantaneously without launching a browser).
4. All enabled saved sites are checked by default (with **Select All**, **Select None**, and **Refresh List** helpers). Click **Search Selected Sites** — matching posts render directly into the main window's output textbox with highlighted query terms and clickable links, where they can be copied (**Copy Results**) or saved (**Save As...**) as `.md`, `.json`, `.csv`, or `.txt`.

## Post to Groups (Saved Sites)

Click **Post to Groups** in the **Saved Pages** bar to open the posting dialog:

1. Check one or more saved groups/sites (with **Select All**, **Select None**, and **Refresh List** helpers).
2. Enter your post text in the **Post Text** box.
3. Optionally attach one or more images (**Add Image...**) or a video (**Add Video...**).
4. Click **Post to Selected** (or check **Test / Dry Run** first to fill the composer and attach media without clicking Post). Progress and per-group outcomes stream into the results log, and **Stop** cancels remaining groups.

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

# 4. Search across all saved sites for a word, phrase, or user
python fb_summarizer.py --search-saved "winter tires" --search-mode phrase
python fb_summarizer.py --search-saved "Alice Driver" --search-mode user --search-source reports

# 5. Post text and/or an image or video to one or more saved groups/sites
python fb_summarizer.py --post-to-groups --post-target 1 --post-target teslatips --post-text "Hello everyone!" --media photo.jpg
python fb_summarizer.py --post-to-groups --post-target all --post-text-file post.txt --media clip.mp4 --dry-run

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
| `cdp_client.py` | Pure-stdlib Chrome DevTools Protocol + Firefox WebDriver BiDi client & default-browser launcher |
| `fb_extractor.py` | Live Facebook DOM reader (`See more` expansion, React fiber + deobfuscated timestamps, auto-scroll) |
| `fb_search.py` | Saved-sites search engine (word, phrase, or user across live browser or offline saved reports) |
| `fb_poster.py` | Automated browser poster for saved Facebook groups/pages (multiline text + image/video uploads + dry-run) |
| `fb_parser.py` | Timestamp parsing, post deduplication, pinned-post-aware filtering, saved-HTML parser |
| `saved_pages.py` | Persistent registry of opened Facebook pages/groups (`saved_pages.json`) |
| `summarizer.py` | Built-in extractive + optional LLM one-line summarizer and single/multi-page formatters |
| `FacebookPageSummarizer.spec` | PyInstaller build spec for GUI + CLI executables |
| `build/build_exe.bat` | One-command reproducible `.exe` builder |
| `Launch Facebook Summarizer.bat` | Windows Python launcher |
| `tests/test_fb_summarizer.py` | Unit + GUI + live headless Chrome CDP integration test suite |
| `tests/exe_test.py` | Standalone `.exe` stripped-environment CLI + GUI smoke test |
