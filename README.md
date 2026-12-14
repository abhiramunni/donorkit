# DonorKit — Can I Donate Blood Today?

A free, single-file web app that answers the three questions every blood donor asks: **Am I ready to donate today? Who can my blood help? When can I give again?**

**Live:** https://abhiramunni.github.io/donorkit/

## What it does

1. **Am I ready?** — An 8-question eligibility wizard (age, weight, last donation, recent illness/antibiotics, tattoo/piercing, alcohol, sleep/food, pregnancy) with a plain-words verdict: ready, almost ready, or not today — with the reason for every flag.
2. **Who can I help?** — Tap any of the 8 blood groups to see red-cell compatibility both ways (who you can give to, who you can receive from), with a note on what makes your group special.
3. **When is next?** — Safe-gap calculator: whole blood 90 days (men) / 120 days (women), platelets 14 days, plasma 28 days, with a recovery ring and your exact next safe date.
4. **Donation diary** — Log every unit (date, type, place), see units given, people potentially helped (one unit can help up to three), and days since your last gift. Copy a donor summary to share.
5. **Day-of guide** — A 12-item before/during/after checklist, six iron-rich foods that rebuild haemoglobin, and a 5-question myth-or-fact quiz.
6. **Plain-words guides** — What happens at a blood bank, why blood is tested, whole blood vs platelets vs plasma, dizziness, medicines, and finding a camp (e-RaktKosh).

## Hand-checked examples

- Last whole-blood donation 1 Oct 2026, man → next safe date **30 Dec 2026** (90 days).
- Same date, woman → **29 Jan 2027** (120 days).
- Platelets on 1 Dec 2026 → **15 Dec 2026** (14 days). Plasma on 1 Dec 2026 → **29 Dec 2026** (28 days).
- O− gives to all 8 groups, receives from 1. AB+ gives to 1, receives from all 8. O+ gives to 4, receives from 2.
- Seed diary: 2 units → up to 6 people helped; last gift 110 days ago → ready since 20 days ago (90-day gap).

## Design

Warm editorial palette (ivory paper, espresso ink, crimson/terracotta/bronze), Fraunces + Inter, cinematic droplet intro with tap-to-skip (quick on return visits), a 3-step onboarding tour, AI-generated warm photography with slow Ken Burns drift, and a step-rail "donor journey" layout. Fully responsive; respects `prefers-reduced-motion`.

## Privacy & honesty

No backend, no signup, no tracking. Everything is stored only in your browser (`localStorage`, key `donorkit_v1`). DonorKit is a planning helper, not medical advice — eligibility rules vary slightly between centres, and the blood bank makes the final call after checking haemoglobin, pulse, blood pressure and history.

## Tech

One self-contained `index.html` (plus two WebP photos), vanilla HTML/CSS/JS, no build step. QA: 60/60 headless jsdom assertions, `node --check` clean, zero uncaught JS errors.

## License

MIT — see [LICENSE](LICENSE).
