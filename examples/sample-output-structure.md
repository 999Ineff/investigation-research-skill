# Sample Investigation Output

> This is an example of what the agent produces. Real investigations generate 20-50+ files.

## Example: "I want to build an AI content factory"

After running the full 10-dimension pipeline, the agent produced:

```
~/.claude/research/content-factory/
├── INDEX.md                                          # Master catalog
├── papers/
│   ├── postverse-ai-poster-generation.md             # arXiv: automated poster layouts
│   ├── schema-prompting-structured-output.md         # arXiv: structured image generation
│   ├── microsoft-creative-ads.md                     # arXiv: ML-driven ad creation
│   ├── brandfusion-video-brand-consistency.md         # arXiv: brand-safe video generation
│   ├── nextads-creative-generation.md                # arXiv: next-gen ad creative systems
│   ├── hifi-inpaint-product-placement.md             # arXiv: product image inpainting
│   ├── group-wise-ad-gen.md                          # arXiv: multi-variant ad generation
│   ├── visual-attribute-effects.md                   # arXiv: visual elements that drive CTR
│   └── columbia-harvard-ai-vs-human-ads.md           # 500M impressions: AI 0.76% vs human 0.65% CTR
├── patents/
│   └── google-US20240394945A1-digital-content.md     # Google patent: AI video component creation
├── competitors/
│   ├── holo-design-analysis.md                       # $59/mo — 4 sub-styles, 10 content types
│   ├── pomelli-design-analysis.md                    # Google — strong DNA extraction, weak output
│   ├── predis-design-analysis.md                     # "Conversion Machine" — dark, bold, CTA-focused
│   └── adcreative-design-analysis.md                 # CNN-trained on $35B ad spend, 5 layouts
├── benchmarks/
│   ├── linkedin-2026-benchmarks.md                   # PDF carousels 3x engagement, 121% ROAS
│   ├── meta-andromeda-study.md                       # $834M study: need 20-30 diverse creatives
│   ├── instagram-format-performance.md               # Reels reach vs carousel engagement
│   ├── tiktok-engagement-2026.md                     # 7x Instagram engagement, video-native
│   └── email-marketing-benchmarks.md                 # Open rates, CTR by industry
└── community/
    └── reddit-ai-content-tools-opinions.md           # What real users say works/breaks
```

## Sample INDEX.md Excerpt

```markdown
# Content Factory Investigation — INDEX.md

## Key Findings

1. **AI ads outperform human-created ads** — Columbia/Harvard study across 500M impressions:
   AI 0.76% CTR vs human 0.65% CTR. Statistical significance confirmed.

2. **Creative fatigue is the #1 enemy** — Meta Andromeda ($834M study):
   fatigue kicks in 2-4 weeks. Need 20-30 genuinely different creatives per campaign.

3. **Layout architecture must be separate from brand** — the breakthrough:
   same spatial layout works for any industry if brand DNA (colors, fonts, imagery) is applied separately.

4. **PDF carousels dominate LinkedIn** — 596% more engagement than text-only posts.
   This means our content factory should prioritize carousel-format output for B2B.

5. **Commercial tools are limited** — Holo has style variety but no brand extraction.
   Pomelli has brand extraction but weak creative output. AdCreative has data but feels templated.
   None combine all three: brand intelligence + layout variety + data-driven optimization.

## Gap Analysis

| Capability | Holo | Pomelli | Predis | AdCreative | Our Build |
|-----------|------|---------|--------|------------|-----------|
| Brand DNA extraction | No | Yes | No | Partial | Yes |
| Multiple layout architectures | 4 | 1 | 1 | 5 | 9 |
| Academic research-backed | No | No | No | Yes (CNN) | Yes (9 papers) |
| Platform-specific optimization | No | No | Partial | Partial | Yes (6 platforms) |
| Self-hosted / no subscription | No | No | No | No | Yes |

## Architecture Recommendation

Build as a **skill** (not an agent or command) because:
- Needs to be invocable from multiple contexts (standalone, within /sitebuild, within /marketing-plan)
- Has reference documents that should travel with it
- Requires structured input/output schemas
```

---

This is a condensed example. Real investigations produce 30-50 files and an INDEX.md of 200+ lines.
