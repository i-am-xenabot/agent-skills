---
title: Performance Tuning
impact: MEDIUM
impactDescription: ensures efficient and fast transcriptions by balancing quality and speed
tags: performance, optimization, speed, streaming
---

## Performance Tuning

Optimize your transcription requests based on the specific needs of your task (speed vs. depth).

### Balancing Speed and Quality

- **Default Performance**: Leave options unset to allow the system to auto-detect the best settings.
- **High Accuracy**: Enable `--speakers` and `--words` for detailed diarization and timestamps. Note that this adds a small processing overhead.
- **Minimum Confidence**: Use `--confidence` (0.0 to 1.0) to filter noisy segments. A lower threshold (e.g., `0.3`) is faster for rough drafts; a higher one (e.g., `0.8`) ensures only high-quality text is returned.

### Real-Time Result Processing (Streaming)

The Speech is Cheap API supports **result streaming** via the `--stream` flag.

> **Note**: This is not "live" transcription of a microphone; it means the API will send back transcribed segments **as they become ready** instead of waiting for the entire audio file to be processed.

**Correct (Processing segments as they arrive):**

```bash
# Start a streaming job
bash /mnt/skills/user/asr/scripts/asr.sh transcribe --url "$URL" --stream
```

Use streaming when you want the agent to start summarizing or analyzing the beginning of a long recording while the end is still being transcribed.

### Segment Duration

- **Shorter Segments** (`--segment-duration 10`): Better for fast-paced dialogue or snippets.
- **Longer Segments** (`--segment-duration 30`): Better for long-form speeches to provide more context for the model.

### Local File Uploads

For local media, the skill handles the upload to `upload.speechischeap.com`. To optimize:
1. Use compressed formats (e.g., `.mp3` or `.ogg`) instead of raw `.wav` to reduce upload time.
2. The skill will automatically stream the upload progress to stderr.
