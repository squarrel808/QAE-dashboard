---
name: bql
description: Build, audit, fix, and optimize Bloomberg BQL/BDP/BDH formulas and Bloomberg-enabled Excel workbooks for index, sector, and constituent analysis, and locate the current rules for the QAE BQL/BQuant pipeline. Use for BQL(), BQL.Query(), members(), filtered universes, estimate history, EPS revision breadth, contribution analysis, Bloomberg refresh errors (#VALUE!, Invalid Parameter, 수식 제거), "블룸버그 엑셀", "BQL 수식", BQuant_Master, or 데일리시황/BQL work.
---

# Bloomberg BQL Excel

Paths are relative to the repository root. If two documents disagree, the more recently dated user instruction wins; code shows what is actually calculated.

## Pick the task

- **Excel formulas or workbooks**: follow this file. Read `references/bql-syntax.md` for syntax, display parameters and query examples, and `references/metrics.md` before calculating EPS revisions, breadth or contributions.
- **A workbook that failed to open or refresh**: start with "Error signatures" below.
- **Reports, dashboards, BQuant_Master, 아침시황**: no BQL formula is needed; these read BQuant exports. Read `데일리시황/BQL/memory.md`, which points to the current rule for each job.

## Rules for formulas

### 1. Default pattern: BQL for the list, BDP/BDH for the data

This is the user's proven pattern ("B22"):

1. One BQL returns only the filtered member list: `filter(members(['SPX Index'], dates=TODAY()), cur_mkt_cap >= 50000000000)` with `name().value`.
2. A header row holds Bloomberg field mnemonics.
3. Each cell uses `=BDP($ticker, field$header)`; history uses `=BDH(ticker, "PX_LAST", "-10CY", "", "Per=cm")`.

The user can swap a field by editing the header. Verified on the user's terminal: `SECURITY_NAME`, `GICS_SECTOR_NAME`, `CHG_PCT_1D`, `CHG_PCT_5D`, `PX_LAST`. Treat any other mnemonic as unverified.

Use one batched multi-item BQL instead when the user asks for BQL-only, when the data exists only in BQL (for example contributor revisions), or when the number of BDP/BDH calls is itself the problem. Never issue one BQL per stock.

### 2. Storage: single-cell array formula only

When writing `_xll.*` formulas with openpyxl, the array `ref` must be the anchor cell itself:

```python
from openpyxl.worksheet.formula import ArrayFormula
ws["B7"] = ArrayFormula(ref="B7", text='=_xll.BQL("members([\'SX5E Index\'])","name().value")')
```

| Storage form | Result |
|---|---|
| Array, `ref` = anchor cell only | Works |
| Array, `ref` = the whole output range | Fails: one query per cell, `#VALUE!` everywhere |
| Plain formula, no array | Fails: Excel repair deletes the formula on open |

### 3. Strings, references and spill space

- Keep each quoted Excel string literal at 255 characters or less; join longer arguments with `&`.
- Use absolute references (`$A$7`) for cells concatenated into a BQL string.
- Leave the spill area empty below and right of the anchor. Reserved areas must not overlap.

### 4. Dates

- Current data: omit the date, or use `0D`.
- `members(..., dates=TODAY())` works on the user's terminal and is allowed there. Elsewhere use `0D`; it is what the whitepaper documents.
- For history, put `dates=range(...)`, `per=M`, `fill=PREV` **inside each data item's parentheses**. In one failed refresh the separate global form appeared to be ignored for aliased expressions (an inference, not confirmed).
- `frq=cm` belongs only inside functions such as `iterationdates=range(...)`.

### 5. Units

- `cur_mkt_cap` filters in raw currency units: `50000000000` is 50bn. Make thresholds visible and editable; zero includes every member.
- Normalize index weights before multiplying: `=IF(RawWeight>1,RawWeight/100,RawWeight)`.

### 6. Layout

- Keep raw Bloomberg output separate from visible tables, which use ordinary Excel formulas. Hide raw ranges only after checking the column mapping.
- Use Arial and the workbook's existing color conventions; set full calculation on load.
- For a new or complex workbook, add a `BQL_Test` sheet of one-cell tests, verified syntax first.

## Error signatures

| Symptom | Likely cause |
|---|---|
| Whole range `#VALUE!`, one stray spilled table | Array `ref` covers a range (rule 2) |
| Formulas missing after opening; "제거된 레코드 … 수식" | Plain-formula storage (rule 2) |
| `Invalid Security … failed to evaluate: ""` | Reference points to an empty cell (rule 3) |
| `Function MEMBERS encountered an unexpected error` | Unsupported construct or query flooding |
| `#SPILL!` | Content in the spill area (rule 3) |

## Before delivery

1. Every `_xll.*` formula is a single-cell array whose `ref` equals its own cell.
2. No literal `#REF!`, `#DIV/0!` or `#NAME?`; no overlapping or occupied spill areas.
3. No string literal exceeds 255 characters.
4. Constituent universes use `members(['Index'])`; history parameters sit inside the item.
5. `showids`, `showdates` and `showheaders` match the columns the visible table reads.
6. Units, weights and metric definitions are stated.
7. Report the number of Bloomberg calls and every unverified field.
8. State that a final refresh in Bloomberg-enabled Excel is required. Never claim offline that data or entitlements were verified.

Never recalculate these workbooks in LibreOffice: it has no Bloomberg add-in and can overwrite formulas with `#NAME?`.

## Unverified constructs

`rolling(..., iterationdates=...)`, `grouprank()`, `matches(id, ...)`, `pct_chg()` and several estimate items are not in the BQLX whitepaper. Test each in `BQL_Test` first. For an unknown item, check BQLX, FLDS or the Function Builder; do not put API mnemonics such as `BEST_EPS` inside BQL.
