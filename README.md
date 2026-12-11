# Zomato Restaurant Listings: Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![pandas](https://img.shields.io/badge/pandas-data%20analysis-150458)
![Status](https://img.shields.io/badge/status-complete-brightgreen)

An exploratory data analysis (EDA) of **148 Zomato restaurant listings**, built in Python. The project cleans the raw data, answers **10 business questions** about ratings, popularity, pricing and ordering behaviour, and turns the results into findings and recommendations.

A client-style PDF report is included: [Zomato_EDA_REPORT.pdf](Zomato_EDA_REPORT.pdf)

---

## Table of contents

- [Project objective](#project-objective)
- [Dataset](#dataset)
- [Tools and libraries](#tools-and-libraries)
- [Workflow](#workflow)
- [Business questions answered](#business-questions-answered)
- [Key findings](#key-findings)
- [Recommendations](#recommendations)
- [Limitations](#limitations)
- [How to run this project](#how-to-run-this-project)
- [Repository structure](#repository-structure)
- [Next steps](#next-steps)
- [Author](#author)

---

## Project objective

Understand what drives **popularity and customer satisfaction** among restaurants listed on Zomato, and identify where the clearest opportunities lie for restaurants and for the platform.

## Dataset

One row per restaurant, 148 rows and 7 columns. No missing values.

| Column | Description |
|---|---|
| `Restaurant Name` | Name of the restaurant |
| `Online_Order` | Whether online ordering is available (Yes / No) |
| `Book_Table` | Whether table booking is available (Yes / No) |
| `Rate` | Customer rating, stored as text such as `4.1/5` (converted to a number during cleaning) |
| `Votes` | Number of customer votes received |
| `Approx_Cost(For Two People)` | Estimated cost of a meal for two |
| `Listed_In(Type)` | Restaurant type: Dining, Cafes, Buffet or Other |

## Tools and libraries

| Tool | Used for |
|---|---|
| **Python 3** (Jupyter Notebook) | Analysis environment |
| **pandas** | Loading, cleaning, `groupby`, `nlargest`, pivot tables |
| **Matplotlib** | Pie chart, bar charts, scatter plot, histogram |
| **Seaborn** | Count plot, box plot, heatmap |

## Workflow

1. **Import and inspect:** load the CSV, check shape, data types, summary statistics and sample rows.
2. **Clean and standardise:** convert ratings like `4.1/5` to `4.1`, lower-case column names, rename `approx_cost(for two people)` to `approx_cost`.
3. **Validate:** check for missing values and duplicates.
4. **Explore:** answer ten business questions with grouping, counting, ranking and pivot tables.
5. **Visualise:** build charts to make patterns easy to see.
6. **Conclude:** summarise findings and recommendations.

## Business questions answered

| # | Question | Method |
|---|---|---|
| 1 | How many votes has each restaurant type received? | `groupby` + `sum` |
| 2 | How many restaurants offer table booking? | `value_counts` + pie chart |
| 3 | Which five restaurants have the most votes? | `nlargest` + bar chart |
| 4 | What is the relationship between ratings and votes? | Scatter plot |
| 5 | What is the average rating for each restaurant type? | `groupby` + `mean` |
| 6 | Which restaurant type is the most common? | `groupby` + count plot |
| 7 | What ratings do restaurants most commonly receive? | Histogram |
| 8 | Which type has the highest average cost for two? | `groupby` + `mean`, sorted |
| 9 | Do online-order restaurants get better ratings? | Box plot |
| 10 | Which restaurant types have more offline-only restaurants? | Pivot table + heatmap |

## Key findings

- **Dining dominates.** It makes up 74% of listings (110 of 148) and attracts about 52% of all 39,192 votes. Smaller segments (Cafes, Buffet, Other) earn more votes per restaurant.
- **Online ordering goes with higher ratings.** Restaurants that accept online orders have a median rating of roughly 3.9 against roughly 3.4 for those that do not.
- **Popularity follows quality.** Restaurants with more than 1,500 votes all have ratings between 4.1 and 4.6. Below a rating of about 3.5, no restaurant has more than roughly 500 votes.
- **Table booking is rare.** Only 8 of 148 restaurants (5.4%) offer it, even though most listings are Dining venues.
- **Ordering habits differ by type.** Dining is mostly offline (77 of 110), while Cafes (15 of 23) and Other (6 of 8) lean online.
- **Buffet is the premium segment**, with the highest average cost for two (about Rs. 671).
- **Dining has the lowest average rating** (3.57), compared with Cafes (3.77), Buffet (3.84) and Other (3.91).

### Selected charts

| | |
|---|---|
| ![Votes by type](images/votes_by_type.png) | ![Average rating by type](images/avg_rating_by_type.png) |
| ![Rating vs votes](images/rating_vs_votes.png) | ![Rating by online order](images/rating_by_online_order.png) |
| ![Online vs offline by type](images/online_vs_offline_by_type.png) | ![Table booking share](images/table_booking_share.png) |

## Recommendations

1. **Encourage online ordering** among offline-only Dining restaurants. Online restaurants have a higher median rating, and 77 of 110 Dining venues are offline only.
2. **Promote table booking** to Dining restaurants. Only 5.4% offer it despite Dining being 74% of listings.
3. **Focus on rating quality** to grow visibility. Very high vote counts appear only at ratings of 4.0 and above.
4. **Develop Cafe and Buffet partnerships further.** They earn more votes per restaurant, and Buffet has the highest cost for two.

## Limitations

- **Small sample.** 148 restaurants from a single snapshot in time, so findings describe this dataset only.
- **Small groups.** Buffet (7) and Other (8) have too few restaurants for firm conclusions.
- **Repeated names.** There are 145 unique names across 148 rows (for example, Onesta appears twice with identical votes). Duplicates should be removed and the vote ranking re-run.
- **Correlation, not causation.** Online ordering and higher ratings occur together, but the data cannot show that one causes the other. Restaurant type, price and location may also play a role.
- **Votes are a proxy.** The data contains votes, not order volumes.

## How to run this project

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. **Install the requirements**
   ```bash
   pip install pandas matplotlib seaborn jupyter
   ```
3. **Launch Jupyter**
   ```bash
   jupyter notebook ZOMATO_EDA_PROJECT.ipynb
   ```
4. **Update the data path.** The notebook reads the CSV from a local Windows path. Change it to the relative path, for example:
   ```python
   df = pd.read_csv("zomato_data.csv")
   ```
5. Run all cells from top to bottom.

## Repository structure

```
.
├── ZOMATO_EDA_PROJECT.ipynb   # Full analysis: cleaning, EDA and charts
├── zomato_data.csv            # Dataset
├── Zomato_EDA_REPORT.pdf      # Client-style report of process, findings and conclusions
└── README.md
```

## Next steps

- Remove repeated restaurants and re-run the vote ranking.
- Compute the correlation coefficient between rating and votes.
- Test whether the online-ordering rating gap holds after controlling for restaurant type and price band.
- Add location, cuisine and review-text data for deeper segmentation.

## Author

**Adepu Roshan**
Hyderabad, India

- LinkedIn: www.linkedin.com/in/roshanadepu
- Email: roshanadeapu@gmail.com

If you found this project useful, feel free to star the repository.
