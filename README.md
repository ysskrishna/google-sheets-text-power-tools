# Text Power Tools - Change Case & Clean Text

[![Add to Google Sheets](https://img.shields.io/badge/-Add%20to%20Google%20Sheets-0F9D58?style=flat-square&logo=googlesheets&logoColor=white)](https://workspace.google.com/marketplace/app/text_power_tools_change_case_clean_text/808208635694) [![Documentation](https://img.shields.io/badge/Documentation-0969DA?style=flat-square&logo=githubpages&logoColor=white)](https://ysskrishna.github.io/google-sheets-text-power-tools/) [![Product page](https://img.shields.io/badge/Product%20page-0D9488?style=flat-square)](https://www.ysskrishna.space/products/google-sheets-text-power-tools) [![More Google Workspace add-ons](https://img.shields.io/badge/More%20Google%20Workspace%20add--ons-4285F4?style=flat-square&logo=google&logoColor=white)](https://www.ysskrishna.space/products?category=google-workspace-add-ons) [![Text Power Tools - Examples Workbook](https://img.shields.io/badge/Text%20Power%20Tools%20--%20Examples%20Workbook-0F9D58?style=flat-square&logo=googlesheets&logoColor=white)](https://docs.google.com/spreadsheets/d/1p-LPVYDIBFqkboDQUUswc8-F2ZEEDQ7jtP15WJ4dWSU/edit?usp=sharing) [![Text Power Tools blog](https://img.shields.io/badge/Text%20Power%20Tools%20blog-DB2777?style=flat-square)](https://www.ysskrishna.space/blog/tag/google-sheets-text-power-tools) [![Author site](https://img.shields.io/badge/author-ysskrishna.space-informational)](https://ysskrishna.space)

Clean up messy text in Google Sheets™: change case to UPPER, lower or Proper Case, trim spaces, add a prefix or suffix, extract emails, URLs and phone numbers, and split a cell into rows.

## Getting started

After installation, use the **Text Power Tools** menu in the spreadsheet menu bar and choose **Start**. The sidebar opens with five tabs: **Case**, **Insert**, **Clean**, **Extract**, and **Split**. Select the cells you want to change, choose an action, and click **Apply**.

Transforms run on the **active selection** and use each cell’s **displayed text** (what you see in the grid), then write the result back into those cells. **Split** is the exception: it writes its result to a new sheet and leaves your selection unchanged.

## Key features

### 1. Case

Change capitalization and programmer-style naming in one click.

**Common**

- **Sentence case** - Capitalize the start of sentences.
- **Capitalized Case** - First letter of each word uppercased.
- **lower case** / **UPPER CASE**
- **iNVERT cASE** - Swap upper and lower case per character.

**Advanced**

- **kebab-case**, **hyphen-case** (word-style hyphenation), **dot.case**
- **camelCase**, **PascalCase**
- **snake_case**, **SCREAMING_SNAKE_CASE**, **SCREAMING-KEBAB-CASE**
- **AlTeRnAtInG cAsE**

Programming-style cases split tokens from spaces, underscores, hyphens, dots, and camel boundaries when converting.

### 2. Insert

Add or inject text without formulas.

- **Add prefix** / **Add suffix** / **Add prefix and suffix** - Prepend, append, or both.
- **Insert at position** - Insert a string at a **1-based** character index (position `1` is before the first character; use **length + 1** to append at the end).

### 3. Clean

Trim and filter characters using Unicode-aware rules where noted.

**Whitespace**

- Trim start, trim end, or trim both ends.

**Keep / remove**

- **Keep alphanumeric only** - Letters and numbers (Unicode categories `\p{L}` and `\p{N}`).
- **Keep letters only** / **Keep digits only**
- **Remove all digits**

**Strip specific characters**

- Remove every occurrence of any character you list (for example currency or punctuation symbols).

### 4. Extract

Find patterns inside each cell and replace the cell’s contents with the matches joined together.

**Built-in presets**

- Email addresses
- URLs (`http` / `https`)
- **Link addresses (from linked text)** - The web address behind linked text, read from the cell’s links (several links in one cell are kept in order) and from `=HYPERLINK` formulas, rather than from the visible text.
- Phone numbers (flexible international-style pattern)
- **#hashtags** and **@mentions** (Unicode-friendly; the hashtag preset may also match hex-like tokens such as `#FF5733`)
- Dates: **MM/DD/YYYY**, **DD-MM-YYYY**, **YYYY-MM-DD** (pattern-based, not full calendar validation)
- **24-hour time** - `HH:MM` with optional `:SS`

**Options**

- **Custom regex** - Your pattern; the add-on runs it with the global flag.
- **Delimiter** - How to join multiple matches (leave empty for newline between matches).
- **Unique matches only** - Deduplicate before joining.

### 5. Split

Split a column with several lines (or comma-separated items) into rows and repeat the other columns on each row.

Select your whole table, enter the column letter, and click **Split into a new sheet**. Each item in that column gets its own row, and the other columns are copied onto every new row. The result goes to a new sheet named after the original with ` (split)` added, so your data is not changed.

**Split at**

- **New line (several lines in a cell)** (default)
- **Comma**
- **Semicolon**
- **Custom text** - Split at any text you enter in **Split at this text** (for example `|` or `/`).

**Options**

- **Column to split** - The column letter, for example `B`; it must be inside your selection.
- **First row is a header** (on by default) - Keep the first row once at the top instead of splitting it.
- **Trim spaces and skip empty items** (on by default) - Trim each item and drop empty ones.

Only text cells are split; numbers, dates and checkboxes keep their value, and formulas are copied as their results.

## Why Text Power Tools

- Stays inside Google Sheets with a compact sidebar
- Covers everyday cleanup (trim, strip, case) and extraction (emails, URLs, tags)
- Respects what you see in cells (display values) for predictable results

## Screenshots


<img src="website/public/assets/store_screenshots/main.jpg" alt="Text Power Tools sidebar overview" width="640" />

<img src="website/public/assets/store_screenshots/1.jpg" alt="Text Power Tools screenshot 1" width="280" />

<img src="website/public/assets/store_screenshots/2.jpg" alt="Text Power Tools screenshot 2" width="280" />

<img src="website/public/assets/store_screenshots/3.jpg" alt="Text Power Tools screenshot 3" width="280" />

<img src="website/public/assets/store_screenshots/4.jpg" alt="Text Power Tools screenshot 4" width="280" />

## Built and maintained by

Text Power Tools for Google Sheets is built and maintained by:

| | Name | GitHub | Role |
|---|------|--------|------|
| <img src="https://github.com/ysskrishna.png?size=120" width="60" height="60" alt="Y. Siva Sai Krishna"> | **Y. Siva Sai Krishna** | [@ysskrishna](https://github.com/ysskrishna) | Creator |

## Changelog

See [CHANGELOG](CHANGELOG.md) for release history.

## Support

If you find this project helpful:

- ⭐ Star the repository
- 🐛 [Report issues](https://github.com/ysskrishna/google-sheets-text-power-tools/issues)
- 🔀 Submit pull requests
- 💝 [Sponsor on GitHub](https://github.com/sponsors/ysskrishna)

## License

TODO(siva): this repository has no LICENSE file yet, so the code is "all rights reserved" by default. Pick a license (the optional `0005-license.patch` adds MIT) and replace this line, e.g. with: MIT © [Y. Siva Sai Krishna](https://github.com/ysskrishna) - see [LICENSE](LICENSE) for details.

---

<p align="left">
  <a href="https://github.com/ysskrishna">Author's GitHub</a> •
  <a href="https://linkedin.com/in/ysskrishna">Author's LinkedIn</a> •
  <a href="https://ysskrishna.space">Author's site</a> •
  <a href="https://workspace.google.com/marketplace/app/text_power_tools_change_case_clean_text/808208635694">Add to Google Sheets</a> •
  <a href="https://ysskrishna.github.io/google-sheets-text-power-tools/">Documentation</a> •
  <a href="https://www.ysskrishna.space/products/google-sheets-text-power-tools">Product page</a> •
  <a href="https://www.ysskrishna.space/products?category=google-workspace-add-ons">More Google Workspace add-ons</a> •
  <a href="https://www.ysskrishna.space/blog/tag/google-sheets-text-power-tools">Text Power Tools blog</a> •
  <a href="https://github.com/ysskrishna/google-sheets-text-power-tools">Repository</a> •
  <a href="https://docs.google.com/spreadsheets/d/1p-LPVYDIBFqkboDQUUswc8-F2ZEEDQ7jtP15WJ4dWSU/edit?usp=sharing">Text Power Tools - Examples Workbook</a> •
  <a href="https://github.com/ysskrishna/google-sheets-text-power-tools/issues">Report Issues</a>
</p>
