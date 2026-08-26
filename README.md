# AI Dubbing Studio

Dub any video or audio into another language, with a natural AI voice and
matching captions — on your own Windows PC.

Point it at a file, pick a target language and a voice, review the translation
line by line, and get back a finished video with the new soundtrack burned in.

**[⬇ Download the latest release](https://github.com/muzammilijaz/aidub-app/releases/latest)** · [aidubbing.click](https://aidubbing.click)

---

## What it does

1. **Transcribes** your source with word-level timing (Whisper).
2. **Translates** it into your target language, written to be *spoken* — every
   line is given a character budget so the dub still fits the moment it plays
   over.
3. **Speaks** it with one of ~400 Microsoft Edge neural voices.
4. **Re-times** each line so the dub tracks the original, speeding lines up
   natively in the voice engine rather than stretching finished audio.
5. **Captions** it — burned into the video, and as separate `.srt` / `.vtt`.

You review and edit the translation before a single second of voice is
generated, and you can play any line back in the chosen voice while you edit.

## Features

- **72 languages**, source and target chosen independently — Urdu → English,
  English → Japanese, anything to anything.
- **~400 voices** with a preview button that speaks a sample sentence *in that
  voice's own language*, so you can hear the accent before committing.
- **Right-to-left done properly** — Urdu, Arabic, Hebrew and Persian captions
  render in correct reading order, with per-word highlighting.
- **Styled captions** — 33 bundled fonts (including Nastaliq and Naskh for
  Urdu/Arabic), your own fonts via "+ Add your own font", colour, outline,
  position, words-per-caption, and three highlight styles.
- **Audio-only mode** — dub a podcast or voiceover and get `.wav` + captions,
  no video needed.
- **Nothing to install alongside it.** ffmpeg ships inside the app; the
  installer adds the Microsoft WebView2 and Visual C++ runtimes only if your PC
  doesn't already have them.

## Requirements

| | |
|---|---|
| **OS** | Windows 10 or 11, 64-bit |
| **API key** | A **Groq** or **OpenAI** key — used for transcription and translation |
| **Voices** | None. Edge TTS needs no key and no account. |
| **Internet** | Required. Transcription, translation and voices are all online. |

Groq has a free tier that works for short videos. The app paces itself against
your key's rate limit and waits rather than failing when it hits one, so a
free key still finishes the job — it just takes longer.

## Install

1. Download `AI Dubbing Studio_1.0.0_x64-setup.exe` from the
   [latest release](https://github.com/muzammilijaz/aidub-app/releases/latest).
2. Run it. Windows SmartScreen will warn you that the publisher is unknown —
   the installer is not yet code-signed. Click **More info → Run anyway**.
3. Open the app, go to **Settings**, and paste your Groq or OpenAI API key.

> Getting a key: [console.groq.com/keys](https://console.groq.com/keys) or
> [platform.openai.com/api-keys](https://platform.openai.com/api-keys).

## Making your first dub

1. **New Project** → Video Dubbing or Audio Dubbing.
2. Pick your file, set **Source language** (or leave it on Auto-detect) and
   **Target language**, and choose a voice — press **▶ Preview** to hear it.
3. **Transcribe & Translate**, then read through the translation. Edit any line
   you want; press **▶ Listen** on a line to hear how it will sound.
4. Set your caption style, choose an **Output folder**, and **Generate Voice**.

Finished files land in a folder named after your project:

```
<your output folder>/
└── <project name>/
    ├── output.mp4        ← video mode
    ├── dubbed_audio.wav
    ├── captions.srt
    └── captions.vtt
```

## Supported files

**Video** — `.mp4` `.mov` `.mkv` `.avi` `.webm`
**Audio** — `.mp3` `.wav` `.m4a` `.flac` `.ogg`

Output video keeps your source's resolution, capped at 1080p (H.264 + AAC).

## Pricing

A **3-day free trial** with **3 dubs per day** starts from inside the app — no
card, no sign-up. After that, a licence unlocks unlimited dubbing.

One licence covers **one PC**. Moving to a new machine is self-service: use
**Reset license** in Settings, then activate on the new PC.

[See pricing →](https://aidubbing.click/#pricing)

## Costs

The app itself is a one-off (or monthly) licence. Transcription and translation
run on **your** API key, so you pay your provider directly — typically a few
cents per video on Groq. Voices are free.

## Support

- **WhatsApp** — [+92 371 4896774](https://wa.me/+923714896774)
- **Lost your device lock?** [aidubbing.click/reset](https://aidubbing.click/reset)
- **Something broken?** Open an
  [issue](https://github.com/muzammilijaz/aidub-app/issues) — Settings has an
  **Open logs folder** button, and the log usually says exactly what failed.

## Privacy

Your media never touches our servers. Audio goes straight from your PC to the
API provider you configured, and text-to-speech straight to Microsoft. The only
thing this project's own server ever sees is a **salted hash** of your
motherboard ID, used to enforce the one-PC licence — never the raw value, and
never your files, keys or transcripts.
