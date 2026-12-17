# LICENSE-AUDIT.md — toris-gate-visual-alchemy

Compliance gate for every dependency considered for this repository.
Verdicts: **IN** (may ship, MIT/Apache-2.0), **OUT** (must not ship),
**INGEST-ONLY** (read/learn, never copied into repo).

Audit compiled by Agent Hermes, 2026-12-17, from live GitHub API checks
(stars, license metadata, LICENSE file fetch where API was ambiguous) and
live design-source fetches. Star counts are as of 2026-12-17 and drift;
re-verify at gate time.

---

## 1. Animation repos (14)

| # | Repo | Stack | ⭐ | License | Verdict | Note |
|---|---|---|---|---|---|---|
| 1 | remotion-dev/remotion | TS | 79.9K | custom (free individuals/small cos; company license needed) | **OUT** | license gates commercial bundling; revisit only if company license exercised |
| 2 | motion-canvas/motion-canvas | TS | 21.2K | MIT | **IN** | code-driven animated visualizations; prime ToriisGate fit |
| 3 | motiondivision/motion | TS | 36.8K | MIT | **IN** | modern React/JS animation lib |
| 4 | juliangarnier/anime | JS | 75.9K | MIT | **IN** | general JS animation engine |
| 5 | ManimCommunity/manim | Python | 44.3K | MIT | **IN** | math animation; pairs with lineage engine (Python) |
| 6 | konvajs/konva | TS | 15.3K | MIT (verified from file) | **IN** | canvas framework for editors/whiteboards/interactive graphs |
| 7 | jonobr1/two.js | JS | 9.0K | MIT | **IN** | renderer-agnostic 2D drawing API |
| 8 | lume/lume | TS | 1.8K | MIT | **IN** | GPU-powered 3D HTML |
| 9 | franciscop/ola | JS | 2.1K | MIT | **IN** | smooth interpolation for numbers (tiny) |
| 10 | jeremyckahn/shifty | TS | 1.8K | MIT | **IN** | fast tweening core (micro) |
| 11 | airbnb/lottie-web | JS | 33.1K | MIT | **IN** | After Effects → web renderer; needs AE asset pipeline |
| 12 | CreateJS/TweenJS | JS | 3.8K | MIT | **IN (low value)** | stale (2023); flag for removal if unused |
| 13 | mattdesl/gifenc | JS | 581 | MIT | **IN** | low-level GIF encoder (utility) |
| 14 | blender/blender | C++ | 23.8K | GPL-2.0+ (mirror) | **OUT** | GPL, desktop, not web-skill material |

## 2. System-design repos (5) — learning/ingest only

| # | Repo | ⭐ | License | Verdict | Note |
|---|---|---|---|---|---|
| 1 | donnemartin/system-design-primer | 380.6K | CC BY-SA 4.0 | **INGEST-ONLY** | share-alike; cannot incorporate into repo code |
| 2 | ByteByteGoHq/system-design-101 | 91.8K | no license file (all rights reserved) | **INGEST-ONLY** | read/learn only; do not copy |
| 3 | binhnguyennus/awesome-scalability | 76.5K | MIT | **IN** | pattern catalog; can reference/copy freely |
| 4 | karanpratapsingh/system-design | 47.4K | CC BY-NC-ND 4.0 | **INGEST-ONLY** | NonCommercial + NoDerivatives; cannot ship derived content |
| 5 | ashishps1/awesome-system-design-resources | 43.9K | GPL-3.0 | **INGEST-ONLY** | GPL mixing caution; index only |

## 3. AI-setup / skills repos (5) — all clean, the only 100% repo-clean set

| # | Repo | ⭐ | License | Verdict | Note |
|---|---|---|---|---|---|
| 1 | mattpocock/skills | 349.5K | MIT (verified from file) | **IN** | test-first/spec/review discipline |
| 2 | addyosmani/agent-skills | 125.3K | MIT | **IN** | production-grade engineering skills |
| 3 | cloudflare/security-audit-skill | 88.3K | MIT | **IN** | multi-phase security audit skill |
| 4 | kepano/obsidian-skills | 59.1K | MIT | **IN** | Obsidian/open-format note-taking skills |
| 5 | google/elephant-goldfish-model | 27.4K | Apache-2.0 | **IN** | design-doc authoring + memoryless review loop |

## 4. Design sources (19) — web sources, not code dependencies

No license obligation for referencing inspiration. Not bundled into repo
code. Two are on-brand for the terminal/mono aesthetic: **ascii-magic.com**
and **dotforge.vercel.app**.

| # | Source | Verdict | What it is |
|---|---|---|---|
| 1 | affectui.com | reference | agent-ready React UI components |
| 2 | refero.design | reference | UI/UX inspiration collection |
| 3 | dialkit.dev | reference | live tuning controls for frameworks |
| 4 | whirrls.com | reference | hand-drawn decorative illustrations |
| 5 | readymag.com | reference | web-design tool |
| 6 | shotreel.app | reference | images → looping showcase videos |
| 7 | backgrounds.supply | reference | handcrafted + AI backgrounds |
| 8 | inspicado.com | **unverified** | HTTP 503 at audit time; revisit later |
| 9 | toolcraft.sh | reference | AI design-app starter kit + UI library |
| 10 | neaticons.com | reference | 8,676 icons, 6 styles |
| 11 | ideogram.ai | reference | AI image generation/editing |
| 12 | profiles.gallery | reference | startup banners/logos/launch videos |
| 13 | premotio.com | reference | design → motion presets |
| 14 | ascii-magic.com | reference | image/video → ASCII/pixel art (on-brand) |
| 15 | vibrant.design | reference | moodboards → build notes |
| 16 | slidshift.com | reference | 1,180 designed slides |
| 17 | designbookmark.com | reference | 2,900+ design/dev/AI tools directory |
| 18 | dotforge.vercel.app | reference | real-time dither animation builder (on-brand) |
| 19 | sceneries.ai | reference | curated AI imagery + prompts |

---

## Gate rule

Only MIT/Apache-2.0 code enters this repository. GPL, custom, no-license,
and CC BY-NC-ND / BY-SA content is **INGEST-ONLY** — it informs docs and
review but never ships as code. Re-audit every entry at P5 gate time before
push.
