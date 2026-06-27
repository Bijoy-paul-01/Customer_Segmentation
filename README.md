# 🛍️ Customer Segmentation using K-Means Clustering

A Machine Learning project that applies the **K-Means Clustering** algorithm to segment customers based on their **Age**, **Annual Income**, and **Spending Score**. The project demonstrates an end-to-end unsupervised learning workflow, including data preprocessing, feature scaling, optimal cluster selection, customer segmentation, and visualization.

---

## 📌 Project Overview

Customer segmentation helps businesses understand customer behavior by grouping individuals with similar characteristics. These insights can be used to design personalized marketing campaigns, improve customer retention, and optimize business strategies.

This project uses the **Mall Customers** dataset and the **K-Means Clustering** algorithm to identify distinct customer groups and categorize them as **Low Spenders**, **Medium Spenders**, and **High Spenders**.

---

## 🎯 Objectives

- Load and explore customer data.
- Preprocess and scale numerical features.
- Determine the optimal number of clusters using the Elbow Method.
- Apply the K-Means Clustering algorithm.
- Visualize customer segments.
- Label clusters based on average spending behavior.

---

## 📂 Dataset

The dataset contains customer information including:

- Customer ID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1–100)

---

## 🛠️ Technologies Used

|       Category       |       Tools         |
|----------------------|---------------------|
| Programming Language | Python              |
| Notebook             | Jupyter Notebook    |
| Data Analysis        | Pandas, NumPy       |
| Visualization        | Matplotlib, Seaborn |
| Machine Learning     | Scikit-learn        |
| Algorithm            | K-Means Clustering  |

---

## 📁 Project Structure

```text
Customer_Segmentation/
│
├── data/
│   └── Mall_Customers.csv
│
├── Images/
│   ├── elbow_method.png
│   ├── customer_segmentation_income_spending.png
│   ├── age_vs_spending.png
│   ├── age_vs_income.png
│   └── customer_group_distribution.png
│
├── Customer_Segmentation.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

---

## ⚙️ Workflow

1. Import required libraries
2. Load the dataset
3. Explore and inspect the data
4. Select relevant features
5. Scale the data
6. Use the Elbow Method to determine the optimal number of clusters
7. Train the K-Means model
8. Assign cluster labels
9. Label customer groups based on spending behavior
10. Visualize customer segments
11. Analyze cluster characteristics

---

## 📊 Visualizations

The project includes the following visualizations:

- Elbow Method
- Customer Segmentation (Income vs Spending Score)
- Age vs Spending Score
- Age vs Annual Income
- Customer Group Distribution

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/Bijoy-paul-01/Customer_Segmentation.git
```

Navigate to the project directory:

```bash
cd Customer_Segmentation
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

---

## 📈 Results

The K-Means algorithm successfully segmented customers into three groups:

- 🟢 Low Spenders
- 🟡 Medium Spenders
- 🔴 High Spenders

These clusters provide valuable insights into customer purchasing behavior and can support targeted marketing and business decision-making.

---

## 🚀 Future Improvements

- Determine the optimal number of clusters using the Silhouette Score.
- Compare K-Means with DBSCAN and Hierarchical Clustering.
- Develop an interactive dashboard using Streamlit.
- Incorporate additional customer features for richer segmentation.
- Deploy the model as a web application.

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Submit a Pull Request

---

## 📜 License

This project is intended for educational and portfolio purposes.

---

## 👨‍💻 Author

**Bijoy Paul**

MCA Student | Aspiring AI/ML Enthusiast

---

⭐ Thank you for visiting this repository. Feedback and suggestions are always welcome!
````
