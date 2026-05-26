AI Model Used: ChatGPT Model 5.5
Prompt: 
Based on Worksheet  X.14, “Livestock and Poultry Meat Production in ASEAN, 2018–2021”.

What should be the columns and their classes (character, numeric, integer, etc.) in the tidy data frame?
How many rows should the tidy data frame have? Why?
Why is the current layout of sheet X.14 not tidy? List at least three specific reasons, identifying rows or columns that violate tidy-data principles.


Response:

**Tidy-data columns and classes**

| Column                            |            Class | Meaning                               |
| --------------------------------- | ---------------: | ------------------------------------- |
| `year`                            |          integer | 2018–2021                             |
| `animal_type`                     | character/factor | Beef and Buffalo Meat, Pig meat, etc. |
| `country`                         | character/factor | ASEAN member or `ASEAN` aggregate     |
| `production_thousand_metric_tons` |          numeric | meat production value                 |

**Rows:** `4 years × 5 meat/total categories × 11 country/ASEAN columns = 220 rows`.

That counts the actual data rows: Beef and Buffalo Meat, Pig meat, Mutton and Goat Meat, Poultry meat, and Total meat production. It excludes section-label rows like “Livestock production” and “Poultry production.”
If your instructor wants only non-aggregate meat types, exclude “Total meat production,” giving `4 × 4 × 11 = 176 rows`.

**Why sheet X.14 is not tidy**

1. **Years are stored as row headers, not a variable.** Rows 5, 13, 21, and 29 contain years in column A, instead of a proper `year` column.

2. **Countries are spread across columns.** Columns B–L are country/ASEAN names, so values are stored in multiple columns instead of one `country` column and one `production` column.

3. **Column A mixes different kinds of data.** It contains the header “Animal Type,” years, section labels, and meat types. One column should not mix variables.

4. **Section labels are embedded as data rows.** Rows 6, 14, 22, 30 say “Livestock production”; rows 10, 18, 26, 34 say “Poultry production.” These are headings, not observations.

5. **Metadata is inside the table area.** The title, unit note, source, and publication note appear in rows 2–3 and 38–39 rather than being separate metadata.


Prompt: How should I tidy and fix the sheet?

Response:
To tidy Worksheet X.14, you should convert it from a **cross-tab / presentation format** into a **long (tidy) format** where:

* each **row = one observation**
* each **column = one variable**
* each **cell = one value**

---

# Step-by-step tidying process

## 1. Remove non-data rows

Delete or ignore:

* title rows
* subtitle rows
* source notes
* unit notes
* blank rows

Examples:

* “Worksheet X.14”
* “Livestock and Poultry Meat Production in ASEAN…”
* “(thousand metric tons)”
* source/footer rows

These are metadata, not observations.

---

# 2. Remove grouping/header rows inside the table

Delete rows such as:

* `Livestock production`
* `Poultry production`

These are category labels, not data records.

---

# 3. Keep only actual observations

The real observations are rows like:

* Beef and Buffalo Meat
* Pig meat
* Mutton and Goat Meat
* Poultry meat
* Total meat production

Each of these should become values in one variable:

| animal_type           |
| --------------------- |
| Beef and Buffalo Meat |
| Pig meat              |
| Mutton and Goat Meat  |
| Poultry meat          |
| Total meat production |

---

# 4. Create a proper Year column

Currently, years appear as separate header rows.

Instead, repeat the year for every observation.

Example:

| year | animal_type           |
| ---- | --------------------- |
| 2018 | Beef and Buffalo Meat |
| 2018 | Pig meat              |
| 2019 | Beef and Buffalo Meat |

---

# 5. Pivot country columns into one column

Currently, countries are separate columns:

| Brunei | Cambodia | Indonesia | ... |

This violates tidy-data rules.

Convert them into:

| country           | production |
| ----------------- | ---------- |
| Brunei Darussalam | 12.4       |
| Cambodia          | 45.7       |
| Indonesia         | 510.2      |

This operation is called:

* **pivot longer** (R/tidyverse)
* **melt** (older R/Python)
* **unpivot** (Excel/Power Query)

---

# Final tidy structure

Your final dataset should look like this:

| year | animal_type           | country           | production_thousand_metric_tons |
| ---- | --------------------- | ----------------- | ------------------------------: |
| 2018 | Beef and Buffalo Meat | Brunei Darussalam |                             1.2 |
| 2018 | Beef and Buffalo Meat | Cambodia          |                            45.8 |
| 2018 | Pig meat              | Indonesia         |                           325.4 |
| 2019 | Poultry meat          | Thailand          |                          1650.7 |

---

# Why this is tidy

Now:

* each row = one country–animal type–year observation
* each column = one variable
* each cell = one value

This satisfies the three tidy-data principles from Hadley Wickham.

---

# Practical ways to tidy it

## In Excel (Power Query)

1. Select the table
2. Data → From Table/Range
3. Remove title/footer rows
4. Fill down Year values
5. Remove grouping rows
6. Select all country columns
7. Transform → **Unpivot Columns**
8. Rename columns

---

## In R (tidyverse)

Typical operations:

* `fill()`
* `filter()`
* `pivot_longer()`

---

## In Python (pandas)

Typical operations:

* `ffill()`
* `melt()`
* filtering rows

---

# Expected final size

If keeping:

* 4 years
* 5 meat categories
* 11 ASEAN/country columns

Then:

`4 × 5 × 11 = 220 rows`

with 4 columns:

* `year`
* `animal_type`
* `country`
* `production_thousand_metric_tons`


Prompt: Use R code and fix the worksheet into tidy format, treating country, animal type (beef and buffalo; pig; mutton and goat; poultry), year, and production in thousands of metric tons as variables.

Response:
Use this R code:

```r
library(readxl)
library(dplyr)
library(tidyr)
library(stringr)
library(writexl)

file <- "ASEAN-Statistical-Yearbook-2023.xlsx"

x14_raw <- read_excel(
  file,
  sheet = "X.14",
  col_names = FALSE
)

x14_tidy <- x14_raw %>%
  # keep only the actual table area
  slice(4:35) %>%
  # make first row the column names
  setNames(c(
    "animal_type",
    "ASEAN",
    "Brunei Darussalam",
    "Cambodia",
    "Indonesia",
    "Lao PDR",
    "Malaysia",
    "Myanmar",
    "Philippines",
    "Singapore",
    "Thailand",
    "Viet Nam"
  )) %>%
  # identify year rows
  mutate(
    year = if_else(
      str_detect(as.character(animal_type), "^20\\d{2}$"),
      as.integer(animal_type),
      NA_integer_
    )
  ) %>%
  fill(year) %>%
  # keep only animal-type rows, not headings
  filter(
    animal_type %in% c(
      "Beef and Buffalo Meat",
      "Pig meat",
      "Mutton and Goat Meat",
      "Poultry meat"
    )
  ) %>%
  # countries from columns into rows
  pivot_longer(
    cols = ASEAN:`Viet Nam`,
    names_to = "country",
    values_to = "production_thousand_metric_tons"
  ) %>%
  mutate(
    animal_type = recode(
      animal_type,
      "Beef and Buffalo Meat" = "beef and buffalo",
      "Pig meat" = "pig",
      "Mutton and Goat Meat" = "mutton and goat",
      "Poultry meat" = "poultry"
    ),
    production_thousand_metric_tons =
      as.numeric(production_thousand_metric_tons)
  ) %>%
  select(
    country,
    animal_type,
    year,
    production_thousand_metric_tons
  )

# check result
glimpse(x14_tidy)
nrow(x14_tidy)

# optional: save tidy version
write_xlsx(x14_tidy, "X14_tidy_livestock_poultry_meat.xlsx")
```

Expected rows:

```r
4 * 4 * 11
# 176
```

That is:

`4 years × 4 animal types × 11 country/ASEAN columns = 176 rows`.

