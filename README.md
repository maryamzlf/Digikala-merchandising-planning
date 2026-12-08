# Digikala | Retail Merchandising & Assortment Planning

**Maryam Zolfaghar** · University of North Texas · Graduate academic case study (Fall 2024)  
Portfolio revision: December 2026

## Executive summary

This independent case study develops a six-month merchandising and assortment strategy for a multi-category e-commerce retailer, using Digikala as the business context. The analysis connects sales planning, inventory requirements, purchasing, category mix and marketing resource allocation.

**All financial values are illustrative academic planning inputs, not audited Digikala results.** No company affiliation, proprietary transaction data, or implementation outcomes are claimed.

| Planning measure | Scenario |
|---|---:|
| Prior-period sales assumption | $325M |
| Initial six-month sales plan | $353M (+8.6% vs. prior period) |
| Revised six-month sales plan | $366M (+12.6% vs. prior period) |
| Revised purchase plan at retail (source) | $335M |
| Revised purchase plan at cost (source) | $282M |
| Proposed revised marketing budget | $5.5M (+22.2% vs. baseline) |

## Business questions

- How should sales, markdowns, receipts and inventory be coordinated across a six-month planning horizon?
- Which product categories, styles and colors should receive assortment priority?
- Which marketing investments support the proposed growth and customer-segment strategy?
- Which assumptions and reconciliation issues must be resolved before the plan could be operationalized?

## Approach and deliverables

1. Compare March–August prior-period, initial-plan and revised-plan sales assumptions.
2. Review beginning-of-month (BOM), end-of-month (EOM), markdown and purchase assumptions; calculate year-over-year growth and diagnostic inventory/receipt checks.
3. Build category, style and color allocations across electronics, fashion, home and kitchen, beauty and personal care, toys and baby products, and other categories.
4. Evaluate marketing channels, budget allocation and proposed KPIs for customer experience, category expansion and regional growth.

### Sales planning

| Month | Prior period ($M) | Initial plan ($M) | Revised plan ($M) |
|---|---:|---:|---:|
| March | 50 | 53 | 54 |
| April | 52 | 55 | 57 |
| May | 54 | 58 | 60 |
| June | 55 | 60 | 62 |
| July | 56 | 62 | 65 |
| August | 58 | 65 | 68 |
| **Total** | **325** | **353** | **366** |

### Assortment allocation

The original category weights total 110%. The portfolio revision normalizes these proportionally to 100%, preserving the original relative priorities rather than silently changing the strategy.

| Category | Original | Normalized |
|---|---:|---:|
| Electronics | 40% | 36.36% |
| Fashion | 20% | 18.18% |
| Home & Kitchen | 15% | 13.64% |
| Beauty & Personal Care | 15% | 13.64% |
| Toys & Baby Products | 10% | 9.09% |
| Other Categories | 10% | 9.09% |
| **Total** | **110%** | **100%** |

The detailed model includes hierarchical style and color allocations. Percentages are calculated at full precision; displayed rounding may affect totals.

## Data quality and limitations

- The original workbooks contain static scenario inputs, not historical transaction-level records.
- Revised monthly BOM inventory does not equal the preceding month's EOM inventory. The workbook flags these gaps rather than treating the source as a reconciled inventory roll-forward.
- For diagnostic purposes only, markdown rate is assumed to apply to sales. Required retail receipts are then calculated as sales + markdown dollars + EOM − BOM. Actual open-to-buy requires information on outstanding orders and inventory adjustments that was not supplied.
- The source's target stock-to-sales ratio of 1.3 is retained alongside the separately calculated BOM-to-sales ratio. The source does not establish the ratio's precise definition.
- Source purchase costs are retained; a consistent cost-to-retail or initial-markup assumption is not established.
- The financial, marketing and operational targets are proposals, not achieved results. Company-specific claims and technology implementations have not been independently verified.

## Files

- [Merchandising Planning Model.xlsx](Merchandising%20Planning%20Model.xlsx) — six-sheet Excel model with preserved inputs, formula-driven diagnostics, category normalization, detailed assortment allocations and marketing budget.
- [Strategy brief](strategy-brief.md) — business context, merchandising recommendations and proposed marketing KPIs.
- [Monthly planning inputs](data/monthly-plan.csv)
- [Assortment inputs](data/assortment-inputs.csv)
- [Marketing budget inputs](data/marketing-budget.csv)

## Skills demonstrated

Retail merchandise planning · Sales and inventory scenario analysis · Assortment breadth and depth · Markdown planning · Purchase planning · Excel modeling · Data quality validation · Marketing budget allocation · Business strategy

## Source and attribution

Original academic project: *Merchandising Strategy Project*, MDSE 5570 — Merchandising Analytics for Retail Buying Strategies, University of North Texas, Fall 2024. Author: Maryam Zolfaghar. Portfolio revision adds transparent formula-based calculations, data validation and a condensed presentation with AI assistance. Original course submission files are not redistributed.

Contextual references cited in the original project (not independently reverified for this revision):
- [Digikala 1402 annual report](https://about.digikala.com/reports/digikala1402/)
- [Digikala marketing team](https://careers.digikala.com/teams/marketing/)
- [DMBoard annual report coverage](https://dmboard.media/news/digikala-annual-report/)
- [Digikala marketing team profile](https://theorg.com/org/digikala-group/teams/marketing-team)
