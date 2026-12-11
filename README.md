# K-Means Clustering: Student Study vs Social Media Habits

## Project Overview
This mini project uses the K-Means clustering algorithm to group students by their daily study and social media habits, using unsupervised machine learning.

## Dataset
- **File:** `student_habits_1.csv`
- **Records:** 120 students
- **Type:** Synthetic dataset generated with NumPy (seeded, so it is reproducible)
- **Columns:**
  - `student_id`: unique ID
  - `study_hours`: daily study hours
  - `social_media_hours`: daily social media hours
  - `study_time`: Morning or Night

## Technologies Used
- Python
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Methodology
1. **Load and explore** the data with Pandas.
2. **Visualize** the raw data with a scatter plot.
3. **Encode** `study_time` (Morning = 0, Night = 1).
4. **Scale** the features with MinMaxScaler.
5. **Elbow method:** compute SSE (inertia) for k = 1 to 10.
6. **Choose k = 3** at the elbow, then check it with the silhouette score.
7. **Train K-Means** with k = 3 and assign each student to a cluster.
8. **Plot** the clusters and centroids.
9. **Interpret** each cluster using group averages.

## Results
| Cluster | Meaning | Avg study hrs | Avg social media hrs |
|---|---|---|---|
| 0 | Focused students | about 6.0 | about 1.0 |
| 1 | Distracted students | about 1.8 | about 5.3 |
| 2 | Balanced students | about 3.7 | about 2.9 |

**Silhouette score (k = 3):** 0.602, the highest among k = 2 to 7, which supports the elbow choice.

## Visualizations
### Elbow Method
![Elbow Method](elbow_method.png)

### K-Means Clusters
![K-Means Clusters](kmeans_clusters.png)

## Repository Contents
| File | Description |
|---|---|
| `kmeans_student_habits_1.ipynb` | Full implementation of the K-Means model |
| `student_habits_1.csv` | Dataset used |
| `elbow_method.png` | Elbow method plot |
| `kmeans_clusters.png` | Final cluster plot |

## How to Run
1. Clone or download this repository.
2. Install the libraries: `pip install pandas matplotlib scikit-learn jupyter`
3. Open `kmeans_student_habits_1.ipynb` in Jupyter or Google Colab.
4. Keep the CSV in the same folder, then run all cells.

## Conclusion
More social media time goes with less study time. K-Means separates the students into three clear habit groups: focused, balanced and distracted.
