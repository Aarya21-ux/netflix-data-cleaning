# netflix-data-cleaning
# Netflix Data Cleaning (Week 1 Internship Task)

**Intern:** Aarya Joshi
**Internship:** Yuva Intern, Data Analytics Winter Internship
**Date:** 19 December 2026
**Tools:** Microsoft Excel, Google Sheets

## About this project
This project cleans the **Netflix Movies and TV Shows** dataset so it is ready for analysis.

- **Dataset source:** https://www.kaggle.com/datasets/shivamb/netflix-shows
- **Original size:** 8,807 rows and 12 columns
- **Contents:** one row per title, with show_id, type, title, director, cast, country, date_added, release_year, rating, duration, listed_in (genres) and description. The data covers the Netflix catalog up to September 2021 (6,131 movies and 2,676 TV shows).

## Files in this repository
| File | What it is |
|---|---|
| `netflix_titles_cleaned.xlsx` | Workbook with three tabs: **Raw** (original data), **Cleaned** (after cleaning) and **Cleaning Log** (every change with counts) |
| `Week1_Data_Cleaning_Report_word.docx` | Report with the dataset description, before-and-after screenshots, cleaning log and five analysis questions |

Google Sheet: [open the sheet](https://docs.google.com/spreadsheets/d/1Sn3L7dmZib-b9oO6oQOlWNB-hFO4JrPZ_IsuEj-kPNU/edit?usp=sharing)

## Problems found in the raw data
- 4,290 blank cells in director (2,634), cast (825) and country (831), plus 10 blank dates and 4 blank ratings
- `date_added` stored as text (e.g. "September 25, 2021"), with extra spaces in 88 cells
- `duration` mixed minutes and seasons in one text column
- 3 rows had the running time typed in the rating column
- Rating labels "UR" and "NR" both mean not rated
- Stray commas and double spaces in a few text cells
- Duplicates: none found (checked full rows, `show_id`, and title + type + release year)

## Cleaning steps
1. Checked for duplicates, so 0 rows were removed.
2. Trimmed extra spaces in title, cast, description and date_added.
3. Removed stray commas and uneven spacing in country values.
4. Moved running times from the rating column to the duration column (3 rows).
5. Merged the "UR" rating label into "NR".
6. Filled blank director, cast and country cells with "Unknown", and blank ratings with "Unknown".
7. Converted `date_added` from text to real dates. The 10 missing dates were left blank rather than filled with text.
8. Added a `year_added` column.
9. Split `duration` into `duration_value` (number) and `duration_unit` (min / Seasons).
10. Changed "Season" to "Seasons" so there is one label.

**Result:** 8,807 rows kept, columns went from 12 to 14. The only remaining blanks are the 10 missing `date_added` values. The full change log is in the **Cleaning Log** tab.

## Questions I want the data to answer
1. How many Movies and TV Shows are there, and how has the number added each year changed?
2. Which 10 countries have the most titles, and where does India rank?
3. Which genres appear most often?
4. What is the average movie length in minutes, and how many seasons does a typical TV show have?
5. Which ratings (TV-MA, TV-14, R, etc.) are most common, and does this differ between movies and TV shows?
