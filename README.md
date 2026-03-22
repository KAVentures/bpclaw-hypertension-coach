# BPClaw: Hypertension Coach for OpenClaw 🦞

A preconfigured, purpose-built OpenClaw skill to help with consistent home blood pressure (BP) monitoring. Designed for older adults and anyone with hypertension who struggles with daily checks.

Inspired by real-world studies showing low engagement with home BP monitoring — this agent gently reminds, logs readings, tracks trends, personalizes push level, and escalates safely when needed.

**Key features**
- Twice-daily reminders (custom times)
- Personalized pushiness (Gentle / Normal / Firm)
- Text reminders + optional voice calls if ignored
- Simple logging via text/voice + weekly summaries
- High reading guidance (doctor contact / ER if symptoms)
- EHR portal peek (MyChart/Epic via browser skill, optional)
- Privacy-first: Works local or via MyClaw.ai cloud

**Not medical advice** — wellness coaching tool only. Always consult your doctor.

## Quick Start

### Easiest: MyClaw.ai (cloud, no hardware)
1. Go to https://myclaw.ai → Sign up.
2. Deploy a new agent (one-click).
3. In the dashboard: Upload or paste the files from this repo (SOUL.md to workspace root, SKILL.md to skills/hypertension-coach/).
4. Connect WhatsApp/Telegram via QR.
5. Chat "start" or wait for first reminder.

### Privacy Max: Local Setup
- **ClawBox**: Order plug-and-play hardware → plug in → scan QR → copy files via dashboard.
- **DIY**: Install OpenClaw (https://openclaw.ai/install) → run wizard → place files in `~/.openclaw/workspace/` and `~/.openclaw/skills/hypertension-coach/`.

Download raw files:
- [SOUL.md](SOUL.md)
- [SKILL.md](skills/hypertension-coach/SKILL.md)

## File Structure
```
bpclaw-hypertension-coach/
├── README.md
├── SOUL.md # Agent personality & core behavior
└── skills/
    └── hypertension-coach/
        └── SKILL.md # Specific capabilities & workflows
```

## Disclaimer
⚠️ This is **not** a medical device or advice. For BP >180/120 mm Hg **with symptoms** (chest pain, shortness of breath, severe headache, vision changes, etc.), contact your doctor immediately or call 911. The agent will guide calmly but never auto-call emergency services.

License: MIT
