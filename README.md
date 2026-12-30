# Customer-Segmentation
Customer segmentation using Python, K-Means and Power BI

## Dashboard
![Dashboard](dashboard.png)

# Customer Segmentation Analysis

It groups 500 customers by behaviour and yearly spend, using a practice dataset.

## Tools
Python, pandas, Matplotlib, Seaborn, scikit-learn, Power BI

## Steps
1. Checked missing values, duplicates and outliers
2. Explored the data with histograms and a correlation heatmap
3. Scaled the features
4. Used the elbow method to choose 2 groups
5. Applied K-Means and compared the groups
6. Built a Power BI dashboard

## Results
| Segment | Customers | Membership (years) | Yearly spend |
|---|---|---|---|
| Regular Customers | 267 | 2.9 | $441 |
| Loyal High Spenders | 233 | 4.2 | $565 |

- Membership length has the strongest link with yearly spend (0.81).
- Time on website is almost the same in both segments.
- Average spend rises from $306 (under 1 year) to $631 (5+ years).

## Recommendations
- Encourage regular customers to use the app.
- Keep loyal high spenders with rewards.

## Limitations
The elbow was not sharp, so the segments may overlap.

