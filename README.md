# MEX4 Corpus — Analysis and Public-Source Verification

Analysis of the active **MEX4** reference corpus (dataset `me4-20261204-220900`):
**6 files, 2,677 indexed chunks**. Every figure in these artefacts was recomputed
directly from the corpus files — no number is quoted from a summary.

## Artefacts

| File | What it is |
|---|---|
| [`MEX4_Corpus_Analysis_Report.pptx`](MEX4_Corpus_Analysis_Report.pptx) | 14-slide deck — corpus anatomy, analytics, comparator, audit, public verification, verdict |
| [`MEX4_Corpus_Analysis_Report.tex`](MEX4_Corpus_Analysis_Report.tex) | LaTeX source (13-page article, booktabs/longtable) |
| [`MEX4_Corpus_Analysis_Report.pdf`](MEX4_Corpus_Analysis_Report.pdf) | Compiled 13-page PDF report |
| [`corpus-verification.html`](corpus-verification.html) | Standalone, dependency-free HTML verification page with per-claim verdicts and filters |

## Corpus

6 files / 2,677 chunks:

| File | Type | Chunks |
|---|---|---|
| `7-11_Store_Inventory_v2_no_circular_refs.xlsx` | XLSX | 1,227 |
| `Mighty_Mart_Inventory.xlsx` | XLSX | 1,324 |
| `7-11_Branch_Directory.docx` | DOCX | 97 |
| `BS_Applied_Intelligence_Curriculum.pdf` | PDF | 18 |
| `BS_Applied_Intelligence_Course_Flowchart.pdf` | PDF | 8 |
| `UAI_Org_Chart.pdf` | PDF | 3 |

## Headline findings

**Recomputed from the 7-Eleven workbook** (SE7-STORE-001, 220 m², San Juan, Metro Manila):

- 1,555 SKUs (1,510 active, 45 discontinued) · 77,609 units on hand
- Stock value ₱2,727,742.23 at cost · ₱4,102,995.37 at retail
- 30-day revenue ₱4,002,579.84 · 74,513 units sold
- Average gross margin 33.63% (revenue-weighted 33.48%)
- 14 categories · 70 sub-categories · 24 suppliers · 241 brands
- 66 expired SKUs · 247 expiring ≤7 days · 330 ≤30 days · 1 out-of-stock · 27 at/below reorder

Note: `Total Qty`, `Stock Value` and `Item Status` ship as **uncalculated formula
cells**. All derived fields in this report were recomputed from base columns
(`Shelf Qty + Stockroom Qty`, `Qty × Unit Cost`, etc.).

## Verification status

**Internal consistency:** 17 checks → 11 pass, 6 fail. Failures cluster in generated
identifiers and cross-file joins, not in document arithmetic.

**Public-source congruence** (checked live, cited with dates in the HTML page):

| Check | Corpus | Public benchmark | Verdict |
|---|---|---|---|
| Average gross margin | 33.63% | 34.20% (PSC FY2025) | Congruent |
| Annual stock turns | 11.71× | 10–15× band | Congruent |
| VAT rate | 12% | 12% (BIR RMC 126-2024) | Exact |
| GS1 prefix (7-Eleven file) | 480 | 480 = Philippines | Exact |
| Branch count | 88 | 5,000+ real stores (Dec 2026) | 1.76% of network, declared fictional |
| Geographic spread | 54.5% Luzon | ~80% Luzon in reality | Divergent |
| EAN-13 check digit | 0/1,555 pass | 100% expected | **Failed** |
| Brand → supplier mapping | 28 of 35 rules violated | — | **Failed** (largest defect) |
| Daily sales trend vs SKU totals | 31,468 vs 74,513 units | same file, both "30 days" | **Failed** (2.37×) |

**Most dangerous defect for grounded QA:** the `Sales Analysis` sheet's 30-day daily
trend sums to 31,468 units while the inventory's `Units Sold (30d)` column sums to
74,513 — a 2.37× contradiction inside one file, invisible to retrieval and fatal to
an answer.

## Rebuild

```bash
pdflatex MEX4_Corpus_Analysis_Report.tex   # run twice
```

Requires `article, geometry, booktabs, longtable, xcolor, hyperref, array, tabularx,
enumitem, titlesec, fancyhdr`.

---

Prepared by **BACK-1**, SONJ4 crew · 5 December 2026.