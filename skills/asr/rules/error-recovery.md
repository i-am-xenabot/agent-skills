---
title: Handle Errors and Retries
impact: MEDIUM
impactDescription: ensures robust error handling and recovery from common API failures
tags: error-handling, recovery, robustness, api
---

## Handle Errors and Retries

Always handle errors gracefully and implement retry logic for transient failures. The Speech is Cheap API uses standard HTTP status codes and machine-readable error messages.

### Common API Errors

| Status | Message | Description |
|--------|---------|-------------|
| 400 | Bad Request | Missing or invalid parameters (e.g., `input_url` too short/long) |
| 401 | Unauthorized | Missing or invalid `SIC_API_KEY` |
| 500 | Internal Error | Server-side error; safe to retry with exponential backoff |

### Detecting Errors without jq

To maintain minimal dependencies, use `grep` or `python3` to check for error conditions in the JSON output.

**Incorrect (ignoring errors):**

```bash
# Transcribe without checking for success
result=$(bash /mnt/skills/user/asr/scripts/asr.sh transcribe --url "$URL")
echo "$result" # Might be an error message!
```

**Correct (checking for errors using grep):**

```bash
result=$(bash /mnt/skills/user/asr/scripts/asr.sh transcribe --url "$URL" 2>&1)

if echo "$result" | grep -q "Error:"; then
  echo "Skill reported an error: $result"
  exit 1
fi

if echo "$result" | grep -q "\"status\": \"FAILED\""; then
  error_msg=$(echo "$result" | sed -n 's/.*"error": "\([^"]*\)".*/\1/p')
  echo "Job failed: $error_msg"
  exit 1
fi
```

### Implementing Retry Logic

For 500-level errors or network timeouts, implement exponential backoff.

```bash
max_retries=3
attempt=1
delay=2

while [ $attempt -le $max_retries ]; do
  result=$(bash /mnt/skills/user/asr/scripts/asr.sh transcribe --url "$URL" 2>&1)
  
  # If success (contains COMPLETED or PENDING status)
  if echo "$result" | grep -E -q "\"status\": \"(COMPLETED|PENDING)\""; then
    echo "$result"
    exit 0
  fi
  
  echo "Attempt $attempt failed. Retrying in ${delay}s..." >&2
  sleep $delay
  attempt=$((attempt + 1))
  delay=$((delay * 2))
done

echo "Failed after $max_retries attempts." >&2
exit 1
```

### Webhook Failures

If you use a `webhook_url`, the API will send a POST request with a `FAILED` status if processing fails:

```json
{
  "id": "job-id",
  "status": "FAILED",
  "output": {
    "error": "Reason for failure"
  }
}
```
