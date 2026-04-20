# ev-station-analysis
Python analysis of electric vehicle charging station data, including cleaning, exploration, and simple visualisations.
# Electric Vehicle Charging Station Analysis

This project analyses a dataset of electric vehicle charging stations. It is a simple example of using Python for data cleaning, exploration, and basic visualisation.

## What the project does
- Loads a CSV file of EV charging stations
- Cleans missing values
- Counts stations by region
- Finds the most common charger types
- Creates simple plots

## Tools used
- Python
- Pandas
- Matplotlib

## How to run
1. Install required libraries:
2. Run the script:

## Why I built this
This project shows my ability to work with real datasets, clean data, and extract useful insights using Python. It also connects to sustainability and infrastructure, which are areas I have worked in professionally.
import pandas as pd
import matplotlib.pyplot as plt

# Load dataset (replace with your CSV file)
df = pd.read_csv("ev_stations.csv")

# Basic cleaning
df = df.dropna(subset=["region", "charger_type"])

# Count stations by region
region_counts = df["region"].value_counts()

# Count charger types
charger_counts = df["charger_type"].value_counts()

# Plot region distribution
plt.figure(figsize=(10, 5))
region_counts.plot(kind="bar")
plt.title("EV Charging Stations by Region")
plt.xlabel("Region")
plt.ylabel("Number of Stations")
plt.grid(True)
plt.show()

# Plot charger types
plt.figure(figsize=(10, 5))
charger_counts.plot(kind="bar", color="orange")
plt.title("Charger Types Distribution")
plt.xlabel("Charger Type")
plt.ylabel("Count")
plt.grid(True)
plt.show()
