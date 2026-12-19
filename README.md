# netflix_data_cleaning_week2
<p align="center">
  <img src="assets/banner.svg" alt="Netflix Titles: cleaned, counted, pivoted. Animated film strip of titles released per year, peaking at 1,145 in 2018" width="100%">
</p>

# Netflix Titles Analysis

A small data analytics project on the public Netflix titles dataset. The raw file is cleaned in Excel, then analysed with formulas and pivot tables.

## What this project does

1. **Clean the data** (Week 1): fix blanks, misplaced values, dates and duplicates, and log every change.
2. **Find key numbers with formulas** (Week 2): 15 formulas such as `COUNTIF`, `COUNTIFS`, `AVERAGE`, `IF`, `VLOOKUP` and `INDEX/MATCH`.
3. **Summarise with pivot tables** (Week 2): titles by type and titles by release year.

## Key findings

| Question | Answer |
|---|---|
| Titles after cleaning | 8,803 (6,128 Movies and 2,675 TV Shows) |
| Country with the most titles | United States, 3,688 titles |
| Year with the most releases (2012 to 2021) | 2018, 1,145 titles |
| Titles released in 2020 | 953 (517 Movies) |
| Most common genre tag | International Movies, 2,751 titles |
| Titles with no director listed | 2,633 |

## Workbook sheets

| Sheet | What it holds |
|---|---|
| `Raw_Data` | Original file, untouched |
| `Cleaned_Data` | Cleaned table, 8,803 rows and 12 columns |
| `Cleaning_Log` | Every cleaning step and its result |
| `Pivot_Tables` | Two pivot tables: by type and by release year |
| `Analysis` | Counts by type, country, release year and genre |
| `Formula_Analysis` | The 15 formulas and their results |
| `Answers` | Answers written as simple sentences |

## Data cleaning in short

- Blank director, cast and country values became `Not Available`; unknown `date_added` values were left blank, not guessed.
- Three durations (`74 min`, `84 min`, `66 min`) were moved from `rating` to `duration`.
- Dates were converted to real date values and extra spaces were trimmed.
- 4 duplicate records (same details, different `show_id`) were removed: 8,807 to 8,803 rows.

## Tools

Microsoft Excel (formulas, pivot tables), Google Sheets for sharing.

## How to open

1. Download `Netflix_Week2_Final.xlsx`.
2. Open it in Excel, or upload it to Google Drive and open with Google Sheets.
3. Edit the yellow cell on `Formula_Analysis` to look up the release year of any title.
