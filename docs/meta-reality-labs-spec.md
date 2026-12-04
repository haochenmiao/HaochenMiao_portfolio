# Meta Reality Labs artifact — Option 1 (executive dashboard)

Goal: a single self-contained HTML file (CSS + JS inline, no external scripts except Google Fonts) that showcases Haochen Miao's work as Data Quality Analyst at Meta Reality Labs, Dec 2025 – May 2026 (via Experis).

File path: portfolio-details-meta-reality-labs.html at the repo root.

Palette (Meta-brand inspired, dark):
- Page bg: #0a0e14
- Panel bg: #141a24
- Panel bg lifted: #1a2130
- Border: #1e2634
- Text primary: #fff / secondary #a8b4c4 / muted #8b9bb0
- Meta blue (primary accent): #0668E1
- Meta blue light: #1a8cff
- Teal accent: #00b7c9
- Alert/safety: #ff6b7a

Type:
- Body: Inter 400/500 (Google Fonts)
- Headings: Inter 500 (never 700 — brief says clean)
- Metrics / code / data labels: JetBrains Mono 400/500

Role header:
- Title: "AI assistant quality · smart glasses"
- Subtitle: "Haochen Miao · Data Quality Analyst (Experis) · Dec 2025 – May 2026"
- Badges: "Applied AI" (pill filled Meta blue), "Shipped" (outline teal)

Four headline metric tiles:
1. EN accuracy — 94% · ↑ from 86%
2. ES · DE · ZH accuracy — 92% · ↑ from 83%
3. Policy violations — −55% · safety + PII
4. Voice MOS — +0.6 · 5-point scale

Per-language delta bars (before → after):
- English   86 → 94 · +8
- Spanish   83 → 92 · +9
- German    83 → 92 · +9
- Mandarin  83 → 92 · +9

Six pipeline steps (each clickable to expand):
01 Standardize rubrics · partnered with linguistic engineers; adapted per-language for formality, idiom, politeness
02 High-volume grading · hundreds of interactions/day/language; correct · partial · incorrect · unsafe
03 Data-driven feedback loops · aggregated failure modes → model owners; curated fine-tuning sets; A/B evals across locales
04 Safety + PII handling · faces, screens, documents in camera view; escalation with guardrail notes
05 Metrics in Python + SQL · fully-correct rate, acceptable rate, violation rate, voice MOS by locale; weekly summary
06 Agentic categorization · AI agent sorts annotations by modality (voice vs multimodal)

Tools row (chips, no interaction): Python · SQL · spaCy · Multimodal eval · A/B testing · PII protocols · Internal Meta tools

Scope line at bottom: "Supported evaluation of tens of thousands of interactions across 4 languages, feeding into launch-readiness reviews for new model versions and features. Delivered reusable evaluation frameworks and labeled datasets now serving as benchmarks for future Reality Labs iterations."

Interactivity:
- Metric numbers count up from 0 to final value over ~1.4s when they enter viewport (IntersectionObserver)
- Delta bars animate the "after" fill width from the "before" width to the "after" width over ~1s, same trigger
- Pipeline step cards expand on click to reveal the detail paragraph; one open at a time
- No modals, no carousels, no horizontal scroll

Constraints from brief:
- Single self-contained HTML; all CSS and JS inline
- Only external resource allowed: Google Fonts (Inter + JetBrains Mono)
- Dark theme only (no light-mode toggle needed)
- No emoji anywhere
- No gradients except the two Meta-logo conic swatch in the header
- No border-radius above 4px
- Responsive: desktop (≥ 1000px) three-column metric row, tablet 2x2, mobile single column
