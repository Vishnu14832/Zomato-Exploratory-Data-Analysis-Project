# Zomato Data Analysis Project

Comprehensive exploratory data analysis (EDA) of a Zomato restaurant dataset using Python to examine restaurant categories, customer votes, ratings, pricing, and ordering modes.

---

## 1. Project Overview

This project explores a Zomato restaurant dataset (`zomato_data.csv`) using Python. The analysis focuses on restaurant categories, customer votes, ratings, online ordering, table booking, and approximate cost for two people. Pandas is used to prepare and summarize the data, while Matplotlib and Seaborn are used to visualize patterns.

---

## 2. Objectives

- Inspect the dataset structure and summary statistics.
- Prepare the rating and column names for analysis.
- Check missing values and duplicate records.
- Compare restaurant types by votes, count, average rating, and estimated cost.
- Explore ratings against votes and online-ordering availability.

---

## 3. Tools Used

- **Python**
- **Jupyter Notebook**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**

---

## 4. Dataset Overview

The dataset (`zomato_data.csv`) contains **148 rows** and **7 columns**, examined at the restaurant-record level:

| Field | Meaning |
| :--- | :--- |
| `Restaurant Name` | Restaurant name (145 unique restaurants) |
| `Online_Order` | Online order availability (`Yes` / `No`) |
| `Book_Table` | Table booking availability (`Yes` / `No`) |
| `Rate` | Rating in `x/5` format |
| `Votes` | Number of customer votes (range: 0 to 4,884) |
| `Approx_Cost(For Two People)` | Approximate cost for two people (range: 100 to 950) |
| `Listed_In(Type)` | Restaurant category (`Dining`, `Cafes`, `other`, `Buffet`) |

---

## 5. Data Cleaning

1. **Convert Ratings to Numeric Values:** Extracted the numeric score before `/5` in the `Rate` column and converted it from string to `float64` (e.g., `4.1/5` → `4.1`).
2. **Standardize Column Names:** Converted all column headers to lowercase (`df.columns.str.lower()`).
3. **Rename Cost Column:** Renamed `approx_cost(for two people)` to `approx_cost` for cleaner querying.
4. **Data Integrity Checks:** Verified `0` missing values across all 7 columns and `0` duplicated rows.

---

## 6. Exploratory Data Analysis (EDA) Questions

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. What type of restaurant do the majority of customers order from?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Which order mode — online or offline — gets better ratings?
10. Which restaurant types have more offline-ordering records?

---

## 7. Key Findings

1. **Most Common Category:** `Dining` restaurants account for **74.3%** of the dataset (**110** of **148** records), followed by `Cafes` (**23**), `other` (**8**), and `Buffet` (**7**).
2. **Highest Customer Votes by Category:** `Dining` received the highest total customer votes with **20,363** votes, followed by `other` (**9,367**), `Cafes` (**6,434**), and `Buffet` (**3,028**).
3. **Table Booking Availability:** Only **8** restaurants (**5.4%**) offer table booking, while **140** (**94.6%**) do not.
4. **Top 5 Most-Voted Records:**
   - **Empire Restaurant:** 4,884 votes
   - **Meghana Foods:** 4,401 votes
   - **Onesta:** 2,556 votes *(appears twice in the top five records)*
   - **Kabab Magic:** 1,720 votes
5. **Ratings vs. Votes:** Restaurant ratings and customer votes show a moderate positive correlation of approximately **0.49**, with higher-rated venues attracting substantially greater vote volumes.
6. **Average Rating by Category:** `other` has the highest mean rating (**3.91**), followed by `Buffet` (**3.84**), `Cafes` (**3.77**), and `Dining` (**3.57**).
7. **Rating Distribution:** Observed ratings range from **2.6** to **4.6**, with a mode of **3.8**, median of **3.7**, and overall mean of **3.63** (most restaurants fall between **3.5** and **4.2**).
8. **Average Cost for Two by Category:** `Buffet` has the highest average approximate cost for two people (**671.43**), followed by `other` (**668.75**), `Cafes` (**545.65**), and `Dining` (**357.27**).
9. **Online vs. Offline Ratings:** Restaurants offering online ordering average **3.86** (median **3.9**), compared to **3.49** (median **3.4**) for restaurants without online ordering.
10. **Offline Ordering by Category:** `Dining` has the highest number of records without online ordering (**77** `No` vs. **33** `Yes`), whereas `Cafes` (15 `Yes` vs. 8 `No`), `other` (6 `Yes` vs. 2 `No`), and `Buffet` (4 `Yes` vs. 3 `No`) have more online-ordering records.

---

## 8. Conclusion

The analysis shows that `Dining` is the largest restaurant category and receives the highest total customer votes, while `Buffet` has the highest average approximate cost for two people. The `other` category achieves the highest mean rating but contains relatively few records. Across the dataset, table booking is uncommon, and online-ordering availability is associated with higher customer ratings. These findings describe the **148** supplied records and should not be generalized to all Zomato restaurants.
