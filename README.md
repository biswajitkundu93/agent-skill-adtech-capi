# agent-skill-adtech-capi

[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-purple.svg)](SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A reusable **AI Agent Skill (`SKILL.md`)** for designing, implementing, and auditing **Server-to-Server (S2S) Conversion APIs (CAPI)** across Meta, Google Ads, and TikTok Events API.

## ✨ What This Skill Teaches an AI Agent
- **Event Deduplication:** Enforcing matching `event_id` + `event_name` pairs between browser Pixel and Server CAPI.
- **PII Hashing:** Normalizing and SHA-256 hashing user data (`em`, `ph`, `fn`, `ln`) before transmission.
- **Retry & Dead-Letter Queues:** Handling transient `5xx` and `429` responses with exponential backoff.
- **Attribution Parameters:** Preserving `fbc`, `fbp`, `gclid`, and `ttclid` across checkout/lead funnels.

## 🚀 Usage
Drop `SKILL.md` into your agent's skills directory (e.g., `.gemini/skills/adtech-capi/SKILL.md` or `.claude/skills/adtech-capi/SKILL.md`).

## 📄 License
MIT © [Biswajit Kundu](https://biswajitkundu.com)
