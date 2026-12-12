---
name: adtech-capi
description: Implement and audit Server-to-Server (S2S) Conversion APIs for Meta CAPI, Google Enhanced Conversions, and TikTok Events API with deduplication, SHA-256 PII hashing, and retry queues.
---

# AdTech Server-to-Server Conversion API (CAPI) Skill

Use this skill whenever implementing, debugging, or auditing server-side conversion tracking.

## Mandatory Implementation Checklist

1. **Event Deduplication**
   - Generate a deterministic `event_id` (UUIDv4 or `order_id + event_name`) on the client/server.
   - Pass the exact same `event_id` to both the browser pixel and the S2S CAPI payload.
2. **PII Normalization & SHA-256 Hashing**
   - Trim whitespace and lowercase all strings before hashing.
   - Phone numbers: strip non-digits and include country code (E.164 without `+`).
   - Hash `em`, `ph`, `fn`, `ln`, `ct`, `st`, `zp`, `country` with `SHA-256` hex digest.
3. **Click & Browser Identifiers**
   - Capture and forward `fbc` / `fbp` (Meta), `gclid` / `wbraid` / `gbraid` (Google), and `ttclid` (TikTok) without hashing.
4. **Resilience & Observability**
   - Never block the user-facing HTTP response on CAPI network calls; dispatch via async queue/worker.
   - Retry `429` and `5xx` responses with exponential backoff + jitter; route permanent `4xx` errors to a dead-letter log.
