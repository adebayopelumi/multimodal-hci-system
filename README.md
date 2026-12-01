<p align="center">
  <img src="docs/images/icon.png" width="112" alt="MHCI Assistant app icon">
</p>

<h1 align="center">MHCI Assistant</h1>

<p align="center">
  <b>Multimodal Human–Computer Interaction</b><br>
  A multimodal assistant that lets people control a Mac with their voice and hand gestures.<br>
  Say “Hey Jarvis” and ask in plain English, or point, swipe and click in the air.
</p>

<p align="center">
  Python · Electron · React · MediaPipe · Whisper · OpenAI · Kokoro TTS · AppleScript
</p>

<!-- Demo video: edit this file on github.com and drag the .mp4 onto this line (up to 10 MB on a free plan). -->

![The MHCI Assistant dashboard running in Voice + Gesture mode](docs/images/dashboard.png)

## Overview

### Hands-free computing, in plain language

MHCI Assistant runs alongside your apps. It listens for a wake word, understands what you ask, plans the steps and carries them out, and it tracks your hand through the webcam so you can scroll, click and swipe without touching anything. It is built for accessibility and for moments when your hands are busy.

Things you can say:

- “open Spotify and play Wizkid”
- “open YouTube and play the latest MrBeast video”
- “message Mum on WhatsApp saying I'm on my way”
- “turn the volume down”

**Voice commands.** Wake word, on-device speech recognition and an AI planner that turns one sentence into up to six actions: open apps and sites, play music and videos, search, write notes, draft messages and emails, set timers, change volume and brightness.

**Hand gestures.** Real-time hand tracking from a normal webcam. Eight gestures move the cursor, left and right click, scroll, swipe to the next or previous slide, photo or song, and take a screenshot.

**Desktop app.** A native macOS app to start and stop the assistant, choose voice, gesture or both, watch the camera and microphone live, review everything it did, and set it to start at launch. Dark and light themes.

| **0.9 s** | **55** | **6** | **8** |
| :---: | :---: | :---: | :---: |
| Speech-to-text on the device, down from 3.5–6 s with a cloud service | Action types the planner can combine | Steps per spoken command, e.g. “open Spotify and play Wizkid” | Hand gestures, recognised from a regular webcam |

## The app: one screen to run everything

The Dashboard (shown above) has four parts:

1. **Mode and power.** Pick Voice, Gesture or both, then Start. Switching modes while running restarts the engine on the fly.
2. **Live camera.** A mirrored camera preview, so the image moves the same way as your hand while gestures are tracked.
3. **Voice meter.** Driven by the real microphone signal (Web Audio frequency analysis), so it rises and falls with how loudly you speak.
4. **Activity feed.** Every command heard, gesture seen and action taken, streamed from the Python engine as structured events.

## How voice works: from “Hey Jarvis” to done, in about two seconds

| Step | What happens | Time |
| --- | --- | --- |
| 1. Wake word | Listens for “Hey Jarvis” on the device with openWakeWord. | always on |
| 2. Listen | Voice activity detection ends the recording as soon as you stop talking. | ~0.7 s after speech |
| 3. Transcribe | OpenAI Whisper runs locally; AssemblyAI is the cloud fallback. | ~0.9 s |
| 4. Plan | Simple phrases match instantly; anything else goes to an LLM that returns a JSON plan. | instant · ~1 s |
| 5. Act | Runs each step with AppleScript, system mouse and keyboard events, URLs and app APIs. | 55 action types |
| 6. Reply | Confirms out loud in a natural voice (Kokoro, on-device). | smooth playback |

### Example

**You say:** “Hey Jarvis… open YouTube and play the latest MrBeast video”

**The planner returns:**

```json
{
  "actions": [
    { "intent": "youtube_play",
      "params": { "query": "MrBeast", "latest": true } }
  ],
  "say": "Playing the latest MrBeast video."
}
```

**The assistant:**

- Finds the newest upload with yt-dlp
- Opens it in the browser and starts playback
- Says what it’s playing
- Logs it on the Dashboard

**Also understands:** “set a timer for 10 minutes”, “find restaurants near me”, “make it brighter”, “open my downloads”, “lock my Mac”, “next song”.

## How gestures work: a webcam becomes a touchless mouse

MediaPipe Hands finds **21 landmarks** on your hand in every frame. Hand shapes are normalised for position and size, then matched against about **1,450 recorded samples**. Swipes come from the path of the wrist over time, and clicks from quick finger taps.

Each gesture must hold for several frames and has a short cooldown, so stray movements don’t trigger anything.

| Gesture | What it does |
| --- | --- |
| Move cursor | The pointer follows your hand, with smoothing |
| Left / right click | A quick tap of the finger |
| Scroll up / down | Hold the hand shape to keep scrolling |
| Swipe left / right | Previous or next slide, photo or song, depending on the app |
| Screenshot | Captures the screen |

![Animated guides for each of the eight gestures](docs/images/gestures.png)

*Animated guides for each gesture, from the app’s Help screen.*

**Pipeline:** camera frame → 21 hand landmarks → shape and motion classifiers → stabilisers → mouse and keyboard events

## Interface: designed to stay out of the way

![The History screen](docs/images/history.png)

**History.** Everything heard, seen and done, with filters by type and search. The log lives in memory only and starts empty each launch.

<table>
  <tr>
    <td width="50%"><img src="docs/images/settings.png" alt="The Settings screen"></td>
    <td width="50%"><img src="docs/images/dashboard-light.png" alt="The Dashboard in the light theme"></td>
  </tr>
  <tr>
    <td><b>Settings.</b> Theme, start on launch with a chosen mode, and clearing the log.</td>
    <td><b>Light theme.</b> Both themes share one set of design tokens.</td>
  </tr>
</table>

## Architecture: a desktop shell around a Python engine

```mermaid
flowchart LR
    UI["App window<br/>React 19 · Tailwind CSS v4"]
    Main["Electron main<br/>Node.js"]
    Engine["Python engine<br/>Voice · Gesture · Audio player"]
    OS["The computer<br/>macOS (Windows layer too)"]
    UI <-->|IPC| Main
    Main <-->|stdout JSON| Engine
    Engine -->|actions| OS
```

- **App window** (React 19, Tailwind CSS v4): Dashboard, History, Settings and Help; live camera and mic meter; turns engine events into the activity feed; saves settings and applies the theme before first paint.
- **Electron main** (Node.js): starts the engine in its own process group, streams its output to the window, stops everything cleanly (terminate, then force), and is packaged as a macOS app.
- **Python engine:** separate processes that run together or alone. **Voice** handles the wake word, Whisper, the planner and the dispatcher. **Gesture** runs MediaPipe, OpenCV and the classifiers. The **audio player** plays replies glitch-free.
- **The computer** (macOS, with a Windows layer too): apps and windows, mouse and keyboard events, the browser, YouTube and Spotify, Notes, Reminders and Mail drafts, volume, brightness and Wi-Fi.

Each engine prints one JSON line per event, shown live in the activity feed:

```json
{"type": "GESTURE", "label": "Swipe right", "intent": "next_action"}
```

### Tech stack

| Area | Tools |
| --- | --- |
| Interface | Electron, React 19, Vite, Tailwind CSS v4, Framer Motion, Web Audio |
| Speech and language | openWakeWord, OpenAI Whisper, AssemblyAI, OpenAI (JSON planning), Kokoro TTS |
| Computer vision | MediaPipe Hands, OpenCV, NumPy, custom gesture classifiers |
| Automation | AppleScript, Quartz events (PyObjC), yt-dlp, Spotify; pyautogui and pywin32 on Windows |

## Engineering highlights

- **4–6× faster speech recognition, on the device.** Moving from a cloud upload-and-poll flow (3.5–6 s) to local Whisper (~0.9 s) made commands feel instant and keeps audio on the Mac.
- **Fast path for simple commands (0 LLM calls).** Phrases like “volume up” are matched by rules with no network call; only multi-step or open-ended requests go to the planner.
- **One sentence, several actions (up to 6 steps).** The planner returns a list of steps from a fixed whitelist of 55 actions, with redundant steps removed, so plans stay safe and predictable.
- **Glitch-free spoken replies.** Replies were choppy while the engine was busy. Playing them in a dedicated audio process fixed it without slowing the voice pipeline.
- **No accidental clicks.** Frame-hold stabilisers, cooldowns and strict confidence gates mean a gesture only fires when it is clearly meant.
- **Safe by design.** Messages and emails are written but never sent; you press Send. Logs stay in memory and are cleared on every launch.

## License

MIT. See [LICENSE](LICENSE).
