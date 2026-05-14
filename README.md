# Used-Car-Price-Prediction
Vithy's Used Car Price Prediction Using ML based Regression Models


## Business Understanding

The objective is to build Machine Learning models to predict the continuous target variable of used car sale price, 
using a structured dataset of vehicle attributes as input features. The task involves exploratory data analysis (EDA) 
to understand feature distributions and correlations, followed by feature engineering and selection to identify the most 
statistically significant predictors (e.g., mileage, age, make/model, condition). Model performance will be evaluated using 
regression metrics such as RMSE or MAE, and feature importance scores (e.g., from a regularized linear model) will be used 
to quantify and rank the key drivers of price variation across the used car dataset.

## Data Understanding

Here is a summary of the steps I plan to do for Data Understanding (CRISP-DM Framework): 
Start by understanding the basic structure of the dataset - rows, columns, type of variable etc. Use .shape, .info(), .head().
Review summary statistics on numeric columns using .describe(). Check ranges, means, std, min max values. 
Summary statistics give you some idea of potential outliers to further investigate later.
Missing value analysis to understand & quantify missingness for each column.
Target Variable Distribution - Plot the distribution of price to see if any transformation may be appropriate 
(such as log transformation if distribution is right-skewed).
Categorical Variable Exploration - To understand cardinality of categorical variables and any label inconsistencies.
Numerical Feature Distributions - Histograms, boxplots to understand the distributions, potential outliers.
Correlation Analysis - To get some early signals about which features are likely to be strong predictors of target variable. 
Outlier Detection - Explore with boxplots, scatter plots to visually identify outliers.

## Evaluation of the Model Results (Linear Regression, Ridge & Lasso Models)

The coefficients tell an interesting story about used car pricing that aligns with what we would have expected

Positive drivers (increase price):

type_offroad (0.30), type_pickup (0.24), type_truck (0.22) — trucks and off-road vehicles command the strongest premium, which is what you expect
type_convertible (0.19) — specialty/lifestyle vehicles price higher
transmission_other (0.13) and transmission_manual (0.06) — specialty transmissions add value
brand_tier_encoded (0.06) — brand tier is working but weaker than expected, likely because fuel type is capturing some of the luxury signal

Negative drivers (decrease price):

fuel_gas (-0.63) is the strongest negative — surprising at first glance, but makes sense because 
it's the baseline fuel type for economy/mid-market cars
fuel_electric (-0.56) and fuel_hybrid (-0.55) being negative, indicating poor resale value of these type of vehicles
drive_fwd (-0.36) — front-wheel drive is associated with economy vehicles
vehicle_age (-0.30) — older cars price lower as expected
mileage (-0.15) and age_x_mileage (-0.15) — both contributing independently, validating the interaction term

## Recommendations for Dealers
1. Prioritize Trucks, Pickups, and Off-Road Vehicles - 
These vehicle types carry the strongest positive price premium in the dataset (+0.19 to +0.30 coefficient). Dealers should prioritize acquisition of these vehicles where market conditions allow, as they command the highest resale value relative to their segment peers.

2. Manage Age and Mileage Aggressively - 
Vehicle age (-0.30) and mileage (-0.15) are the two strongest negative drivers of price, and their interaction compounds the effect. Specifically:
•	Low-mileage vehicles of any age are strong value propositions and should be priced at a premium
•	High-mileage older vehicles represent the greatest pricing risk — dealers should factor the combined age × mileage penalty when setting acquisition prices Leverage Brand Tier in Pricing Strategy

3. Leverage Brand Tier in Pricing Strategy - 
The brand tier encoding (luxury / mid-market / economy) was confirmed as a meaningful price signal. Dealers carrying luxury brand inventory should price accordingly and not anchor to economy segment comparables. The tier grouping also validated that manufacturer alone is a weaker signal than the combination of brand tier, vehicle type, and condition.

4. Clean Title Status Commands a Premium - 
Title status was confirmed as an ordinal price driver — clean titles price significantly above rebuilt or salvage titles. Dealers should be transparent about title status in listings and price salvage/rebuilt inventory conservatively to reflect buyer risk perception.

5. Condition Matters, But Less Than Expected - 
Condition showed a modest negative coefficient (-0.02) in the model, which is weaker than intuition might suggest. This is likely because condition is correlated with age and mileage, which are already in the model. The practical implication: condition alone is not sufficient to justify a large price premium — it must be paired with favorable age and mileage figures.
