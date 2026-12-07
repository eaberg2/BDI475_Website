# Agent log

Add a dated entry each time you work with your AI coding agent, with the newest entry at the bottom. Each entry records what you asked the agent, what it produced, and what you checked or changed. Paste your key prompts in exactly as you typed them. Include at least one time the agent got something wrong, and how you caught it.

Copy this outline for each entry:

```markdown
## YYYY-MM-DD: What you worked on

- **Asked:** "Paste your prompt here."
- **Agent produced:** What it made or changed.
- **Checked or changed:** How you checked it, and what you fixed.
```

## 2026-11-09: Median sale prices by city

- **Asked:** "Read AGENTS.md and docs/data_description_sheet.md first. Then replace the placeholder index.html with a page that shows the median sale price for each city, computed from data/college_town_home_sales.csv. Leave out sales under $10,000 and state that rule on the page."
- **Agent produced:** Replaced the placeholder with a GitHub Pages-compatible HTML page that loads the CSV, filters out sales below $10,000, computes medians by city, and displays the results in a table.
- **Checked or changed:** Verified the computed city medians independently from the CSV with Python and documented the filtering rule on the page.

## 2026-12-01: Graded Questions and full-data mean gap

- **Asked:** "okay great. move the graded questions section to the bottom of the page.

Next, solve the second question. use the entire data set. Using all rows (no price rule), which city's mean sale price is furthest above its median, as a percent of the median? Show the mean and median of every city, and explain in one or two sentences what causes the largest gap. Compute the gap as (mean minus median) divided by the median. Represent your findings with a vertical bar chart"
- **Agent produced:** Kept the Graded Questions section at the end of the page and added an all-rows mean/median comparison table and descending vertical chart of percentage gaps.
- **Checked or changed:** Independently computed means, medians, and gaps from all 35,442 CSV rows; confirmed Athens has the largest gap (32.8%) and that its upper tail includes four sales above $5 million, with a maximum of $81.51 million. Question 1 retains its separate $1,000 price rule.

## 2026-12-01: Apply analysis scope rules

- **Asked:** "Great! I will now define a set of rules.
{
Price scope: analyze sales with a sale_price from $10,000 to $5,000,000, inclusive. This is a scope rule, not a claim that every other price is wrong. It removes clear errors, such as a $0 sale, along with a small number of very high sales, some of which are real luxury homes. In the questions below, a "valid price" means a price in this range. Questions 2 and 3 tell you when to use all rows instead.
Campus area means the university column (11 values). City means city and state together, for example "Champaign, IL" (18 values).
Days on market is contract_date minus list_date, in days. Use only rows that have both dates. A blank date is not zero.
Year and month come from sale_date.
Use the median unless a question asks for the mean.
Rounding is up to you. Whole dollars make sense for prices, and any number of decimals is accepted for every answer, as long as it matches the answer key when both are rounded the same way: whole dollars for prices and one decimal for everything else.
Never remove rows because two sales share a street address. listing_id is the key.
When two or more cities or campus areas tie, report all of them.
} Ensure these have been followed for the previous two questions. They will be necessary for questions 1-6"
- **Agent produced:** Updated Question 1 to use the inclusive $10,000–$5,000,000 price range and both questions to group by city and state; Question 2 continues to use every row. Both answers now report ties.
- **Checked or changed:** Recomputed Question 1 over 35,371 in-range sales and Question 2 over all 35,442 rows. Confirmed Davis, CA remains the highest Question 1 median ($889,000) and Athens, GA remains the largest Question 2 gap (32.8%).

## 2026-12-01: Compare mean-price rankings

- **Asked:** "Nice. The next thing to add is question 3: Rank the cities by mean sale price twice: once using all rows, and once using only sales with a sale_price from $10,000 to $5,000,000, inclusive. Which cities change rank, and by how many positions? Rank 1 is the highest mean. Sort in descending order. Use the full data set and the provided rules"
- **Agent produced:** Added two descending mean-price rankings and a rank-change table, grouped by city and state. Ties share a rank, and positive rank shifts mean a city moves up in the valid-price ranking.
- **Checked or changed:** Recomputed both rankings from all 35,442 rows and 35,371 in-range rows. Athens, GA moves from rank 9 to 11; Madison, WI from 10 to 9; and State College, PA from 11 to 10.

## 2026-12-01: Compare campus-area median prices

- **Asked:** "Now, label the next prompt as question 4. Answer the following: For each campus area, what was the percent change in median sale price from 2024 to 2025? Which campus area had the largest increase, and which campus areas had a decrease? Represent these in a chart you choose."
- **Agent produced:** Added Question 4 with 2024 and 2025 median sale prices and percent changes for each campus area, plus a diverging bar chart and answers for the largest increase and decreases.
- **Checked or changed:** Recomputed from 23,910 sales with valid prices and 2024/2025 sale dates. Confirmed University of Illinois Urbana-Champaign had the largest increase (+7.6%); University of California, Davis (-1.7%) and the University of North Carolina at Chapel Hill (-4.6%) decreased.

## 2026-12-01: Compare days on market by campus

- **Asked:** "now, calculate question 5. Label it as question 5. For each campus area, what is the median days on market? Which campus area is the slowest (highest median), and which is the fastest (lowest median)? Represent this in a bar chart."
- **Agent produced:** Added Question 5 with a descending bar chart and a table of median days on market and qualifying sale counts for all campus areas. The calculation uses contract_date minus list_date and excludes rows missing either date.
- **Checked or changed:** Recomputed from 28,028 valid-price sales with both dates. Confirmed University of Georgia is slowest (27 days); University of Illinois Urbana-Champaign, University of Michigan, University of Virginia, and University of Wisconsin-Madison tie as fastest (7 days).

## 2026-12-01: Compare campus-area property tax burden

- **Asked:** "Now answer question 6. For each campus area, find the total annual property tax as a percent of the total sale price. Add up tax_annual_amount and add up sale_price for the campus area, then divide the first sum by the second. Use rows with a valid price and a tax_annual_amount greater than 0 and less than 10% of the sale price. A few tax amounts are obvious errors (one is $1,000,000,000), and a single one would distort a sum. Which campus area has the highest tax burden, and which has the lowest? Use the full data set and the rules."
- **Agent produced:** Added Question 6 with qualifying sale counts, aggregate annual-tax and sale-price totals, burden percentages, and a descending bar chart for each campus area.
- **Checked or changed:** Recomputed the aggregates from 34,683 qualifying rows across all 11 campus areas. Confirmed University of Illinois Urbana-Champaign has the highest burden (1.9%) and Purdue University the lowest (0.6%).

## 2026-12-06: Add interactive Questions 7 and 8

- **Asked:** "generate answers to Q7 and Q8 now, including both a draggable range slider and number inputs for the minimum and maximum, so a visitor can set the range roughly by dragging or exactly by typing. The slider and the inputs stay in sync. Q7. For a selected number of bedrooms (exactly that number), which city has the lowest median sale price? Show every city's median sale price and number of sales for that bedroom count. Q8. For a selected price range, which city has the shortest median days on market? Show every city's median days on market and the number of sales used."
- **Agent produced:** Added Question 7 bedroom selection with a city-by-city median-price chart and Question 8 minimum/maximum number inputs paired with draggable minimum and maximum sliders, a city-by-city median-days chart, and written answers that update with their controls. Both questions use valid prices, and Q8 caps the range at $5,000,000.
- **Checked or changed:** Verified both charts show all 18 cities, controls update their answers and charts, and typing above the cap is clamped. Independently checked the default three-bedroom result (Champaign, IL; $215,000) and default Q8 shortest median (7 days, tied across five cities) against the CSV.

## 2026-12-06: Add interactive Questions 9 and 10

- **Asked:** "Continue to add to the bottom of the website with questions 9 and 10. Ensure both recite the question, provide a chart, and then write out an answer with an explanation.

Q9. For a selected city and year, how many sales were recorded in each month, January to December? Use all rows with a sale date. Identify the month with the most sales. This should include an interactive map that has two filters, a city and a year. It should only use the cities and years listed in the dataset.
Q10. For a selected campus area, maximum budget, and minimum number of bedrooms, what is the median distance to campus (miles_to_campus), and how many sales meet the conditions? Allow visitors to enter any number. Ranges and limits include their end values. This question should also use a dropdown menu to select options. Make the chart unique (not a column or bar chart)"
- **Agent produced:** Added both questions with CSV-derived city, year, and campus filters. Q9 displays monthly counts and peak-month explanations alongside a clickable SVG map; Q10 applies inclusive budget and bedroom thresholds and presents the distance distribution as a violin plot with its median and qualifying-sale count.
- **Checked or changed:** Compared the Q9 monthly chart for Madison, WI in 2024 and the Q10 median and count for Purdue with a $300,000 budget and at least 3 bedrooms against the CSV in the browser. Confirmed the map markers respond to selection and zero-match Q10 criteria display correctly. An initial Leaflet CDN dependency failed to resolve in the browser, so it was replaced with the self-contained SVG map; the final page loaded without console errors.

## 2026-12-07: Add Insights section

- **Asked:**
  > Add a new section to the bottom of the website. Title it "Insights". Answer two questions. Each should be 150-300 words.
  >
  > 1. Explain how you handled the price problem and how it changed your analysis results, if it did. Show the effect with numbers, for example a median, a mean, or a ranking before and after your rule, and include at least one chart or table. Recall the issue: some prices are impossible. 40 sales are under $10,000, four are under $1,000 including one at $0, and 31 are over $5,000,000, up to $81,510,000.
  >
  > 2. Discuss how using a coding agent to perform the analysis was different from performing the analysis yourself with pandas or SQL in a Jupyter notebook, and which method you prefer. Use specific examples from this project, such as a step that went faster, a mistake the agent made and how you caught it, or something that would have been harder in a notebook. Write this as a college student who wants to maximize his time.
- **Agent produced:** Added two first-person Insights responses and an accessible table comparing all-row and in-scope sale-price statistics.
- **Checked or changed:** Recomputed all-row and in-scope counts, means, and medians directly from the CSV. Confirmed the map dependency example against the existing project log.
