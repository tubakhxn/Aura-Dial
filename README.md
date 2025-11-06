# Aura Dial — hand-tracked tone-shifter

This is a small demo that uses your webcam and hand gestures to control an "aura dial" which maps to different tones for an LLM prompt: academic, professional, conversational, and playful.

What it does
- Tracks your hand (index fingertip) using MediaPipe.
- Draws four colored aura blobs on the camera feed.
- Shows a right-side prompt panel with tone-specific text (same prompt, different voices).
- Shows a bottom caption (tweet-like) matching the screenshot style.

Requirements
- Windows PowerShell (you are on Windows)
- Python 3.8+

Install
1. Create and activate a virtual environment (PowerShell):

```powershell
python -m venv .venv; .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

2. If installing mediapipe fails on your system, try upgrading pip and reinstalling:

```powershell
python -m pip install --upgrade pip setuptools wheel
pip install mediapipe
```

Run

```powershell
python main.py
```

Usage
- Point your index finger in the camera. Two white dots and a connecting line will appear; move your finger across the screen to shift emphasis between the four aura blobs.
- Text on the right updates to match the closest/mixed tone.
- Press `q` or `Esc` to quit.

Notes & next steps
- The project simulates the LLM output locally (sample text). If you want live LLM calls (Gemini), you'd wire the dominant/mixed tone into your LLM API calls.
- Visuals (colors, sizes, layout) were tuned to resemble the screenshots; tweak positions in `main.py` if you want different placements.

If you want, I can:
- Add a small GUI to adjust aura positions live.
- Add recorded audio outputs using different TTS voices.
- Wire an actual LLM API (if you provide API access).

---

## Copyright

Copyright (c) 2025 tubakhxn

GitHub: https://github.com/tubakhxn

````

## License

This project is licensed under the MIT License — see the `LICENSE` file for details.

## Contributors

- tubakhxn (https://github.com/tubakhxn) — author, initial implementation and visuals

If you'd like to add more contributors, I can append them here or automate contributor listing from git commits.

