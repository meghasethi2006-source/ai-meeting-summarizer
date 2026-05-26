# AI Meeting Summarizer

## Overview
AI-powered meeting analysis system that converts meeting recordings into structured summaries, and action items using Groq Whisper and LLaMA 3.3.

## Features
- Extract audio from meeting recordings
- Speech-to-text transcription using Whisper Large V3 Turbo
- Meeting summary generation
- Key decision extraction
- Action item identification
- Structured JSON output

## Demo Output

```json
{
  "summary": "Meeting discussed communication improvements...",
  "participants": ["Alan"],
  "key_decisions": ["Improve signal to noise ratio"],
  "tasks": [
    {
      "task": "Improve communication",
      "owner": "Speaker",
      "priority": "medium"
    }
  ]
}
```
## Pipeline

1. Video Recording
2. Audio Extraction (FFmpeg)
3. Speech-to-Text (Whisper Large V3 Turbo)
4. Task Extraction (LLaMA 3.3 70B)
5. Structured JSON Output

## Tech Stack
- Python
- Groq API
- Whisper Large V3 Turbo
- LLaMA 3.3 70B Versatile
- imageio-ffmpeg
- JSON

## Future Improvements
- Streamlit Web Interface
- Speaker Diarization
- PDF Export
- Meeting Analytics Dashboard
## Setup

```bash
pip install groq imageio-ffmpeg moviepy
```

Windows:

```powershell
set GROQ_API_KEY=your_key_here
```

Linux/Mac:

```bash
export GROQ_API_KEY=your_key_here
```
