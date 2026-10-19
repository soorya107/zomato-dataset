# Zomato Bangalore Restaurants — Exploratory Data Analysis

A data cleaning and exploratory analysis of ~51,000 restaurant listings from Zomato
in Bangalore, India. Built to practice real-world data cleaning (not synthetic data)
and to answer concrete business questions about cuisine trends, pricing, ratings,
and restaurant behavior.

## Dataset

- **Source:** [Zomato Bangalore Restaurants](https://www.kaggle.com/datasets/himanshupoddar/zomato-bangalore-restaurants) (Kaggle)
- **Size:** 51,717 raw rows, 17 columns → 51,077 rows after cleaning
- **Columns used:** name, online_order, book_table, rate, votes, location, rest_type,
  dish_liked, cuisines, approx_cost (for two people), reviews_list, listed_in(type), listed_in(city)

## Data Cleaning

Real-world data rarely arrives analysis-ready. This dataset needed:

| Issue | Fix |
|---|---|
| `rate` stored as text (`"4.1/5"`), with `"NEW"` and missing values | Stripped `/5`, converted to float; `NEW`/missing → `None` (not faked) |
| `approx_cost` stored as text with commas (`"1,200"`) | Removed commas, converted to float |
| 72 exact duplicate rows | Dropped |
| `online_order` / `book_table` stored as Yes/No text | Converted to boolean |
| Irrelevant columns (`url`, `address`, `phone`, `menu_item`) | Dropped |
| Missing `location`, `rest_type`, `cuisines`, `approx_cost` (<1% of rows) | Dropped those rows |
| Missing `rate` (~19%) and `dish_liked` (~54%) | **Kept as missing** — rather than imputing a rating or dish for restaurants that genuinely don't have one |

## Key Findings

**1. Cuisine mix skews non-local.**
North Indian is the most commonly listed cuisine in Bangalore, followed by Chinese,
then South Indian — despite Bangalore being a South Indian city. This suggests
either broader demand for non-local food, or that South Indian eateries are
under-represented on the platform.

**2. Ratings skew positive overall.**
Most restaurants cluster between roughly 3.5 and 4.0 (mean ≈ 3.70, median = 3.70),
rather than spreading evenly across the 1–5 scale. Very few restaurants are rated
below 2.5.

**3. Online ordering correlates with slightly higher, more consistent ratings.**
Median rating: 3.8 (online order available) vs 3.7 (not available). The gap is
real but modest — online ordering does not guarantee a high rating.

**4. BTM, HSR, and Koramangala are the top restaurant hubs**, all neighboring
areas in South/Southeast Bangalore — likely reflecting dense residential and
young professional population in that corridor.

**5. Table booking is linked to meaningfully higher ratings.**
Median rating: 4.15 (table booking available) vs 3.7 (not available) — the
largest single gap found in this analysis. Restaurants offering table booking
tend to be sit-down, planned-dining establishments rather than casual/budget spots.

**6. Cost and rating are weakly-to-moderately positively related.**
Higher-cost restaurants trend toward higher ratings, but plenty of low-cost
restaurants are rated 4.5+ — price is not a reliable predictor on its own.

**7. Votes and rating are moderately correlated (r = 0.44).**
Low-vote restaurants show highly scattered ratings (2.0–4.9), but restaurants
with thousands of votes are almost always rated 3.5+. This likely reflects a
filtering effect: restaurants don't accumulate large vote counts unless enough
customers keep returning.


