---
title: Optimize Performance
impact: MEDIUM
impactDescription: ensures efficient and fast transcriptions
tags: performance, optimization, speed
---

## Optimize Performance

Always optimize performance for fast and efficient transcriptions. Use appropriate options and settings to balance quality and speed.

**Incorrect (no optimization):**

```bash
# Transcribe without optimization
./skills/asr/scripts/asr.sh transcribe --url "https://example.com/audio.mp3"
```

**Correct (optimizing performance):**

```bash
# Optimize for speed
./skills/asr/scripts/asr.sh transcribe --url "https://example.com/audio.mp3" --format "json" --confidence 0.6

# Optimize for quality
./skills/asr/scripts/asr.sh transcribe --url "https://example.com/audio.mp3" --format "json" --confidence 0.9 --speakers --words
```

**Segment Duration:**

```bash
# Optimize segment duration
./skills/asr/scripts/asr.sh transcribe --url "https://example.com/audio.mp3" --segment-duration 10

# Use longer segments for better context
./skills/asr/scripts/asr.sh transcribe --url "https://example.com/audio.mp3" --segment-duration 30
```

**Streaming:**

```bash
# Use streaming for real-time transcription
./skills/asr/scripts/asr.sh transcribe --url "https://example.com/audio.mp3" --stream
```

**Batch Processing:**

```bash
# Batch process multiple files
for file in *.mp3; do
  ./skills/asr/scripts/asr.sh transcribe --file "$file" --format "json"
done
```

**Best Practices:**

- Use appropriate format for downstream processing
- Set confidence threshold based on use case
- Optimize segment duration for context and speed
- Use streaming for real-time applications
- Batch process multiple files for efficiency
- Monitor performance and adjust settings as needed