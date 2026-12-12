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

## 🗂️ Dataset
[Wholesale customers](https://archive.ics.uci.edu/dataset/292/wholesale+customers) from the UCI Machine Learning Repository: annual spending of 440 clients of a wholesale distributor across six product categories. It's included as `Wholesale customers data.csv`.

---

## 📂 Repository Structure
```
📁 clustering-evaluation-metrics
│── AI_ML - Ali_Badran - Task_4.ipynb   # Main notebook with code and results
│── Wholesale customers data.csv        # Dataset
│── requirements.txt                    # Python dependencies
│── README.md
│── LICENSE
```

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
git clone https://github.com/AliBadran716/clustering-evaluation-metrics.git
cd clustering-evaluation-metrics
```
Install dependencies:
```bash
pip install -r requirements.txt
```

Run the notebook:
```bash
jupyter notebook "AI_ML - Ali_Badran - Task_4.ipynb"
```

---

## 🛠️ Technologies Used
- Python 3
- scikit-learn
- SciPy (dendrogram)
- Matplotlib / Seaborn
- NumPy / Pandas

---

## 📄 License
[MIT](LICENSE)
