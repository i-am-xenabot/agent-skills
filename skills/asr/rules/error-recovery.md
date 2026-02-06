---
title: Handle Errors Gracefully
impact: MEDIUM
impactDescription: ensures robust error handling and recovery
tags: error-handling, recovery, robustness
---

## Handle Errors Gracefully

Always handle errors gracefully and provide clear feedback. Implement retry logic and fallback mechanisms.

**Incorrect (ignoring errors):**

```bash
# Transcribe without error handling
result=$(./skills/asr/scripts/asr.sh transcribe --url "https://example.com/audio.mp3")

# Use results without checking for errors
echo "$result"
```

**Correct (handling errors):**

```bash
# Transcribe with error handling
result=$(./skills/asr/scripts/asr.sh transcribe --url "https://example.com/audio.mp3" 2>&1)

# Check for errors
if echo "$result" | grep -q "Error:"; then
  echo "Error occurred: $result"
  # Handle error
else
  echo "Transcription successful: $result"
fi
```

**Retry Logic:**

```bash
# Retry on network errors
max_retries=3
retry_delay=1

for attempt in $(seq 1 $max_retries); do
  result=$(./skills/asr/scripts/asr.sh transcribe --url "https://example.com/audio.mp3" 2>&1)
  
  if echo "$result" | grep -q "Error: Network"; then
    echo "Network error, retrying ($attempt/$max_retries)"
    sleep $retry_delay
    retry_delay=$((retry_delay * 2))
  else
    echo "$result"
    break
  fi
done
```

**Fallback Mechanisms:**

```bash
# Fallback to local transcription if API fails
if echo "$result" | grep -q "Error: API"; then
  echo "API failed, falling back to local transcription"
  # Use local transcription tool
  ./local-transcription-tool.sh "audio.mp3"
else
  echo "$result"
fi
```

**Best Practices:**

- Always check for errors and handle them gracefully
- Implement retry logic with exponential backoff
- Provide fallback mechanisms for critical operations
- Log errors for debugging and monitoring
- Provide clear feedback to users about error conditions