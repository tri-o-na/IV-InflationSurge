# AI Interaction Log

**Chosen AI Tool:** ChatGPT

---

## Interaction 1

**Prompt**

How do you utilize skip when importing excel data in R.

**Response**

When importing Excel data into R, the `skip` argument tells R to ignore a specified number of rows at the top of the worksheet before reading the data.

Using the `readxl` package:

```r
library(readxl)

data <- read_excel("data.xlsx", skip = 2)
```

This skips the first 2 rows and starts reading from row 3.

**Example**

Suppose your Excel file looks like this:

| Row | Content |
|---|---|
| 1 | Company Report |
| 2 | Generated on 23/06/2026 |
| 3 | Name |
| 4 | Alice |
| 5 | Bob |

To ignore the title and date rows:

```r
library(readxl)

data <- read_excel("data.xlsx", skip = 2)
```

Output:

```
# A tibble: 2 × 3
  Name   Age Score
  <chr> <dbl> <dbl>
1 Alice    20    85
2 Bob      21    90
```

**Common Usage**

Skip 1 row:

```r
read_excel("data.xlsx", skip = 1)
```

Skip 5 rows:

```r
read_excel("data.xlsx", skip = 5)
```

Specify both sheet and rows to skip:

```r
read_excel("data.xlsx",
           sheet = "Sales",
           skip = 3)
```

**Why use skip?**
- Remove report titles
- Remove notes or metadata above the table
- Start reading from the actual header row
- Clean messy Excel files before analysis

For example, in your data visualization lab, if the first few rows contain descriptions rather than column names, you would use `skip` so that R treats the correct row as the header.

---

## Interaction 2

**Prompt**

what is this git error PS C:\Users\heyzi\Desktop\Y2T3\CSC3107\Lab\Week 4\Information_Visualisation> git pull origin
Updating 37a2890..d3abbe5
error: Your local changes to the following files would be overwritten by merge:
team-SpringGreen-preston-curve-lab/team-SpringGreen-preston-curve-lab.qmd
Please commit your changes or stash them before you merge.
Aborting

**Response**

This error means Git found changes in your local file that would be overwritten by the incoming changes from the remote repository, so it stopped the pull to prevent data loss.

Your file with uncommitted changes is:

```
team-SpringGreen-preston-curve-lab/team-SpringGreen-preston-curve-lab.qmd
```

**Option 1: Commit your changes (recommended if you want to keep them)**

Check what changed:

```bash
git status
git diff
```

Commit the changes:

```bash
git add .
git commit -m "Update Week 4 lab"
git pull origin
```

If there are conflicts after pulling, Git will ask you to resolve them.

**Option 2: Stash your changes temporarily**

If you're not ready to commit:

```bash
git stash
git pull origin
git stash pop
```

This:
- Saves your local changes temporarily.
- Pulls the latest version from GitHub.
- Reapplies your changes on top.

**Option 3: Discard your local changes**

⚠️ Only do this if you don't need your edits.

```bash
git restore team-SpringGreen-preston-curve-lab/team-SpringGreen-preston-curve-lab.qmd
git pull origin
```

Or discard everything:

```bash
git reset --hard HEAD
git pull origin
```

**For your lab assignment**

Since you're working on a `.qmd` file for Information Visualisation, I would first run:

```bash
git diff
```

to see exactly what changes you've made. If those are your lab answers, commit or stash them rather than discarding them.

Also, you can check your current state with:

```bash
git status
```

Paste the output of `git status` here and I can tell you the safest next command to run.

---

## Interaction 3

**Prompt**

when do we use full join and when do we use inner join

**Response**

Use `inner_join()` when you only want rows that exist in both tables.

Use `full_join()` when you want all rows from both tables, even if there is no match.

**Example**

*Table A*

| ID | Name |
|---|---|
| 1 | Alice |
| 2 | Bob |
| 3 | Charlie |

*Table B*

| ID | Score |
|---|---|
| 2 | 85 |
| 3 | 90 |
| 4 | 95 |

**inner_join()**

```r
inner_join(A, B, by = "ID")
```

Result:

| ID | Name | Score |
|---|---|---|
| 2 | Bob | 85 |
| 3 | Charlie | 90 |

Only IDs that appear in both tables are kept.

Use when:
- You only want complete matches.
- You are combining related datasets where unmatched records are not useful.
- Example: keeping only survey respondents who completed both Part A and Part B.

**full_join()**

```r
full_join(A, B, by = "ID")
```

Result:

| ID | Name | Score |
|---|---|---|
| 1 | Alice | NA |
| 2 | Bob | 85 |
| 3 | Charlie | 90 |
| 4 | NA | 95 |

All rows from both tables are kept. Missing values become `NA`.

Use when:
- You don't want to lose any data.
- You want to identify unmatched records.
- You are merging datasets from different sources and need to see everything.

**Quick Memory Trick**

| Join | Keeps |
|---|---|
| `inner_join()` | Only matches in both tables |
| `left_join()` | Everything from left table |
| `right_join()` | Everything from right table |
| `full_join()` | Everything from both tables |

**Visual**

```
A = {1,2,3}
B = {2,3,4}

inner_join -> {2,3}

full_join  -> {1,2,3,4}
```

For your Information Visualisation labs, a common pattern is:
- Use `inner_join()` when you need observations that have data in all datasets.
- Use `full_join()` when combining datasets and you want to inspect which observations are missing from either source before deciding how to handle them.

---
## Interaction 4
 
**Prompt**
 
how to correctly use Outer Join combined with a NULL filter
 
**Response**
 
An OUTER JOIN combined with a NULL filter is commonly used to find records that exist in one table but not the other.
 
**Example Tables**
 
*Customers*
 
| customer_id | name |
|---|---|
| 1 | Alice |
| 2 | Bob |
| 3 | Charlie |
 
*Orders*
 
| order_id | customer_id |
|---|---|
| 101 | 1 |
| 102 | 2 |
 
**Find Customers Without Orders**
 
Using a LEFT OUTER JOIN:
 
```sql
SELECT c.customer_id, c.name
FROM Customers c
LEFT OUTER JOIN Orders o
    ON c.customer_id = o.customer_id
WHERE o.customer_id IS NULL;
```
 
Result:
 
| customer_id | name |
|---|---|
| 3 | Charlie |
 
The LEFT OUTER JOIN keeps all customers. For customers without a matching order, the columns from Orders become NULL. The `WHERE o.customer_id IS NULL` filter then selects only those unmatched rows.
 
**Find Records Missing From Either Table**
 
Using a FULL OUTER JOIN:
 
```sql
SELECT *
FROM Customers c
FULL OUTER JOIN Orders o
    ON c.customer_id = o.customer_id
WHERE c.customer_id IS NULL
   OR o.customer_id IS NULL;
```
 
This returns rows that exist in only one of the tables.
 
**Why This Works**
 
An OUTER JOIN preserves unmatched rows by filling the missing side with NULL values.
 
Matched row:
- Customer 1 ↔ Order 101
Unmatched customer:
- Customer 3 ↔ NULL
Unmatched order:
- NULL ↔ Order XYZ
Filtering on `IS NULL` lets you isolate those unmatched records.
 
**Relation to anti_join() in R**
 
The SQL pattern:
 
```sql
LEFT OUTER JOIN ...
WHERE right_table.id IS NULL
```
 
is conceptually equivalent to:
 
```r
anti_join(customers, orders, by = "customer_id")
```
 
Both are used to find records in the first dataset that have no matching record in the second dataset.

--
## Interaction 5

**Prompt**

what about anti join?

**Response**

`anti_join()` is used when you want to find rows in one table that do not have a matching row in another table.

**Example**

*Table A*

| ID | Name |
|---|---|
| 1 | Alice |
| 2 | Bob |
| 3 | Charlie |

*Table B*

| ID |
|---|
| 2 |
| 3 |

```r
anti_join(A, B, by = "ID")
```

Result:

| ID | Name |
|---|---|
| 1 | Alice |

ID 1 is in A but not in B, so it is returned.

**How it differs from inner_join()**

```r
inner_join(A, B, by = "ID")
```

Returns the matches:

| ID | Name |
|---|---|
| 2 | Bob |
| 3 | Charlie |

```r
anti_join(A, B, by = "ID")
```

Returns the non-matches:

| ID | Name |
|---|---|
| 1 | Alice |

Think of it as:
- `inner_join` = "Show me what matches"
- `anti_join` = "Show me what doesn't match"

**Common Uses**

1. **Find missing records**

Suppose you have:
- `students` = all enrolled students
- `submissions` = students who submitted an assignment

```r
anti_join(students, submissions, by = "student_id")
```

Returns students who did not submit.

2. **Check data quality**

```r
anti_join(sales, products, by = "product_id")
```

Find sales records whose product IDs don't exist in the product table.

3. **Compare datasets**

```r
anti_join(new_data, old_data, by = "id")
```

Find records that are new in `new_data`.

**Related Join: semi_join()**

`semi_join()` returns rows from the first table that do have a match in the second table, but it only keeps columns from the first table.

```r
semi_join(A, B, by = "ID")
```

Result:

| ID | Name |
|---|---|
| 2 | Bob |
| 3 | Charlie |

A useful memory aid:

| Join | Meaning |
|---|---|
| `inner_join()` | Keep matching rows and combine columns |
| `left_join()` | Keep all rows from left table |
| `full_join()` | Keep all rows from both tables |
| `semi_join()` | Keep rows that have a match |
| `anti_join()` | Keep rows that do not have a match |

For lab assignments, `anti_join()` is often used to investigate why observations disappear after an `inner_join()` or to identify missing data between datasets.

---

## Interaction 6

**Prompt**

How does slice max and min?

**Response**

`slice_max()` and `slice_min()` are dplyr functions used to return rows with the highest or lowest values in a column.

**slice_max()**

Returns rows with the largest values.

```r
library(dplyr)

students %>%
  slice_max(score, n = 3)
```

This returns the top 3 students with the highest scores.

**Example**

| Name | Score |
|---|---|
| Alice | 85 |
| Bob | 92 |
| Charlie | 78 |
| David | 95 |

```r
students %>%
  slice_max(score, n = 2)
```

Result:

| Name | Score |
|---|---|
| David | 95 |
| Bob | 92 |

**slice_min()**

Returns rows with the smallest values.

```r
students %>%
  slice_min(score, n = 2)
```

Result:

| Name | Score |
|---|---|
| Charlie | 78 |
| Alice | 85 |

**Grouped Data**

Very commonly used with `group_by()`.

Suppose you have sales by country:

```r
sales %>%
  group_by(country) %>%
  slice_max(revenue, n = 1)
```

This returns the highest revenue record for each country.

Example:

| Country | Product | Revenue |
|---|---|---|
| SG | A | 100 |
| SG | B | 150 |
| MY | A | 120 |
| MY | B | 200 |

Result:

| Country | Product | Revenue |
|---|---|---|
| SG | B | 150 |
| MY | B | 200 |

**Handling Ties**

By default, ties are included.

```r
students %>%
  slice_max(score, n = 1)
```

If two students both scored 95, you may get 2 rows.

To force exactly n rows:

```r
students %>%
  slice_max(score, n = 1, with_ties = FALSE)
```

**Comparison with arrange()**

These are equivalent:

```r
students %>%
  slice_max(score, n = 3)
```

```r
students %>%
  arrange(desc(score)) %>%
  head(3)
```

But `slice_max()` is shorter and clearer.

**Common Lab Uses**

Highest value:

```r
data %>%
  slice_max(population, n = 5)
```

Lowest value:

```r
data %>%
  slice_min(production, n = 5)
```

Highest value within groups:

```r
data %>%
  group_by(country) %>%
  slice_max(production, n = 1)
```

A good memory aid:
- `slice_max()` = Top N
- `slice_min()` = Bottom N
- `n = 1` = single highest/lowest row
- `group_by()` + `slice_max()` = highest row per group

---

## Interaction 7

**Prompt**

is it correct to use with_ties = false when i want to strictly return the n rows based on the original data order

**Response**

Not exactly.

`with_ties = FALSE` means:

"If there are ties at the cutoff point, return exactly n rows."

It does not mean "use the original data order."

**Example**

```r
df <- tibble(
  name = c("A", "B", "C", "D"),
  score = c(100, 90, 90, 80)
)
```

```r
df %>%
  slice_max(score, n = 2)
```

Returns:

| name | score |
|---|---|
| A | 100 |
| B | 90 |
| C | 90 |

You asked for 2 rows, but because B and C are tied for the second-highest score, you get 3 rows.

```r
df %>%
  slice_max(score, n = 2, with_ties = FALSE)
```

Returns exactly 2 rows:

| name | score |
|---|---|
| A | 100 |
| B | 90 |

In this case B is chosen because it appears before C in the data.

**Does it use original row order?**

When ties occur, `slice_max()` and `slice_min()` use the existing row order as a tiebreaker. So among tied values, earlier rows are preferred when `with_ties = FALSE`.

For example:

```r
df <- tibble(
  name = c("C", "B", "A"),
  score = c(90, 90, 100)
)

df %>%
  slice_max(score, n = 2, with_ties = FALSE)
```

Returns:

| name | score |
|---|---|
| A | 100 |
| C | 90 |

C is chosen over B because C appears first among the tied rows.

**For your lab**

If your goal is:

"Return exactly the top N rows ranked by a variable, and if there's a tie, keep the one that appeared first in the original dataset."

then yes, using:

```r
slice_max(variable, n = N, with_ties = FALSE)
```

is the correct approach.

If your goal is:

"Ignore the ranking variable and simply return the first N rows in the dataset,"

then use:

```r
slice_head(n = N)
```

instead.

---

## Interaction 8

**Prompt**

for geom point text how do i utilize max_overlap

**Response**

`max.overlaps` is typically used with `geom_text()` or `geom_text_repel()` (from the `ggrepel` package), not with `geom_point()` itself.

**Using geom_text()**

```r
ggplot(df, aes(x, y, label = name)) +
  geom_point() +
  geom_text(check_overlap = TRUE)
```

Here, `check_overlap = TRUE` simply removes overlapping labels, but you don't get control over how many.

**Using geom_text_repel()**

Install and load `ggrepel`:

```r
library(ggrepel)
```

Example:

```r
ggplot(df, aes(x, y, label = name)) +
  geom_point() +
  geom_text_repel(max.overlaps = 20)
```

**What does max.overlaps do?**

It controls how many overlaps a label is allowed to have before it is omitted.

For example:

```r
geom_text_repel(max.overlaps = 10)
```

- If a label would overlap more than 10 other labels/points, it may be discarded.
- Helps prevent extremely cluttered plots.

To force all labels to be displayed:

```r
geom_text_repel(max.overlaps = Inf)
```

This is commonly used in data visualisation labs when you want every point labelled.

**Common Pattern: Label Only Important Points**

Instead of labelling everything:

```r
top5 <- df %>%
  slice_max(value, n = 5)

ggplot(df, aes(x, y)) +
  geom_point() +
  geom_text_repel(
    data = top5,
    aes(label = name)
  )
```

This usually produces a much cleaner chart than setting `max.overlaps = Inf`.

**Summary**

| Function | Argument | Purpose |
|---|---|---|
| `geom_text()` | `check_overlap = TRUE` | Remove overlapping labels |
| `geom_text_repel()` | `max.overlaps = n` | Limit how many overlaps are tolerated |
| `geom_text_repel()` | `max.overlaps = Inf` | Show all labels, even in crowded plots |

For most SIT Information Visualisation assignments, `geom_text_repel()` is preferred over `geom_text()` because it automatically moves labels to reduce overlap rather than simply hiding them.

---

## Interaction 9

**Prompt**

LOESS curve

**Response**

A LOESS curve (Locally Estimated Scatterplot Smoothing) is a smooth trend line fitted through a scatterplot without assuming a straight-line relationship.

Instead of fitting one global equation like linear regression, LOESS:
1. Looks at a small neighborhood of points.
2. Fits a local regression.
3. Moves to the next neighborhood.
4. Connects the local fits into a smooth curve.

This makes it useful for revealing non-linear trends.

**In ggplot2**

```r
ggplot(df, aes(x, y)) +
  geom_point() +
  geom_smooth(method = "loess")
```

**Example**

```r
ggplot(mpg, aes(displ, hwy)) +
  geom_point() +
  geom_smooth(method = "loess")
```

The points show the data, while the LOESS curve shows the overall relationship between engine displacement (`displ`) and highway mileage (`hwy`).

**What does the shaded area mean?**

By default:

```r
geom_smooth(method = "loess")
```

includes a 95% confidence interval.

To remove it:

```r
geom_smooth(
  method = "loess",
  se = FALSE
)
```

**Controlling Smoothness with span**

```r
geom_smooth(
  method = "loess",
  span = 0.5
)
```

- Smaller span → follows the data more closely (wigglier curve).
- Larger span → smoother curve.

Examples:

```r
geom_smooth(method = "loess", span = 0.3)
```

Very sensitive to local changes.

```r
geom_smooth(method = "loess", span = 1)
```

Much smoother overall trend.

**When should you use LOESS?**

✅ Exploring relationships between two continuous variables.

✅ Checking whether a relationship is linear.

✅ Showing trends in scatterplots.

Example lab interpretation:

"The LOESS curve suggests highway mileage decreases as engine displacement increases, although the relationship is not perfectly linear."

**LOESS vs Linear Regression**

```r
geom_smooth(method = "lm")
```

- Fits a straight line.
- Assumes a linear relationship.

```r
geom_smooth(method = "loess")
```

- Fits a flexible curve.
- Captures non-linear patterns.

For many SIT Information Visualisation labs, LOESS is preferred during exploratory analysis because it lets the data reveal the trend rather than imposing a straight-line assumption.

---

## Interaction 10

**Prompt**

what does overide.aes does?

**Response**

`override.aes` is used inside `guide_legend()` to change how items appear in the legend without changing how they appear in the actual plot.

**Basic Syntax**

```r
guides(
  color = guide_legend(
    override.aes = list(...)
  )
)
```

**Common Example: Make Legend Points Bigger**

Suppose your plot points are very small:

```r
ggplot(mpg, aes(displ, hwy, color = class)) +
  geom_point(size = 1)
```

The legend points will also be tiny.

To make only the legend points larger:

```r
ggplot(mpg, aes(displ, hwy, color = class)) +
  geom_point(size = 1) +
  guides(
    color = guide_legend(
      override.aes = list(size = 4)
    )
  )
```

- Plot points remain size 1.
- Legend points become size 4.

**Remove Transparency in Legend**

```r
ggplot(mpg, aes(displ, hwy, color = class)) +
  geom_point(alpha = 0.2) +
  guides(
    color = guide_legend(
      override.aes = list(alpha = 1)
    )
  )
```

Result:
- Plot points stay transparent.
- Legend points become fully visible.

**Remove Line from Legend**

Suppose you have:

```r
ggplot(df, aes(x, y, color = group)) +
  geom_line() +
  geom_point()
```

You only want points in the legend:

```r
guides(
  color = guide_legend(
    override.aes = list(
      linetype = 0
    )
  )
)
```

**Show Larger Shapes in Legend**

```r
guides(
  shape = guide_legend(
    override.aes = list(size = 6)
  )
)
```

**Why Use It?**

Sometimes the aesthetics that look good on the plot make the legend hard to read:
- Small points
- Very transparent points
- Thick lines
- Multiple geoms sharing a legend

`override.aes` lets you make the legend clearer without affecting the plot itself.

**Common Lab Example**

```r
ggplot(data, aes(x, y, color = category)) +
  geom_point(alpha = 0.3, size = 1) +
  guides(
    color = guide_legend(
      override.aes = list(
        alpha = 1,
        size = 4
      )
    )
  )
```

Interpretation:

The scatterplot uses small transparent points to reduce overplotting, while the legend uses larger opaque points to improve readability.

That's one of the most common uses of `override.aes` in data visualisation assignments.