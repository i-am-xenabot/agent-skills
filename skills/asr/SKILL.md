---
name: asr
description: Fast, accurate, and incredibly inexpensive automatic speech-to-text transcription service. Use this skill when the user requests audio transcription, "Transcribe this audio", "Convert speech to text", or "Process this meeting recording".
metadata:
  author: Speech is Cheap (https://speechischeap.com)
  version: "1.2.0"
---

# Speech is Cheap (ASR)

High-speed, low-cost transcription service for agents.

## How It Works

1. Transcribes any URL or local audio file using Speech is Cheap's high-performance API
2. Supports 100+ languages with auto-detection
3. Returns JSON results with timestamps, speaker diarization, and confidence scores
4. Handles large files (up to 24 hours or 2 GiB) with extreme speed (~100 min in 1 min)

## Setup

Sign up at [speechischeap.com](https://speechischeap.com) and set the `SIC_API_KEY` environment variable:

```bash
SIC_API_KEY=your_key_here
```

## Usage

```bash
bash /mnt/skills/user/asr/scripts/asr.sh transcribe --url "https://example.com/audio.mp3"
```

**Arguments:**
- `--url <url>` - URL of the audio file to transcribe
- `--file <path>` - Path to a local audio file
- `--speakers` - Enable speaker diarization
- `--words` - Enable word-level timestamps
- `--language <code>` - ISO language code (e.g., 'en', 'es')
- `--format <fmt>` - Output format (json, srt, vtt)

**Examples:**

```bash
# Basic transcription from URL
bash /mnt/skills/user/asr/scripts/asr.sh transcribe --url "https://example.com/audio.mp3"

# Transcription with speakers and word timestamps
bash /mnt/skills/user/asr/scripts/asr.sh transcribe --url "https://example.com/audio.mp3" --speakers --words
```

## Output

The script outputs JSON by default:

```json
{
  "jobId": "...",
  "status": "completed",
  "transcript": "...",
  "confidence": 0.98,
  "duration": 360.5
}
```

## Present Results to User

Format the transcript for readability. If speaker diarization is enabled, prefix text with speaker labels.

```
✓ Transcription successful! (Confidence: 98%)

[Speaker 1]: Hello and welcome...
[Speaker 2]: Thank you, glad to be here...
```

## Troubleshooting

### Missing API Key

If `SIC_API_KEY` is not set, the skill will provide a signup link:
`Error: SIC_API_KEY is missing. Sign up at https://speechischeap.com`
