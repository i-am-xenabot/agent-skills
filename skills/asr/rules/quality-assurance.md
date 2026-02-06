---
title: Ensure Transcription Quality
impact: HIGH
impactDescription: ensures accurate and reliable transcriptions
tags: transcription, quality, accuracy
---

## Ensure Transcription Quality

Always verify the transcription quality before using the results. Check for accuracy, speaker diarization, and formatting.

**Incorrect (ignoring quality issues):**

```bash
# Transcribe without checking quality
./skills/asr/scripts/asr.sh transcribe --url "https://example.com/audio.mp3"

# Use results without verification
curl -X POST "https://api.example.com/process" -d "$(cat transcription.json)"
```

**Correct (ensuring quality):**

```bash
# Transcribe with quality checks
result=$(./skills/asr/scripts/asr.sh transcribe --url "https://example.com/audio.mp3" --confidence 0.7)

# Verify transcription quality
if echo "$result" | jq -e '.confidence >= 0.7'; then
  echo "Transcription quality is acceptable"
  # Use results
  curl -X POST "https://api.example.com/process" -d "$result"
else
  echo "Transcription quality is too low"
  # Handle error or retry
fi
```

**Additional Quality Checks:**

```bash
# Check speaker diarization
if echo "$result" | jq -e '.speakers | length > 0'; then
  echo "Speaker diarization is present"
else
  echo "No speaker diarization found"
fi

# Check formatting
if echo "$result" | jq -e '.format == "json"'; then
  echo "Format is JSON"
else
  echo "Format is not JSON"
fi
```

**Best Practices:**

- Always set a minimum confidence threshold
- Verify speaker diarization for multi-speaker audio
- Check formatting to ensure compatibility with downstream systems
- Handle errors gracefully and provide clear feedback