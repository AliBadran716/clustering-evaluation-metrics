# 📊 Clustering Evaluation Metrics

This repository contains an analysis and comparison of **unsupervised clustering algorithms** applied on a dataset, with detailed evaluation using common clustering metrics.

---

## 🚀 Overview
We implemented and compared four clustering algorithms:
- **K-Means**
- **Hierarchical Clustering**
- **DBSCAN**
- **MeanShift**

Each algorithm was evaluated using:
- **Silhouette Score**
- **Davies-Bouldin Index**
- **Calinski-Harabasz Index**

Additionally:
- 2D and 3D visualizations of clustering results were created.
- A dendrogram was plotted for hierarchical clustering.
- Interpretations were provided for each algorithm’s performance.

---

## 📂 Repository Structure
📁 clustering-evaluation-metrics
│── notebook.ipynb # Main Jupyter Notebook with code and results
│── README.md # Project documentation
│── requirements.txt # Python dependencies

yaml
Copy
Edit

---

## 📈 Results Summary
- **Best Cohesion (Silhouette Score):** MeanShift  
- **Best Separation (Davies-Bouldin):** MeanShift  
- **Best Compactness (Calinski-Harabasz):** DBSCAN  

👉 MeanShift gave the most balanced results overall.

---

## 🔧 Installation & Usage
Clone the repo:
```bash
git clone https://github.com/YourUsername/clustering-evaluation-metrics.git
cd clustering-evaluation-metrics
Install dependencies:

bash
Copy
Edit
pip install -r requirements.txt
Run the notebook:

bash
Copy
Edit
jupyter notebook notebook.ipynb
🛠️ Technologies Used
Python 3

Scikit-learn

Matplotlib

Seaborn

NumPy / Pandas
