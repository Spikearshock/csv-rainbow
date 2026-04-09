# CSV Rainbow

## Main Features
* Highlights columns in CSV, TSV, semicolon, and pipe-separated files with distinct colors.
* Query, transform, and filter data using a built-in SQL-like language (RBQL).
* Augmented tracking of up to 3 columns of interest with auxiliary decorations.
* Align columns graphically or with extra spaces and Shrink (trim spaces from fields).
* Optional sticky header line.
* Provide info about column on hover.
* Automatic CSV consistency checks (CSVLint).
* Optional alternating row background colors for improved readability.
* Multi-cursor column edit.
* Copy in Excel and Markdown format for export.
* Works in browser ([vscode.dev](https://vscode.dev/)).

![screenshot](https://i.imgur.com/ryjBI1R.png)

## Usage

CSV Rainbow looks better and is more usable in general with dark mode.  
Manually enable highlighting by running the `Set rainbow separator` command or by clicking on the current language button in the bottom right corner and choosing one of the built-in CSV dialects.

#### Supported separators

| Language name | Separator | Extension | Properties |
|---|---|---|---|
| csv | , | .csv | Quoted fields |
| tsv | Tab | .tsv, .tab | No quoting rules |
| csv (semicolon) | ; | | Quoted fields |
| csv (pipe) | \| | | Quoted fields |
| csv (whitespace) | Whitespace | | No quoting rules |
| dynamic csv | Custom | | Custom |

## RBQL (Rainbow Query Language)

RBQL is a technology for (not only) parsing CSV files. It is an SQL-like language which provides fast and easy way to query, transform, and filter data.

## License

MIT
