# ======================================================
# RetailPulse
# Data Preprocessing
# ======================================================

import pandas as pd
import numpy as np

import matplotlib.pyplot as plt
import seaborn as sns

import plotly.express as px

import missingno as msno

import warnings
warnings.filterwarnings("ignore")

pd.set_option("display.max_columns",None)
pd.set_option("display.max_rows",100)

print("Libraries Loaded Successfully")

#dataset information
for name,data in datasets.items():

    print("="*60)

    print(name)

    print("="*60)

    data.info()

    print()

    #missing values
for name,data in datasets.items():

    print("="*50)

    print(name)

    print("="*50)

    print(data.isnull().sum())

    print()

    #visualize the missing values
for name,data in datasets.items():

    print(name)

    msno.matrix(data)

    plt.show()

    import pandas as pd

#categorial summary
for name,data in datasets.items():

    print("="*50)

    print(name)

    print("="*50)

    # Check if there are any object columns before attempting to describe them
    object_cols = data.select_dtypes(include='object').columns
    if not object_cols.empty:
        display(data[object_cols].describe())
    else:
        print("No object columns to display for this DataFrame.")

# Group by date and sum units_sold
daily_sales = sales.groupby('date')['units_sold'].sum().reset_index()

# Create the plot
plt.figure(figsize=(14, 7))
sns.lineplot(x='date', y='units_sold', data=daily_sales)
plt.title('Daily Units Sold Over Time', fontsize=16)
plt.xlabel('Date', fontsize=12)
plt.ylabel('Total Units Sold', fontsize=12)
plt.grid(True, linestyle='--', alpha=0.6)
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()

# Group by promotion_flag and sum units_sold
promotion_comparison = sales.groupby('promotion_flag')['units_sold'].sum().reset_index()

# Map promotion_flag to descriptive labels
promotion_comparison['promotion_status'] = promotion_comparison['promotion_flag'].map({0.0: 'Non-Promoted', 1.0: 'Promoted'})

# Create the bar plot
plt.figure(figsize=(8, 6))
sns.barplot(x='promotion_status', y='units_sold', data=promotion_comparison, palette='viridis')
plt.title('Total Units Sold: Promoted vs. Non-Promoted Items', fontsize=14)
plt.xlabel('Promotion Status', fontsize=12)
plt.ylabel('Total Units Sold', fontsize=12)
plt.grid(axis='y', linestyle='--', alpha=0.7)
plt.tight_layout()
plt.show()

display(promotion_comparison)

# Numeric Columns

numeric=fmcg.select_dtypes(include=np.number).columns

for col in numeric:

    fmcg[col].fillna(

        fmcg[col].median(),

        inplace=True
    )


# Categorical

categorical=fmcg.select_dtypes(include="object").columns

for col in categorical:

    fmcg[col].fillna(

        fmcg[col].mode()[0],

        inplace=True
    )

print("Missing Values Filled")
