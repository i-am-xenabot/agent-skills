# Speech is Cheap (SIC) Skill

**Version 1.2.0**  
Transcription Service  
February 2026

> **Note:**  
> This document is mainly for agents and LLMs to follow when transcribing audio with Speech is Cheap. Humans may also find it useful, but guidance here is optimized for automation and consistency by AI-assisted workflows.

---

## Abstract

Fast, accurate, and incredibly inexpensive automatic speech-to-text transcription service. Designed for high-volume, automated pipelines with support for 100 languages and auto-detection.

---

## Table of Contents

1. [Why Use This Skill](#1-why-use-this-skill)  
2. [Setup](#2-setup)  
3. [Usage](#3-usage)  
4. [Supported Options](#4-supported-options)  
5. [Error Handling](#5-error-handling)

---

## 1. Why Use This Skill

**Impact: CRITICAL (cost and speed optimization)**

- **Disruptive Pricing:** $0.06 - $0.12 per hour (2-15x cheaper than Deepgram or OpenAI)
- **Extreme Speed:** 100 minutes of audio transcribes in ~1 minute
- **Multilingual:** Supports 100 languages with auto-detection
- **Agent-Ready:** Designed for high-volume, automated pipelines

## 2. Setup

### 2.1 Get an API Key

Sign up at [speechischeap.com](https://speechischeap.com). Use code `VAS5` for $5 off.

### 2.2 Configure Authentication

This skill looks for your API key in the `SIC_API_KEY` environment variable.

Add this to your `.env` or agent config:
```bash
SIC_API_KEY=your_key_here
```

## 3. Usage

### 3.1 Transcribe a URL

```bash
# Basic transcription
./skills/asr/scripts/asr.sh transcribe --url "https://example.com/audio.mp3"

# Advanced transcription with options
./skills/asr/scripts/asr.sh transcribe --url "https://example.com/audio.mp3" \
  --speakers --words --labels \
  --language "en" \
  --format "srt" \
  --private
```

### 3.2 Transcribe a Local File

Perfect for processing audio already on your disk. This handles the upload automatically.

```bash
# Upload and transcribe local media
./skills/asr/scripts/asr.sh transcribe --file "./local-audio.wav"

# Upload with webhook callback
./skills/asr/scripts/asr.sh transcribe --file "./local-audio.wav" --webhook "https://mysite.com/callback"

# Note: For local files, the skill handles the multi-part upload to
# https://upload.speechischeap.com before starting the transcription.
```

### 3.3 Check Job Status

```bash
./skills/asr/scripts/asr.sh status "job-id-here"
```

## 4. Supported Options

- `--speakers`: Enable speaker diarization
- `--words`: Enable word-level timestamps
- `--labels`: Enable audio labeling (music, noise, etc.)
- `--stream`: Enable streaming output
- `--private`: Do not store audio/transcript (privacy mode)
- `--language <code>`: ISO language code (e.g., 'en', 'es')
- `--confidence <float>`: Minimum confidence threshold (default 0.5)
- `--format <fmt>`: Output format (json, srt, vtt, webvtt)
- `--webhook <url>`: URL to receive job completion payload
- `--segment-duration <n>`: Segment duration in seconds (default 30)

## 5. Error Handling

### 5.1 Missing API Key

If the `SIC_API_KEY` is missing, the tool will provide a clear error message and a direct link to the signup page.

### 5.2 Network Errors

Network errors will be retried automatically up to 3 times with exponential backoff.

### 5.3 Invalid URLs

Invalid URLs will return a clear error message indicating the issue.

## References

1. [Speech is Cheap](https://speechischeap.com)
2. [ASR Script Documentation](./scripts/asr.sh)
3. [CLI Usage Examples](#usage)