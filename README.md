# E-Commerce Product Delivery Prediction

Predicting whether an e-commerce order will reach the customer on time, and finding what drives late deliveries.

**Tools:** Python (Pandas, NumPy, Matplotlib, Seaborn, scikit-learn) · Power BI for the EDA dashboard

![Power BI delivery dashboard](images/powerbi_dashboard.png)

## Problem

An international e-commerce company selling electronic products wants to know in advance whether an order will be delivered late. The dataset has **10,999 orders** with 10 input features: warehouse block, shipment mode, customer care calls, customer rating, product cost, prior purchases, product importance, gender, discount offered and product weight. The target is `Reached.on.Time_Y.N`, where 1 means late and 0 means on time. **59.7% of orders were late.**

## Approach

1. **EDA:** distributions, late rate by category, correlation analysis.
2. **Feature engineering:** turned the EDA findings into features: `High_Discount` (discount > 10), `Mid_Weight` (2–4 kg) and `Cost_per_kg`.
3. **Preprocessing:** ordinal, binary and one-hot encoding, a stratified 80/20 train-test split, and StandardScaler for Logistic Regression only, fitted on the training data.
4. **Models:** Logistic Regression, Decision Tree and Random Forest, each tuned with `GridSearchCV` and 5-fold stratified cross-validation on the training set.
5. **Evaluation:** accuracy, precision, recall, F1, ROC-AUC and confusion matrices on the held-out test set of 2,200 orders.

## Results

| Model | Test accuracy | Precision (late) | Recall (late) | ROC-AUC | 5-fold CV accuracy |
|---|---|---|---|---|---|
| Logistic Regression | 67.7% | 90.5% | 51.3% | 0.752 | 67.9% |
| Decision Tree | 68.2% | 97.7% | 47.9% | 0.741 | 68.2% |
| Random Forest | 68.0% | 96.1% | 48.4% | 0.754 | 68.6% |

- Every model beats the baseline of always predicting "late" (59.7%), and train and test accuracy are within about 1 point, so there is no overfitting.
- When the tree models predict "late", they are right almost every time (96–98% precision).
- Accuracy levels off near 68% because about 73% of orders have a near coin-flip late rate whatever their other features. The limit comes from the data, not the model.

![Model comparison on the test set](images/model_comparison.png)

## Key insights

- **Discount drives lateness:** every order with a discount above 10 arrived late.
- **The 2–4 kg weight band:** 1,787 of 1,788 orders in this band were late.
- **Discount and weight** account for about 92% of the Random Forest's feature importance.
- **Warehouse block, shipment mode and gender** barely matter: every group is 59–60% late.

![Late rate by discount and weight](images/late_rate_discount_weight.png)

![Feature importance](images/feature_importance.png)

## Power BI dashboard

`E-Commerce_Dashboard.pbix` is the interactive EDA dashboard built on the same data. It has KPI cards (total orders, late %, on-time %), DAX measures, charts of late orders by warehouse, shipment mode, product importance, gender and customer care calls, and slicers for shipment mode, warehouse, product importance and gender. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/). If it asks to refresh, point the data source at `E_Commerce.csv` in this folder.

## Run it

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook E-Commerce_project.ipynb
```

The notebook loads `E_Commerce.csv` from the same folder.

## Files

- `E-Commerce_project.ipynb`: the full analysis and modelling notebook, with outputs
- `E_Commerce.csv`: the dataset (public E-Commerce Shipping dataset)
- `E-Commerce_Dashboard.pbix`: the Power BI EDA dashboard
- `images/`: dashboard and chart screenshots used in this README
