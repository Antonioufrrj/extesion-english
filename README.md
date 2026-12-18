# YouTube Click Highlighter

A Chrome extension that enhances your YouTube learning experience by making subtitles interactive. Click on any word in the video captions to highlight it with colors — similar to Language Reactor — and track your vocabulary progress over time.

## Features

- **Clickable captions** — The extension replaces YouTube's native captions with its own caption overlay, where every word is individually clickable
- **Color cycle** — Click a word to cycle through: no color → green → yellow → no color
- **Persistent highlights** — Marked words are saved and automatically highlighted every time they appear in any video
- **Caption toggle** — The player button (right side of the player) includes an ON/OFF toggle to enable or disable the custom captions
- **Side panel over the video** — A collapsible panel with two tabs:
  - **Legendas** — Full transcript for the current video, synced with playback (the active line is highlighted as the video plays). Click any timestamp to jump to that moment
  - **Palavras Salvas** — Top 20 most frequent words (excluding green-marked words), clickable to assign colors. Includes **Exportar / Importar** (JSON backup of colors, frequencies, vocabulary history and exposure history) and an **Análise** button
- **Word frequency tracking** — Counts how many times each word appears across all videos, stored persistently
- **Exposure time tracking** — Counts how many seconds per day you spend watching English videos with captions, stored per day
- **Vocabulary snapshots** — Saves a daily snapshot of your known-word count to build a progress history
- **Analytics dashboard** — An `analytics.html` page (opened via the **Análise** button) with Chart.js graphs: known words over time, exposure minutes for the last 7 days, exposure totals per week, and stats (known words, total exposure, tracked days). It also supports manually adding exposure time, and exporting/importing all metrics
- **Sync everywhere** — Marking a word in the caption, transcript panel or saved-words tab reflects everywhere instantly

## Color Meaning

| Color  | Meaning |
|--------|---------|
| 🟢 Green  | Known word — excluded from frequency tracking |
| 🟡 Yellow | Word to study — tracked and shown in saved words |
| No color | Neutral — tracked for frequency analysis |

## Requirements

The transcript panel and custom captions require a small local Python server that fetches YouTube transcripts (this avoids CORS and blocking issues from the extension itself):

- Python 3
- `pip install flask flask-cors youtube-transcript-api browser-cookie3`

The server reads your browser cookies (Chrome/Firefox) automatically for authenticated YouTube requests, so keep YouTube open and logged in before starting it.

## Installation

### 1. Local transcript server

```bash
pip install flask flask-cors youtube-transcript-api browser-cookie3
python server.py
```

The server runs at `http://localhost:5000` with:

- `GET /transcript?v=VIDEO_ID[&lang=en]` — returns the transcript lines (with in-memory cache, 1h TTL)
- `GET /health` — status, cookie detection and cache size

On Windows you can also use `start_server.bat` to launch it in the background (a shortcut placed in `shell:startup` starts it with Windows) and `stop_server.bat` to stop it.

The server sends the `Access-Control-Allow-Private-Network` header required by Chrome's Private Network Access policy, which allows the HTTPS YouTube page to fetch from `localhost`.

### 2. Chrome extension

1. Clone or download this repository
2. Open Chrome and go to `chrome://extensions`
3. Enable **Developer mode** (top right toggle)
4. Click **Load unpacked** and select the project folder
5. Make sure the transcript server is running, then open any English YouTube video with subtitles available

## Usage

- Click the button injected on the right side of the video player to open/close the panel; use its ON/OFF area to toggle the custom captions
- Click any word in the caption overlay or in the transcript panel to highlight it
- Click a timestamp in the **Legendas** tab to seek the video to that moment
- Switch to the **Palavras Salvas** tab to see your most frequent words and click them to assign colors
- Use **Exportar / Importar** to back up or restore your progress as JSON
- Click **Análise** to open the dashboard with your vocabulary and exposure charts

## Tech Stack

- Vanilla JavaScript (no frameworks)
- Chrome Extension Manifest V3 (with `privateNetworkAccess` permission for localhost fetches)
- `chrome.storage.local` for word colors, frequencies, vocabulary history and exposure history
- `MutationObserver` for caption and player detection
- Python/Flask local server with `youtube-transcript-api` and `browser-cookie3`
- Chart.js for the analytics dashboard

## File Structure

```
├── manifest.json       # Chrome extension manifest (MV3)
├── content.js          # Main extension logic (captions, panel, tracking)
├── style.css           # Styles for panel and caption highlights
├── analytics.html      # Analytics dashboard page
├── analytics.js        # Dashboard logic (charts, export/import)
├── chart.min.js        # Chart.js bundled for the dashboard
├── server.py           # Local transcript server (Flask)
├── start_server.bat    # Starts the server in background (Windows)
├── stop_server.bat     # Stops the server (Windows)
└── cookies.txt.example # Reference for the Netscape cookies file format
```

## Roadmap

- [ ] Filter words by color in the saved tab
- [ ] Support for multiple languages
- [ ] Word review mode (spaced repetition of yellow-marked words)
