# Exolio AI

AI text detection application — custom DeBERTa-v3-large model fine-tuned on 1.9 million human and AI-generated text samples.

## Live App
👉 [app.exolio.com](https://app.exolio.com)

## Stack
- **Model:** DeBERTa-v3-large, fine-tuned on Vast.ai GPU instances, hosted on HuggingFace
- **Backend:** FastAPI on Railway, disk-cached model, average inference < 2s
- **Frontend:** Next.js 15 on Vercel
- **Database:** Supabase PostgreSQL with RLS across 11 tables
- **Auth:** Supabase Auth with full email confirmation flow
- **Payments:** Stripe subscription billing with webhook-triggered plan upgrades
- **Email:** Resend transactional email
- **Rate limiting:** FingerprintJS anonymous rate limiting

## Features
- Sentence-level highlighting showing exactly which sentences flagged
- Correctable false positive system
- Detection of AI humaniser bypass tools
- Free tier (3 checks/month) and paid tier (£4.99/mo or £29.99/yr)
- Autonomous monitoring agent built on Claude Managed Agents
