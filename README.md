# DASL Archive: The Data and Story Library

An archive of the **Data and Story Library (DASL)**, a collection of real datasets for teaching statistics. Each dataset came with a short "story" explaining where the data came from and what questions to ask of it. DASL was developed by Paul Velleman and hosted by Data Description, Inc. at `dasl.datadescription.com`. Its roots go back to the original DASL at Carnegie Mellon's StatLib (`lib.stat.cmu.edu/DASL`).

Data Description announced that it would cease operations and that the DASL Library would close on December 5, 2026. This archive was captured from the live site on **December 5, 2026**, so teachers, students and textbook users can still reach the data and stories.

> **Status of rights.** This is an independent preservation copy. It is not affiliated with or endorsed by Data Description, Inc. or Paul Velleman. The data and stories remain the work of their original authors and sources. See [Rights and removal requests](#rights-and-removal-requests).

## What is here

| | |
|---|---|
| Datasets | 702 |
| Data files | 700 |
| Datasets with a story | 493 |
| Statistical methods tagged | 54 |
| Cases per dataset | 4 to 394,519 (median 58) |
| Datasets with 30 to 100 cases | 241 |

## Layout

```
README.md
index.csv                       one row per dataset (see below)
datasets/
  3088_burgers.txt              the data file, exactly as DASL served it
  3088_burgers_story.md         title, methods, source, number of cases, and the story
  ...
```

Each file name starts with the dataset's **DASL download ID**, followed by the **slug from its DASL web address**. A dataset's data file and story file therefore sort together. Data files are tab-delimited, with variable names in the first row.

## Finding a dataset

- **From an old DASL link.** A link such as `https://dasl.datadescription.com/datafile/burgers/` maps to `datasets/*_burgers.txt` and `datasets/*_burgers_story.md`. You can also search the `url` column of `index.csv`.
- **From a textbook exercise.** DASL titles follow the exercise titles in the De Veaux, Velleman and Bock textbooks. Search the `title` column of `index.csv`, or search the repository by title.
- **By method or size.** Open `index.csv` in a spreadsheet and filter on `methods` (for example "Re-expression" or "Boxplots") or on `n_cases`.

### `index.csv` columns

| Column | Meaning |
|---|---|
| `id` | DASL download ID |
| `slug` | Name in the DASL web address |
| `title` | Dataset title as shown on DASL |
| `n_cases` | Number of cases as listed on DASL |
| `methods` | Statistical methods DASL tagged the dataset for |
| `source` | Source of the data as listed on DASL |
| `url` | Original DASL page |
| `data_file` | Data file in `datasets/` (blank if DASL had no data) |
| `story_file` | Story file in `datasets/` |
| `bytes`, `sha256` | Size and checksum of the data file |
| `status` | Capture status (`ok`, or a note) |
| `archived` | Capture date |

## Loading data

R:

```r
burgers <- read.delim("datasets/3088_burgers.txt")
```

Python:

```python
import pandas as pd
burgers = pd.read_csv("datasets/3088_burgers.txt", sep="\t")
```

## Notes on completeness

- **Everything public was captured.** The capture covered all 702 dataset pages listed in DASL's sitemap. Download IDs from 2800 to 4300 were also checked for data files that no page linked to. Real files exist only between IDs 3038 and 4055, and all of them are included.
- **Two datasets were empty on DASL itself:** `male_body_measurements-x` (3990) and `hurricane_frequencies_2024` (4034). Their pages had no data and no case count. Their story files are included.
- **One duplicate was left out.** ID 3590 (`3577-autosave-v1.txt`) had no page and is byte-for-byte identical to `3577_swim-and-run.txt`.
- **One story was password-protected:** `shoe-sizes` (3447). The data file is included.
- **208 datasets have no story text** on DASL. Their story files say so.
- **Story text is reproduced as written**, including the original typos. Only the formatting was converted from the web page to Markdown.
- **Some datasets come in dated versions.** For example, `new-york-bridges-2016` and `new_york_bridges_2020` are separate entries, as on DASL.
- The Internet Archive's Wayback Machine also holds copies of most DASL pages.

## Rights and removal requests

DASL did not publish a license for its data or stories. Many datasets come from published studies, government sources, or the textbooks of De Veaux, Velleman and Bock. The stories were written by Data Description. This archive is shared for teaching and preservation, with attribution to DASL and Data Description, Inc. Please cite the original sources listed in each story file where they are given.

If you hold rights to any material here and want it changed or removed, contact **[maintainer name and email]**, or open an issue.

## Citing

> Velleman, P. F., and Data Description, Inc. *DASL: The Data and Story Library.* Archived copy captured December 5, 2026. [repository URL / DOI]

## Acknowledgments

With thanks to Paul Velleman and Data Description, Inc. for decades of DASL, and to everyone who taught with it.
