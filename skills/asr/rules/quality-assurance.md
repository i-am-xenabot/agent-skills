---
title: Quality Assurance
impact: HIGH
impactDescription: ensures accurate and reliable transcriptions without external dependencies
tags: transcription, quality, accuracy, verification
---

## Quality Assurance

Always verify transcription results before passing them to downstream tasks. Check for confidence scores and presence of required data (like speaker IDs) using standard shell tools.

### Verifying Confidence

Higher confidence scores (0.0 to 1.0) indicate more reliable transcriptions. Avoid using results with very low confidence for critical decision-making.

**Correct (Verifying confidence without jq):**

```bash
result=$(bash /mnt/skills/user/asr/scripts/asr.sh transcribe --url "$URL")

# Extract confidence score using sed (assuming JSON output)
confidence=$(echo "$result" | sed -n 's/.*"confidence": \([0-9.]*\).*/\1/p')

# Compare using awk (since bash doesn't handle floats easily)
is_good=$(echo "$confidence" | awk '{if ($1 >= 0.7) print "yes"; else print "no"}')

if [ "$is_good" = "yes" ]; then
  echo "Quality check passed ($confidence)"
else
  echo "Quality check failed ($confidence). Transcription may be inaccurate."
fi
```

### Checking Speaker Diarization

If you requested `--speakers`, ensure the output actually contains `speaker_id` labels before attempting to parse them.

**Correct (Checking for speakers without jq):**

```bash
if echo "$result" | grep -q "\"speaker_id\""; then
  echo "Speaker labels detected."
else
  echo "No speaker labels found. Ensure --speakers was used."
fi
```

### Best Practices

- **Validate Input**: Ensure the audio is between 6 seconds and 24 hours.
- **Language Detection**: Trust the auto-detection unless the language is known and fixed.
- **Dependency-Free**: Use standard tools like `grep`, `sed`, and `awk` to parse JSON if `jq` is not available in the agent's environment.
