# Windows Instant Replay Wiki — Architecture & Quickstart

## Capture & Ring Buffer Architecture

1. **Video Capture:** Desktop Duplication / FFmpeg hardware-accelerated pipeline writing segmented GOP chunks into a fixed-size circular RAM or disk buffer.
2. **Audio Capture:** Low-latency WASAPI loopback + microphone mix synchronized to video PTS.
3. **Instant Save:** Triggering the save hotkey remuxes the active ring buffer into a clean `.mp4` with zero re-encoding overhead.

Download the latest portable Win64 build from [Releases](https://github.com/ShinraBanshouNoRyuushin/Windows-Instant-Replay/releases/latest).
