# Python-Data-Visualization
Data analysis and visualization using Python, Pandas, Matplotlib, and Seaborn. Includes data cleaning, missing value handling, and interactive data exploration using charts and graphs.

# 1) Loading the Taxis Dataset
import pandas as pd
import numpy as np
import seaborn as sns

# Load the Taxis dataset
df = sns.load_dataset("taxis")
df

# 2) Handling Missing Values
➢ Check for missing values in the dataset and identify columns with missing data.

➢ Impute missing values using appropriate strategies based on the column type (e.g.,using mean, median, or mode for numerical columns, and mode for categorical columns).

➢ For columns that are critical and cannot be reasonably imputed, remove rows with missing values to maintain data integrity.

# Check missing values
print("\nMissing Values Before Cleaning:")
print(df.isnull().sum())

# Identify numerical columns
numerical_cols = df.select_dtypes(include=np.number).columns

# Handle missing numerical values using median
for col in numerical_cols:
    df[col] = df[col].fillna(df[col].median())

# Identify categorical columns
categorical_cols = df.select_dtypes(
    include=['object', 'category', 'str']
).columns

# Handle missing categorical values using mode
for col in categorical_cols:
    if df[col].isnull().any():
        df[col] = df[col].fillna(df[col].mode()[0])

# Handle missing datetime values
datetime_cols = df.select_dtypes(
    include=['datetime64[ns]']
).columns

for col in datetime_cols:
    if df[col].isnull().any():
        df[col] = df[col].fillna(df[col].mode()[0])

# Check missing values after cleaning
print("\nMissing Values After Cleaning:")
print(df.isnull().sum())


# 3) Visualizations using Matplotlib/Pandas Plot:
# ★ Line Chart – Fare Over Time

Code for Plotting a line chart to visualize the fare over time, using the pickup timestamp as the x-axis and fare as the y-axis. The pickup column is converted to a datetime format before plotting.

  # Line Chart – Fare Over Time

import matplotlib.pyplot as plt

# Convert pickup column to datetime
df['pickup'] = pd.to_datetime(df['pickup'])

# Group fare by pickup timestamp
daily_fare = df.groupby(
    df['pickup'].dt.date
)['fare'].mean()

# Create line chart
plt.figure(figsize=(12, 6))

plt.plot(
    daily_fare.index,
    daily_fare.values,
    color='blue',
    marker='o'
)

plt.title('Fare Over Time')

plt.xlabel('Pickup Date')

plt.ylabel('Average Fare')

plt.xticks(rotation=45)

plt.grid(True)

plt.tight_layout()

plt.show()

# ★ Bar Chart – Total Fare by Pickup Borough

Creating a bar chart to show the total fare for each pickup_borough. Group the data
by pickup_borough and sum the fare for each group.

# Calculate total fare for each pickup borough
borough_fare = df.groupby(
    'pickup_borough'
)['fare'].sum()

# Create bar chart
plt.figure(figsize=(10, 6))

borough_fare.plot(
    kind='bar',
    color='skyblue'
)

plt.title('Total Fare by Pickup Borough')
plt.xlabel('Pickup Borough')
plt.ylabel('Total Fare')
plt.xticks(rotation=45)

plt.tight_layout()
plt.show()

# ★ Pie Chart

Plotting a pie chart showing the distribution of trips based on the payment method (credit card, cash, etc.). Each slice should represent the count of trips for a specific payment method.
Pie Chart – Payment Method Distribution

# Count payment methods
payment_counts = df['payment'].value_counts()

# Create pie chart
plt.figure(figsize=(8, 8))

plt.pie(
    payment_counts,
    labels=payment_counts.index,
    autopct='%1.1f%%',
    startangle=90
)

plt.title('Distribution of Trips by Payment Method')

plt.show()

# ★ Histogram – Distribution of Distance

Creating a histogram to visualize the distribution of distance. Customize the number of
bins for better granularity and ensure the plot is easy to interpret.

# Create histogram
plt.figure(figsize=(10, 6))

plt.hist(
    df['distance'],
    bins=30,
    color='orange',
    edgecolor='black'
)

plt.title('Distribution of Taxi Trip Distance')
plt.xlabel('Distance')
plt.ylabel('Frequency')

plt.grid(axis='y', alpha=0.3)
plt.tight_layout()
plt.show()

# ★ Box Plot – Tip Amount by Pickup Borough

Plotting a box plot to visualize the distribution of tip amounts for each pickup_borough.Use pickup_borough as the categorical axis and tip as the numeric axis.

# Create box plot
plt.figure(figsize=(10, 6))

df.boxplot(
    column='tip',
    by='pickup_borough',
    grid=False
)

plt.title('Distribution of Tips by Pickup Borough')
plt.suptitle('')
plt.xlabel('Pickup Borough')
plt.ylabel('Tip Amount')

plt.xticks(rotation=45)
plt.tight_layout()
plt.show()

# 4) Visualizations using Seaborn:

# Create count plot
plt.figure(figsize=(10, 6))

sns.countplot(
    data=df,
    x='pickup_borough',
    color='skyblue'
)

plt.title('Number of Trips by Pickup Borough')
plt.xlabel('Pickup Borough')
plt.ylabel('Number of Trips')

plt.xticks(rotation=45)
plt.tight_layout()
plt.show()

# ★ Scatter Plot – Distance vs Fare

Plotting a scatter plot to show the relationship between distance and fare. Using distance on the x-axis and fare on the y-axis to visualize any correlation. Color the points based on the pickup_borough to differentiate the trips by their respective boroughs.

# Create scatter plot
plt.figure(figsize=(12, 6))

sns.scatterplot(
    data=df,
    x='distance',
    y='fare',
    hue='pickup_borough',
    alpha=0.6
)

plt.title('Relationship Between Distance and Fare')
plt.xlabel('Distance')
plt.ylabel('Fare')

plt.tight_layout()
plt.show()

# ★ Heatmap – Correlation Between Numerical Variables

Plot a heatmap to visualize the correlation between numerical variables such as distance, fare, tip, tolls, and total. Use a correlation matrix to highlight the relationships.

# Select numerical columns
numeric_data = df[
    ['distance', 'fare', 'tip', 'tolls', 'total']
]

# Calculate correlation matrix
correlation = numeric_data.corr()

# Create heatmap
plt.figure(figsize=(10, 7))

sns.heatmap(
    correlation,
    annot=True,
    cmap='coolwarm',
    fmt='.2f',
    linewidths=0.5
)

plt.title('Correlation Heatmap of Taxi Dataset')

plt.tight_layout()
plt.show()

# ★ Pair Plot – Pairwise Relationships

Creating a pair plot to visualize the pairwise relationships between distance, fare, tip, and total. Color the data points according to the pickup_zone method to compare how different zones affect these variables.

# Select top 5 pickup zones
top_zones = df['pickup_zone'].value_counts().head(5).index

# Filter dataset
pair_data = df[
    df['pickup_zone'].isin(top_zones)
]

# Select required columns
pair_data = pair_data[
    ['distance', 'fare', 'tip', 'total', 'pickup_zone']
]

# Take sample for better performance
pair_data = pair_data.sample(
    n=min(1000, len(pair_data)),
    random_state=42
)

# Create pair plot
sns.pairplot(
    pair_data,
    hue='pickup_zone',
    diag_kind='hist'
)

plt.suptitle(
    'Pair Plot of Taxi Dataset',
    y=1.02
)

plt.show()
# ★ Violin Plot – Fare Distribution by Payment Method

Plotting a violin plot to show the distribution of fare for each payment method. Use the payment method as the categorical axis and fare as the numeric axis to visualize its distribution.

# Create violin plot
plt.figure(figsize=(10, 6))

sns.violinplot(
    data=df,
    x='payment',
    y='fare',
    color='lightgreen'
)

plt.title('Fare Distribution by Payment Method')
plt.xlabel('Payment Method')
plt.ylabel('Fare')

plt.tight_layout()
plt.show()
