# eda-assignment
# ==============================
# 📌 Import Libraries & Load Data
# ==============================
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
import plotly.express as px

df = pd.read_csv("https://raw.githubusercontent.com/mwaskom/seaborn-data/master/tips.csv")

df.head()

# Histogram with 5 bins
plt.figure(figsize=(6,4))
plt.hist(df['total_bill'], bins=5, color='skyblue', edgecolor='black')
plt.xlabel("Total Bill (USD)")
plt.ylabel("Frequency")
plt.title("Histogram of Total Bill (5 Bins)")
plt.show()

# Histogram with 20 bins
plt.figure(figsize=(6,4))
plt.hist(df['total_bill'], bins=20, color='orange', edgecolor='black')
plt.xlabel("Total Bill (USD)")
plt.ylabel("Frequency")
plt.title("Histogram of Total Bill (20 Bins)")
plt.show()


plt.figure(figsize=(8,5))
sns.boxplot(x='day', y='total_bill', data=df)
plt.xlabel("Day")
plt.ylabel("Total Bill (USD)")
plt.title("Total Bill Distribution by Day")
plt.show()

# Group data
day_group = df.groupby('day')

q1 = day_group['total_bill'].quantile(0.25)
q3 = day_group['total_bill'].quantile(0.75)
iqr = q3 - q1

# Sunday values
Q1 = q1['Sun']
Q3 = q3['Sun']
IQR = iqr['Sun']

lower_bound = Q1 - 1.5 * IQR
upper_bound = Q3 + 1.5 * IQR

print("Sunday IQR:", IQR)
print("Lower Bound:", lower_bound)
print("Upper Bound:", upper_bound)

# Outliers
outliers = df[(df['day'] == 'Sun') & 
              ((df['total_bill'] < lower_bound) | (df['total_bill'] > upper_bound))]

outliers

fig = px.scatter(
    df,
    x="total_bill",
    y="tip",
    color="time",
    hover_data=["day", "size"],
    title="Total Bill vs Tip (Colored by Time)"
)

fig.show()
