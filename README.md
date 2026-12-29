# IELTS Listening Practice Test — Audio Player (Grades 9–12)

Non-commercial educational static web player supporting a 4-part, 40-question IELTS-style Listening Practice Test built for CanvasLite (`New Quizzes`).

## Contents
- `player.html` — Self-contained HTML5/JS audio player limiting each recording to **3 listens per attempt** (in-memory counter that resets automatically on each new quiz attempt; `BroadcastChannel` prevents overlapping audio; no pause/resume, no rewind/seeking, no download button; paired with unlimited classroom quiz attempts). Note: refreshing the page mid-attempt also resets the counter.
- `index.html` — Teacher preview page displaying all four recordings.
- `audio/part1.mp3`–`part4.mp3` — Four synthesized English listening recordings (~10.46 MB total, 96 kbps mono, generated with Microsoft Edge Neural TTS).

## Verified Public Sources
- Part 1: The Duke of Edinburgh's Award (`https://www.dofe.org/do/timescales/`)
- Part 2: The Eden Project (`https://www.edenproject.com/visit/whats-here/rainforest-biome`)
- Part 3: U.S. Environmental Protection Agency (`https://www.epa.gov/heatislands`)
- Part 4: NOAA National Ocean Service (`https://oceanservice.noaa.gov/facts/bioluminescence.html`)

Prepared on December 29, 2026 for classroom listening assessment use only.
