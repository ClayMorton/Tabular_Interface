# tableheaders

Header rows with levels and header columns for tagged LaTeX tables, and a
`Headers` attribute (ISO 32000-2, Table 384) on every table cell that has
header cells.

This is an experiment for the interface discussion in
[latex3/latex2e#2308](https://github.com/latex3/latex2e/pull/2308). Expect the
names and the syntax to change.

## Requirements

LaTeX 2026-06-01 or later with table tagging on:

```latex
\DocumentMetadata{tagging=on}
\documentclass{article}
\usepackage{tableheaders}
```

It works with `tabular` and `tabular*`. It doesn't work with `longtable` yet,
and `array` in math isn't tagged as a table.

## Header rows

Put `\headerrow` at the start of a row to make it a header row. You don't have
to count rows for `table/header-rows`. It works like `\hline`, so it can come
before `\multicolumn`, and `\hline` can come before or after it.

```latex
\begin{tabular}{ll}
\headerrow Name & Value \\ \hline
a & 1 \\
\end{tabular}
```

## Header columns

Put `\headercolumn` in the `>{...}` of a column to make it a header column.
It only applies to this table, so nothing has to be reset for the next one.

```latex
\begin{tabular}{>{\headercolumn}ll}
\headerrow Name & Value \\ \hline
a & 1 \\
b & 2 \\
\end{tabular}
```

It works in any column, `p` columns too, and for several columns.
`\newcolumntype{H}{>{\headercolumn}l}` makes `H` a header column.

`table/header-rows` and `table/header-columns` still work, and you can use them
together with `\headerrow` and `\headercolumn`.

## Levels

A header row in the body of a table replaces some of the header rows above it.
The code can't always tell which ones, so give the rows a level:

```latex
\begin{tabular}{>{\headercolumn}ll}
\headerrow[level=1] \multicolumn{2}{c}{Central nervous system} \\
\headerrow[level=2] \multicolumn{2}{l}{Gray matter} \\
\headerrow[level=3] Structure & Description \\
Center & ... \\
\headerrow[level=2] \multicolumn{2}{l}{White matter} \\
\headerrow[level=3] Structure & Description \\
Funiculus & ... \\
\headerrow[level=1] \multicolumn{2}{c}{Peripheral nervous system} \\
\headerrow[level=3] Structure & Description \\
Ganglion & ... \\
\end{tabular}
```

A header row hides the header rows above it that have the same or a higher
level number, once a data row is between them. Header rows with no data row
between them don't hide each other. So the white matter rows keep "Central
nervous system", and the peripheral rows lose it.

A level is a whole number. A header row without a level isn't compared with
rows that have one, so give every header row of a table a level, or none.

## Without levels

Every cell that has header cells gets a `Headers` array with their IDs: row
headers first, then column headers, nearest first. They are found with the
[HTML algorithm](https://html.spec.whatwg.org/multipage/tables.html#header-and-data-cell-semantics)
for assigning header cells, with these changes:

- A data cell with no row header on its left looks right, and one with no
  column header above it looks down. This covers header columns on the right
  and header rows at the bottom.
- A header row in the body hides header cells above it with the same columns
  only as often as its block has rows. With header rows 1, 2 and 5, the cells
  below row 5 get rows 5 and 1.
- A row header counts as a data cell when looking up, and a column header when
  looking left.
- A header cell spanning several columns or rows only gets the headers that
  span all of them, since `Headers` are recursive.
- Empty header cells are kept.

The code works on the logical column order, so right-to-left tables get the
same `Headers` as left-to-right ones.

## Notes

- `\tagpdfsetup` settings like `table/header-columns` stay on for every
  following table; `\headerrow` and `\headercolumn` only apply to their own.
- The `clemson` package writes `Headers` itself. With it, `\headerrow` and
  `\headercolumn` only mark header rows and columns, and levels aren't used.
- In a `longtable` and in layout tables (`table/tagging=presentation` or
  `div`), `\headerrow` and `\headercolumn` do nothing.

## License

LaTeX Project Public License 1.3c or later. See `LICENSE`.
