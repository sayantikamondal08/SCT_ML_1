🏡 House Price Prediction – Linear Regression
📖 Introduction
This project explores Linear Regression as a simple yet powerful approach to predicting house prices.
Using data from the Kaggle House Prices competition, we focus on a subset of features to understand their relationship with the target variable SalePrice.

📂 Dataset Overview
Source: Kaggle – House Prices: Advanced Regression Techniques

Size: 1,460 records

Selected Features:

Feature	Meaning
GrLivArea	Above-ground living area in square feet
BedroomAbvGr	Bedrooms above ground level
FullBath	Full bathrooms above ground level
SalePrice	House sale price (Target variable)

🔧 Tech Stack
Python 3.x

pandas – data handling

numpy – numerical operations

matplotlib – visualization

scikit-learn – model training & evaluation

🚀 Workflow
1. Data Preparation
Load train.csv with pandas.

Keep only relevant columns for modeling.

Check for missing values & basic statistics.

2. Data Splitting & Scaling
Split data into 90% training and 10% testing sets.

Normalize features using StandardScaler.

3. Model Training
Fit a Linear Regression model using scikit-learn.

4. Evaluation
Predict on the test set.

Calculate metrics:

R² Score

Mean Squared Error (MSE)

Root Mean Squared Error (RMSE)

Plot predicted vs. actual prices with a perfect-fit reference line.

🛠 How to Run
bash
Copy
Edit
# 1. Clone the repo
git clone https://github.com/sayantikamondal08/SCT_ML_1.git
cd SCT_ML_1

# 2. Install dependencies
pip install pandas numpy matplotlib scikit-learn

# 3. Launch Jupyter Notebook
jupyter notebook "House Price Prediction.ipynb"
Ensure train.csv is in the project root before running.

📊 Results
R² Score: ~0.63 on the test set

The scatter plot shows that predictions follow the general trend of actual prices, with some deviation at higher values.

🔮 Next Steps
Add more features for better accuracy.

Compare Linear Regression with Ridge, Lasso, and Random Forest models.

Apply cross-validation for more reliable results.

📌 Project Highlights
✅ Clean and minimal dataset preprocessing
✅ Easy-to-replicate Jupyter Notebook workflow
✅ Clear performance visualization

👤 Author-Sayantika Mondal
Machine Learning Intern @ Skillcraft Technology