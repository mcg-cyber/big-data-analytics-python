# Assignment 2 — Cleaning Data

This folder contains the completed Jupyter notebook `26_CleaningData_Solved.ipynb`.

## Contents

- **Part 1 — NFL play-by-play data (2009–2017):** loading and inspecting the data; selecting one game; measuring missingness; comparing deletion of incomplete rows versus columns; filling missing values with zero, backfilling, and column medians.
- **Part 2 — Unicorn companies:** loading and inspecting the spreadsheet; filtering companies by country; converting valuations to numeric values and euros; detecting/removing exact duplicates; standardizing common United States spellings; binning valuations and charting their frequencies.

## Required files

The large source datasets are **not included**:

- `NFL2009-2017.csv`
- `UnicornsDirty.xlsx`

Place both files in the **same working directory** as the notebook before running it. The filename and capitalization must match, or update `nfl_path` and `excel_path` in the relevant cells.

## How to run

1. Open `26_CleaningData_Solved.ipynb` in JupyterLab, Jupyter Notebook, or a compatible editor.
2. Install the dependencies in your environment if needed:

   ```bash
   python -m pip install pandas numpy matplotlib openpyxl notebook
   ```

3. Set the notebook's working directory to the folder containing the two datasets.
4. Run all cells **from top to bottom**. The notebook prints counts, shape information, missingness percentages, unique country labels, duplicate counts, and valuation-bin frequencies from the files you supply.

## Interpretation notes

- **Part 1, 1.1(b) and 1.2(b):** Each row of the NFL play-by-play data represents a recorded play/event in a game. Multiple rows share a game identifier because a game consists of many plays.
- **Part 1, 1.3(e) and 1.4(c):** Removing every row or column with a missing value can destroy a large fraction of useful information. The notebook compares resulting shapes; those actual results should guide whether deletion is reasonable.
- **Part 1, 1.5:** Zero-filling, vertical and horizontal backfilling, and median imputation are demonstrations. A method suitable for one variable may be inappropriate for another; in particular, horizontal backfilling may copy values between unrelated columns.
- **Part 2, 2.1(b):** The example filter is `Finland`. Familiarity with individual companies/products should be answered by inspecting the names printed from the spreadsheet.
- **Part 2, 2.2:** `valueB_usd` is treated as a valuation in **billions of USD**. The assignment's fixed exchange multiplier is **0.95 EUR per 1 USD**, not a live exchange rate. Non-numeric values are converted to missing and counted for review.
- **Part 2, 2.4:** The country-cleaning step standardizes common abbreviations and misspellings for the United States. Other inconsistent country spellings should be identified and confirmed from the printed counts before extending the rules.
- **Part 2, 2.5:** The valuation ranges are `0–2`, `2–10`, and `over 10` billion USD. The first interval includes zero; the first two have inclusive upper bounds. You may change these cut points if your instructor prefers another grouping.

## Verification limitations

The source CSV and Excel datasets were not uploaded, so no real numerical results could be calculated or verified in advance. **The notebook code has been checked for syntax, but has not been executed against the actual datasets.** The answers that depend on the files are therefore printed dynamically when you run the notebook.

## Privacy and metadata

The notebook has no saved execution outputs, execution counts, notebook-level or cell-level metadata, or Colab provenance fields. The original inline JPEG reference image was re-encoded without embedded photo metadata. The notebook contains only code, assignment text and its inline image, plus brief explanatory comments. The README intentionally contains no personal name, account details, timestamps or file provenance.
