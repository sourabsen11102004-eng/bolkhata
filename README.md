# BolKhata — Voice-First AI Retail Assistant for Bharat

**BolKhata** is a voice-first smart retail assistant built for India’s 12–15 million neighborhood *kirana* shopkeepers and multi-store owners. Instead of typing in English during rush hours, merchants speak sales, customer credit (*udhari*), daily store expenses, and stock alerts in Hindi, Bengali, Hinglish, Indian-accented English, and regional Indian languages.

## Core End-to-End Flow
1. **Conversational Onboarding & Auto-Pricing:** Pre-loads standard local Indian market rates and updates selling rates hands-free.
2. **Three Flexible Voice Modes:**
   - **Live Push-to-Talk Mode:** Speak transactions naturally with local units (*kg*, *litre*, *dozen*, *pav*) and receive a 2-second spoken confirmation.
   - **Offline Batch Mode:** Records push-to-talk voice notes without internet, trims silent pauses, and syncs to the cloud at night.
   - **Multi-Store Owner Monitor:** Opt-in live dashboard across multiple store branches.
3. **Noise Resilience & Evening Review Queue:** Flags noisy rush-hour clips for after-hours resolution without interrupting customer billing, plus supports *"Undo last entry"*.
4. **Daily WhatsApp Morning Brief & PDF P&L Report:** Generates structured daily WhatsApp cards, voice briefs, and a printable/downloadable PDF Profit & Loss report.

## One-Command Startup (Zero API Keys Required)

```bash
docker compose up
