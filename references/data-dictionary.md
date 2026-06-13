# Data Dictionary

Use this dictionary to map common launch-analysis files and metrics. Names vary by export; match by business meaning, not only exact header names.

## Source Types

### Sell-Out Business Report

Common files:
- `Product Sell-Out Report`
- `AUP Value`
- `Units`
- Channel reports by month or YTD.

Common sheets:
- `SKC All Channel`
- `SKC Online`
- `SKC Offline`
- `Home`
- `Remark`

Key fields:
- Value, AUP Value, GMV, sales amount
- Units, unit sales
- LY Value or LY Units
- Evol%
- W%, weight, share
- All Channels, Online, Offline, Retail, Medical
- Tmall FSS, JD, WeChat, Douyin, Mini Program

Use for:
- Business size
- Channel mix
- Value/unit evolution
- Product family weight
- Online/offline/medical split

### New Product Tracking

Common files:
- `新品tracking`
- Launch YTD tracking
- Product-code mapping workbook

Common fields:
- Product code, product name, launch date
- Channel
- Purchasers, buying customers, 购买人数
- Brand new customers, 品牌新客
- Repeat/old customers, 品牌老客
- Units, 购买件数
- Product sales amount, 单品购买金额
- New customer business, 品牌新客生意
- Cross-buy customer count, 同时购买...客数
- Orders, 购买单数
- Total order amount, 所在订单总金额
- IPT, AUS, CPT, Spending

Use for:
- Launch customer scale
- New vs old customer mix
- Cross-buy with hero SKU
- Add-on or regimen role
- Channel-level launch diagnosis

### CRM / Customer Image

Common files:
- `CRM report`
- `MKT CRM Report`
- Product CRM data

Common fields:
- New/repeat customer
- Recruitment customer
- Customer count
- Age
- AOV, spending, 客单价
- IPT, 客单件
- Repurchase
- Gender, city tier, member level if available

Definitions:
- New customer: customer who had not bought the brand before the period.
- Recruitment customer: customer whose first brand order includes the product.
- Recruitment rate: recruitment customers divided by total product customers.

Use for:
- Customer image
- Recruitment quality
- Comparison to brand total, family total, or hero SKU

### Market Ranking / Sector Analysis

Common files:
- `Tmall Product_Efficacy Analysis`
- Product analysis export
- Category/sector ranking

Common fields:
- PRODUCT
- Sales amount, 销售额, GMV
- Share
- Evol%
- Volume, 销量
- Estimated average price, 预估均价
- Rank/order row
- Store sales, Tier2 sales, LJQ sales or platform segments

Use for:
- Category ranking
- Competitive gap to TOP1/TOP10
- Sector size and share
- Price-band context

### MKT / Search / Asset Effectiveness

Common fields:
- Investment/spend
- Exposure/impression
- Clicks, CTR
- Conversion, CVR
- Search index, search rank
- Keyword, benefit word, category word
- Material ID, asset, product page, live room
- Traffic source and transaction attribution

Use for:
- Demand creation
- Search ownership
- Content/material conversion
- Channel-specific optimization

### PSR / Consumer Comment / Social Listening Export

Common materials:
- PSR deck
- Ecommerce comment export
- Social listening export provided by user
- Customer service notes

Common taxonomy:
- Like and unlike summary
- Product efficacy
- Hydrating/moisturizing
- Soothing/anti-allergy
- Sensitive skin suitability
- Breakout, irritation
- Texture and sensation
- Sticky/non-sticky
- Scent
- Price and promotion
- Package
- Logistics
- General likeness

Use for:
- Consumer voice
- Product risk
- Communication and education gaps
- Claims to reinforce or soften

### BA / Frontline Selling Difficulty

Common files:
- Selling difficulty collection form
- Training feedback survey
- Offline team feedback

Common fields:
- Department/store
- Submit time
- Biggest selling difficulty
- Training attendance
- Ingredient understanding
- Whether trial/recommendation was performed
- One-sentence selling point
- Self-reported selling barrier
- Needed training/support

Use for:
- Offline/retail action plan
- BA script diagnosis
- Training and objection-handling needs

## Metric Interpretation

- Value and units should be read together. Value growth with weak unit growth can indicate price/mix effects; unit growth with weak value growth can indicate promotion pressure.
- W%/share is context-sensitive. Always state the denominator: brand total, product family, online channel, category, or platform sector.
- Evol% requires a comparable period. If the comparison base is unclear, mark as data limitation.
- AUP usually means average unit price/value context in sell-out reports. Confirm workbook definition if it conflicts with AUS/AOV.
- IPT reflects items per transaction/order when defined in tracking files.
- AUS/spending can differ by workbook. Use source label and avoid renaming unless definitions are clear.
- Cross-buy is not automatically incremental. Treat it as portfolio relationship evidence, not proof of sales lift.
- Recruitment rate and new-customer share are not identical. Keep the source definition visible.

## Required Source Traceability

For each major section, preserve:
- Source file or Feishu link name
- Sheet/page/slide if practical
- Time window
- Channel coverage
- Product/SKU mapping
- Known limitations

## Common Data Gaps

Ask for or mark gaps when missing:
- Launch date and analysis window
- Product code/SKU mapping
- Hero SKU or series comparison product
- Channel sell-out value and units
- Online platform split
- Offline/medical split
- Market sector/ranking data
- MKT investment/search/material conversion
- CRM new/repeat/recruitment data
- PSR/comment export
- BA/frontline selling feedback
- Competitor product story/formula reference
