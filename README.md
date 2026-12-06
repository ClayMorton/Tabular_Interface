# tableheaders

Header rows with ids and header columns for tagged LaTeX tables, and a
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

## Ids

A header row in the body of a table replaces some of the header rows above
it. When the shape of the rows can't tell which ones, give them ids, as in
HTML. An id is a number or a word and only applies to its own table.

- A header row with the same id as an active header row replaces that row and
  every active header row after it. This also works right under that row, for
  example for an empty group.
- A header row with a new id is added.

In McGraw Hill's Table 15.2 the two system rows get the same id, so the
peripheral rows replace the central nervous system. The other rows need none:

```latex
\begin{tabular}{>{\headercolumn}ll}
\headerrow[id=system] \multicolumn{2}{c}{Central nervous system} \\
\headerrow \multicolumn{2}{l}{Gray matter} \\
\headerrow Structure & Description \\
Center & ... \\
\headerrow \multicolumn{2}{l}{White matter} \\
\headerrow Structure & Description \\
Funiculus & ... \\
\headerrow[id=system] \multicolumn{2}{c}{Peripheral nervous system} \\
\headerrow Structure & Description \\
Ganglion & ... \\
\end{tabular}
```

A group row under a title row has the same shape as the title, so without an
id it replaces the title. A new id keeps both:

```latex
\begin{tabular}{ll}
\headerrow \multicolumn{2}{c}{Title} \\
\headerrow A & B \\
a1 & b1 \\
\headerrow[id=group] \multicolumn{2}{l}{Group} \\
a2 & b2 \\
\end{tabular}
```

## Rows without ids

A header row is a row of column header cells. Its cell count is the number of
cells in it; a `\multicolumn` counts once. Header rows without an id follow
these rules:

- Header rows before the first data row are all kept.
- A header row after data rows replaces the latest header row with the same
  cell count that was active before its block, and the rows after that one,
  but not the rows of its own block. With rows of 2, 4 and 8 cells, a new
  4-cell row replaces the old 4-cell and 8-cell rows and keeps the 2-cell row.
- A full-width header row (one cell) after data rows replaces only the latest
  full-width row that was active before its block.
- A row with nothing to replace is added.

Limits:

- Only the shape is compared. A group row looks like a title row, and the
  McGraw system rows look like the part rows, so these need ids.
- A group label placed after its rows, like a subtotal label, gives each group
  the previous group's label. Neither ids nor cell counts fix that.

## Headers

Every cell that has header cells gets a `Headers` array with their IDs: row
headers first, then column headers, nearest first.

- Each cell takes, from each header row active above it, the header cells
  over its columns.
- Row headers come from header columns, found with the
  [HTML algorithm](https://html.spec.whatwg.org/multipage/tables.html#header-and-data-cell-semantics)
  for assigning header cells. A header column after data columns hides the
  header columns to its left only as often as its block has columns.
- A data cell with no row header on its left looks right, and one with no
  header row above it looks down. This covers header columns on the right and
  header rows at the bottom.
- A column header counts as a data cell when looking left, and a row with a
  row header in it isn't a header row.
- A header cell spanning several columns or rows only gets the headers that
  span all of them, since `Headers` are recursive.
- Empty header cells are kept.

The code works on the logical column order, so right-to-left tables get the
same `Headers` as left-to-right ones.

## Notes

- `\tagpdfsetup` settings like `table/header-columns` stay on for every
  following table; `\headerrow` and `\headercolumn` only apply to their own.
- The `clemson` package writes `Headers` itself. With it, `\headerrow` and
  `\headercolumn` only mark header rows and columns, and ids aren't used.
- In a `longtable` and in layout tables (`table/tagging=presentation` or
  `div`), `\headerrow` and `\headercolumn` do nothing.

## License

LaTeX Project Public License 1.3c or later. See `LICENSE`.
