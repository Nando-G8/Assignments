# Safety Stock Analysis for Make-to-Stock Products

**Group 3:** Fernando Green, Tyler Hensel, Jacob Ramer, Elise Wallace · OSBA 620

## Aim

Safety stock is the extra inventory a company holds to protect against unexpected spikes in demand while it waits for replenishment. Too little causes stockouts; too much ties up cash in inventory. This project calculates **safety stock by SKU** for **make-to-stock (MTS)** products, using about 712,000 inventory transactions.

The standard formula is:

$$SS = z_{\alpha} \times \sigma_{d} \times \sqrt{LT}$$

where $z_{\alpha}$ is the z-score for the chosen service level, $\sigma_{d}$ is the standard deviation of demand (order quantity), and $LT$ is the lead time in days. Each step below supports getting reliable values for these inputs, then applying the formula.

## Repository Structure

```
├── README.md
├── data/
│   ├── transaction_data.csv   Raw inventory transactions (711,662 rows, 9 columns)
│   └── meta_data.csv          Description of each feature
└── notebooks/
    └── safety_stock_analysis.ipynb   Full analysis, Steps 1–11
```

## Data

| Feature | Description |
|---|---|
| `sku_number` | Eight-character stock keeping unit number |
| `inventory_type` | Finished good (FG), work in progress (WIP), or raw material (RM) |
| `stocking_type` | Stocking policy, e.g. make to stock (MTS), make to order (MTO), assemble to order (ATO) |
| `lead_time` | Total lead time in days |
| `unit_price` | Unit price in US dollars |
| `manufacturing_site` | Site ID starting with a country code (e.g. `PL-38`) |
| `division_code` | Four-character business division ID |
| `transaction_date` | Transaction date (Year-Month-Day) |
| `order_quantity` | Order quantity |

---

## Part A: Understand and Clean the Data

Before calculating safety stock, we need to trust its inputs: demand (order quantity) and lead time.

**Step 1: Standardize the data format.** Renamed three inconsistent columns (`leadTime`, `division Code`, `Order-Quantity`) to match the metadata.

**Step 2: Find anomalies in the numeric features.** Found 36,437 negative order quantities (likely returns, cancellations or scrap), 4,148 zero quantities, 10 negative unit prices (likely credits or cost adjustments), and 10 lead-time outliers of 1,400–2,800 days. Removing these for exploration left 671,057 transactions with lead times of 14–28 days.

**Step 3: Handle missing values.** Removed 298 transactions with no SKU. Kept rows missing inventory type, stocking type, manufacturing site or division code, since they still hold valid demand and lead-time data.

**Step 4: Add a country feature.** Created a `country` column from the site code prefix (Canada, Japan, Poland, USA).

**Step 5: Profile the finished-good, make-to-stock subset.** 236,212 transactions covering 375 SKUs, 19 manufacturing sites and 54 divisions. The largest transaction was 198 units of SKU `7E0B9A17`, worth about $196,236.

## Part B: Calculate Safety Stock

Part A showed the data problems were small and explainable. For the calculation itself, we refined the cleaning: every outlier lead time divided by 100 falls inside the normal 14–28 day range, which points to data entry errors, so those values are **corrected rather than dropped** to keep as much demand history as possible.

**Step 6: Prepare the data.** Starting from the raw file: corrected lead-time outliers (e.g., 2,800 → 28 days), converted negative quantities and prices to absolute values, dropped zero quantities, filled missing categories with "Unknown," and kept make-to-stock transactions (442,022).

**Step 7: Aggregate demand by SKU.** Built one row per SKU (497 SKUs) with the standard deviation of order quantity and average lead time, the inputs to the formula, plus the minimum, maximum, mean, median and variance.

**Step 8: Choose a demand distribution for each SKU.** The standard formula assumes normally distributed demand, but only **100 SKUs** fit that assumption (coefficient of variation ≤ 0.3). The other **397 SKUs** have erratic demand (CV > 0.3, variance-to-mean ratio ≥ 1.2), which a **negative binomial** distribution describes better. Applying the normal formula to them would risk more stockouts.

**Step 9: Calculate safety stock.** Calculated safety stock at 75%, 90% and 95% service levels: the normal formula for stable SKUs, and reorder point minus mean demand during lead time (negative binomial) for erratic SKUs. Each SKU gets one final value from the method that fits its demand.

**Step 10: Compare safety stock across SKUs.** At a 95% service level:
- Largest: SKU `AC3ADABF`, 370 units
- Smallest: SKU `58F77D5E`, 30 units
- Average: about 123 units per SKU

**Step 11: Check the results with a non-parametric method.** Calculating safety stock directly from each SKU's observed demand (empirical quantiles, no distribution assumed) gave a lower average of about 114 units, with `AC3ADABF` still the largest (323) and `58F77D5E` still the smallest (32).

## Conclusion

Most of these SKUs have erratic demand, so matching each SKU to the right distribution matters more than applying one formula to all of them. The SKUs that need the most and least safety stock are the same across methods, which gives confidence in the ranking. The non-parametric results offer a more conservative option for the business, with a lower average safety stock.

---

## How to Run

1. Clone or download this repository.
2. Install the required packages:
   ```
   pip install pandas numpy scipy plotnine jupyter
   ```
3. Open `notebooks/safety_stock_analysis.ipynb` and run all cells. The notebook reads data from `../data/`.

## Tools

Python, pandas, NumPy, SciPy, Jupyter Notebook
