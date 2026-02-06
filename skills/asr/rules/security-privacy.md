---
title: Security and Privacy
impact: HIGH
impactDescription: ensures secure and private handling of sensitive audio data
tags: security, privacy, compliance
---

## Security and Privacy

When handling sensitive or proprietary audio, use the built-in privacy features of the Speech is Cheap API.

### Private Mode

The `--private` flag is critical for sensitive data. When enabled:
1. The `input_url` is immediately redacted from the system logs.
2. Transcription segments are automatically deleted after 12 hours.

**Correct (Handling sensitive data):**

```bash
# Transcribe proprietary meeting recording
bash /mnt/skills/user/asr/scripts/asr.sh transcribe --url "$PRIVATE_URL" --private
```

### Secure Webhooks

If using webhooks for asynchronous results, always use `https` URLs to ensure the data is encrypted during transit.

```bash
bash /mnt/skills/user/asr/scripts/asr.sh transcribe --url "$URL" --webhook "https://secure-api.yourdomain.com/callback"
```

### API Key Safety

- **Never** hardcode the `SIC_API_KEY` in scripts.
- **Always** use environment variables.
- When logging or debugging, ensure the key is masked or excluded from the output.

### Compliance

Speech is Cheap is designed with privacy in mind. Using the `--private` flag helps align with GDPR and other data protection standards by minimizing data retention.
