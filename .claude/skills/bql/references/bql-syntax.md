# BQL syntax reference

Source: Bloomberg BQLX Excel whitepaper (`BQLX.pdf`, pp. 100-111; on the user's PC in Downloads). It covers query structure, not every data item. Examples show what to type in Excel; when writing a file, store them as described in rule 2 of `SKILL.md`.

## Structure

```excel
=BQL("Universe", "Expression", "Optional Parameter", "Optional Local Variable")
=BQL("IBM US Equity, MSFT US Equity", "px_last")
=BQL("members(['SX5E Index'])", "name().value, id().weights")
```

- Separate tickers with commas. Use square brackets only inside a universe function such as `members()`.
- Convert an Excel date with `=BQL.Date(BToday())`.

## Monthly history

```excel
=BQL("SX5E Index",
  "px_last(dates=range(2016-08-01,0D),per=M,fill=PREV) as #Price")
```

The whitepaper also documents `"dates=range(...)"`, `"per=M"`, `"fill=PREV"` as separate global arguments (p. 101). Prefer the form above.

## Display parameters

| Parameter | Effect |
|---|---|
| `showids`, `showdates`, `showheaders` | Return or hide IDs, dates, headers |
| `transpose=True` | Horizontal output |
| `xlsort=ASC\|DESC` | Date order |
| `groupbyfields=True\|False` | Group by field or identifier first |

Set the first three explicitly whenever other formulas depend on column order.

## Local variables

Pass each as its own argument, prefixed with `#`:

```excel
=BQL("members(['SXXP Index'])",
  "(sum(group(#up))-sum(group(#down)))/(sum(group(#up))+sum(group(#down))) as #ERI",
  "#up=contributor_revisions(is_eps(fpt=A,fpo=1,ae=E),NUMUP,4W)",
  "#down=contributor_revisions(is_eps(fpt=A,fpo=1,ae=E),NUMDN,4W)")
```

## BQL.List and BQL.Query

- `BQL.List()` feeds `BQL.Query()` only; ordinary `BQL()` cannot use it.
- Use `BQL.Query()` only when raw `let() get() for() with()` syntax makes a complex query clearer.

## Batched requests

Several indices, several fields:

```excel
=BQL("SXXP Index, SX5E Index, DAX Index",
  "px_last().value as #Price, pe_ratio(fpt=BT,fpo=1,ae=E).value as #PE_NTM, is_eps(fpt=BT,fpo=1,ae=E).value as #EPS_NTM",
  "showids=True", "showdates=False")
```

Filtered constituents in one request (B2 = index ticker, D2 = market-cap floor in raw currency units):

```excel
=BQL("filter(members(['"&$B$2&"']),cur_mkt_cap>="&$D$2&")",
  "name().value as #Name, classification_name(gics,1) as #Sector, id().weights as #Weight, cur_mkt_cap().value as #MarketCap, px_last().value as #Price, is_eps(fpt=BT,fpo=1,ae=E).value as #EPS_NTM, pe_ratio(fpt=BT,fpo=1,ae=E).value as #PE_NTM",
  "showids=True", "showdates=False", "showheaders=True")
```
