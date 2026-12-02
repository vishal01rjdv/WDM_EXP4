### EX4 Implementation of Cluster and Visitor Segmentation for Navigation patterns
### DATE: 
### AIM: To implement Cluster and Visitor Segmentation for Navigation patterns in Python.
### Description:
<div align= "justify">Cluster visitor segmentation refers to the process of grouping or categorizing visitors to a website, 
  application, or physical location into distinct clusters or segments based on various characteristics or behaviors they exhibit. 
  This segmentation allows businesses or organizations to better understand their audience and tailor their strategies, marketing efforts, 
  or services to meet the specific needs and preferences of each cluster.</div>
  
### Procedure:
1) Read the CSV file: Use pd.read_csv to load the CSV file into a pandas DataFrame.
2) Define Age Groups by creating a dictionary containing age group conditions using Boolean conditions.
3) Segment Visitors by iterating through the dictionary and filter the visitors into respective age groups.
4) Visualize the result using matplotlib.

### Program:
```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

from sklearn.cluster import KMeans
from sklearn.preprocessing import StandardScaler

# Step 1: Generate sample visitor navigation data
np.random.seed(42)

n = 10000

data = pd.DataFrame({
    "Pages_Visited": np.random.randint(1, 7, n),
    "Time_Spent": np.random.uniform(1, 20, n),
    "Bounce_Rate": np.random.uniform(10, 100, n),
    "Sessions": np.random.randint(1, 10, n)
})

print("Dataset Overview")
print(data.head())

# Step 2: Select features for clustering
features = [
    "Pages_Visited",
    "Time_Spent",
    "Bounce_Rate",
    "Sessions"
]

X = data[features]

# Step 3: Standardize the data
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

# Step 4: Apply the Elbow Method
wcss = []

for k in range(1, 7):
    model = KMeans(
        n_clusters=k,
        random_state=42,
        n_init=10
    )

    model.fit(X_scaled)
    wcss.append(model.inertia_)

plt.figure(figsize=(7, 4))
plt.plot(range(1, 7), wcss, marker="o")
plt.xlabel("Number of Clusters (k)")
plt.ylabel("Within-Cluster Sum of Squares")
plt.title("Elbow Method")
plt.grid(True)
plt.show()

# Step 5: Apply K-Means with 4 clusters
kmeans = KMeans(
    n_clusters=4,
    random_state=42,
    n_init=10
)

data["Cluster"] = kmeans.fit_predict(X_scaled)

# Step 6: Display visitor cluster profiles
profiles = data.groupby("Cluster")[features].mean()

print("\nVisitor Cluster Profiles:")
print(profiles.round(2))

# Step 7: Visualize clustering results
plt.figure(figsize=(8, 5))

for cluster in range(4):
    cluster_data = data[data["Cluster"] == cluster]

    plt.scatter(
        cluster_data["Pages_Visited"],
        cluster_data["Time_Spent"],
        label=f"Cluster {cluster + 1}",
        alpha=0.6
    )

plt.xlabel("Pages Visited")
plt.ylabel("Time Spent (minutes)")
plt.title("K-Means Visitor Segmentation (k=4)")
plt.legend()
plt.grid(True)
plt.show()

# Step 8: Save the segmented visitor dataset
data.to_csv("visitor_segments.csv", index=False)

print("\nVisitor segmentation completed!")
print("Results saved to visitor_segments.csv")


```
### Output:
<img width="522" height="157" alt="Screenshot 2026-12-02 204603" src="https://github.com/user-attachments/assets/c2e15e01-121d-419b-b515-ea331f25b249" />

<img width="572" height="156" alt="Screenshot 2026-12-02 204612" src="https://github.com/user-attachments/assets/aa935989-5210-493f-9858-55325d346995" />


### Visualization:
```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

from sklearn.cluster import KMeans
from sklearn.preprocessing import StandardScaler

# Generate visitor navigation dataset
np.random.seed(42)

data = pd.DataFrame({
    "Pages_Visited": np.random.randint(1, 7, 1000),
    "Time_Spent": np.random.uniform(1, 20, 1000),
    "Bounce_Rate": np.random.uniform(10, 100, 1000),
    "Sessions": np.random.randint(1, 10, 1000)
})

# Select features
X = data[[
    "Pages_Visited",
    "Time_Spent",
    "Bounce_Rate",
    "Sessions"
]]

# Standardize data
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

# Elbow Method
wcss = []

for k in range(1, 7):
    model = KMeans(n_clusters=k, random_state=42, n_init=10)
    model.fit(X_scaled)
    wcss.append(model.inertia_)

plt.figure(figsize=(7, 4))
plt.plot(range(1, 7), wcss, marker="o")
plt.xlabel("Number of Clusters (k)")
plt.ylabel("Within-Cluster Sum of Squares")
plt.title("Elbow Method")
plt.grid(True)
plt.show()

# K-Means Clustering
kmeans = KMeans(n_clusters=4, random_state=42, n_init=10)
data["Cluster"] = kmeans.fit_predict(X_scaled)

# Scatter Plot
plt.figure(figsize=(8, 5))

for cluster in range(4):
    subset = data[data["Cluster"] == cluster]

    plt.scatter(
        subset["Pages_Visited"],
        subset["Time_Spent"],
        label=f"Cluster {cluster + 1}",
        alpha=0.6
    )

plt.xlabel("Pages Visited")
plt.ylabel("Time Spent (minutes)")
plt.title("Visitor Navigation Clusters")
plt.legend()
plt.grid(True)
plt.show()

# Cluster Profile Bar Chart
profiles = data.groupby("Cluster")[
    ["Pages_Visited", "Time_Spent", "Bounce_Rate"]
].mean()

profiles.plot(kind="bar", figsize=(9, 5))

plt.title("Visitor Cluster Profiles")
plt.xlabel("Cluster")
plt.ylabel("Average Values")
plt.xticks(rotation=0)
plt.legend(["Pages Visited", "Time Spent", "Bounce Rate"])
plt.grid(axis="y")
plt.show()

print("Visualization completed successfully!")
```
### Output:
<img width="626" height="393" alt="image" src="https://github.com/user-attachments/assets/d3b8e34e-98c9-4321-9e44-b2abd855bd92" />

<img width="700" height="470" alt="image" src="https://github.com/user-attachments/assets/4b4bca52-33fd-4249-b3d5-4eab172a86c4" />

<img width="764" height="470" alt="image" src="https://github.com/user-attachments/assets/4eaafb85-c54c-41d3-8e73-62957f171349" />

### Result:
Thus, the Cluster and Visitor Segmentation algorithm was successfully implemented using Python. The website visitors were grouped into three clusters based on their age, and the segmented results were displayed and visualized using a scatter plot.
