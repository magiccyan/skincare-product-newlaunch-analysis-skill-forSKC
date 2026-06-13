---
name: skincare-launch-analysis
description: Create Feishu document launch post-analysis reports for skincare brands, especially Skinceuticals/SKC/Phyto. Use when the user asks for new product launch review, market feedback, PSR, consumer feedback, social listening from provided files, channel sales analysis, CRM/recruitment analysis, product-story comparison, market ranking, or skincare launch tracking across Tmall, JD, Douyin, retail, medical, and offline channels.
---

# Skincare Launch Analysis

Use this skill to turn launch-period materials into an internal Feishu document for skincare new product post-analysis. The default style is an English DMI-style market feedback document, while preserving Chinese source feedback where useful.

Default scope:
- Brand default: Skinceuticals/SKC, Phyto family examples first; stay configurable for other skincare brands.
- Output default: Feishu document only. Do not create PPT or Excel attachments unless the user asks.
- Feedback source default: use user-provided files and accessible Feishu materials. Do not scrape public social or ecommerce sites unless explicitly requested.

## Quick Start

1. Confirm only high-impact preferences not already provided:
   - Report language/style: ask once if unclear. Default to English DMI-style if the user does not specify.
   - Feishu search scope: ask for folder/link/keywords if the user wants automatic Feishu search but gives no usable search boundary.
2. Resolve inputs:
   - Accept local files, uploaded files, images, PDFs, PPT/PPTX, Excel/CSV, Feishu docs/sheets/drive links.
   - For Feishu links, inspect/export with `lark-cli` where available, then work from the exported local copy.
   - When the user asks to find files in Feishu, search by brand, product name, series, launch date/window, channel, and keywords such as `新品tracking`, `market feedback`, `PSR`, `CRM`, `sell-out`, `ranking`.
3. Classify each source before analyzing:
   - Sell-out business report
   - Launch/new product tracking
   - CRM/customer image
   - Market ranking/sector performance
   - MKT/search/media/material conversion
   - Product formula/story/competitor comparison
   - PSR, consumer comment, BA/frontline selling difficulty, channel feedback
4. Read relevant reference docs:
   - Use `references/report-framework.md` before drafting the Feishu document.
   - Use `references/data-dictionary.md` when mapping fields, metrics, and data gaps.
5. Create or update a Feishu document:
   - Put conclusions first, then evidence.
   - Cite source file/link names, time windows, channel coverage, and data limitations.
   - Mark missing evidence as `Data gap`, not as a conclusion.

## Input Handling

Prefer direct evidence over assumptions.

- If key launch basics are missing, ask for brand, product name, launch date, analysis window, series/family, hero SKU for comparison, and core competitors.
- If business data is missing, ask for online/offline/medical sell-out value, units, evolution, weight, AUP, channel split, and market ranking.
- If consumer feedback is missing, ask for PSR, ecommerce review export, social listening export, customer service notes, BA/frontline survey, or channel feedback notes.
- If several files conflict, use the most recent official file by default and note the conflict in the source limitations section.
- If a workbook contains formulas without cached values, recompute only simple visible metrics when reliable; otherwise state that formulas were not available.

## Analysis Workflow

Work in this order:

1. Source inventory: list files/links, dates, channels, products, and evidence type.
2. Data quality check: identify missing time windows, channel gaps, formula/cache issues, duplicated files, and unclear product codes.
3. Business performance: summarize launch size, evolution, channel mix, online/offline/medical split, series weight, and market rank.
4. Customer and portfolio impact: analyze recruitment, new/repeat, age, AOV/spending, repurchase if available, and cross-buy with hero/series SKUs.
5. Product and story diagnosis: compare benefit, hero ingredient, formula, usage occasion, price/ml, and role versus existing series products and competitors.
6. MKT/search/channel evidence: include investment, search ranking, traffic, material conversion, and channel-specific feedback only when data is present.
7. Consumer voice: synthesize likes/unlikes, especially efficacy, texture, scent, price/promotion, packaging, logistics, and sensitive-skin concerns.
8. Actions: give practical next actions tied to evidence, separating business actions, product/story actions, channel actions, and data gaps.

## Feishu Document Rules

- Use a business memo tone. Start with `Executive Summary`.
- Use section headers matching the report framework unless the available data clearly requires a shorter report.
- Keep original Chinese quotes short and selective; translate/summarize for an English DMI-style report.
- Do not overclaim causality. Use wording such as `suggests`, `is consistent with`, or `needs validation` when the data is directional.
- Every major claim should be traceable to a named source or explicitly marked as an interpretation.
- For non-SKC brands, do not apply SKC-specific product-family logic unless the user provides equivalent series/SKU definitions.

## Common Output Sections

- Executive Summary
- Business Size & Channel Performance
- Market Ranking & Competitive Gap
- Customer Image & Recruitment
- Portfolio / Series Impact
- Product Story & Formula Comparison
- MKT / Search / Asset Effectiveness
- Channel Feedback
- PSR / Consumer Voice
- Actions & Data Gaps

## Quality Bar

The final Feishu document should read like an internal analyst deliverable, not a file summary:

- Conclusions are explicit and decision-oriented.
- Tables are compact and only used where they support a conclusion.
- Missing data is surfaced clearly.
- The document preserves enough source traceability for another team member to audit it.
- The default result is self-contained; readers should not need to open every raw file to understand the launch diagnosis.
