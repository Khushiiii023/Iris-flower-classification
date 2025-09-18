# 🌸 Task 3 – Iris Flower Classification  

## 📌 Overview  
This project demonstrates *Machine Learning classification* using the *famous Iris dataset*.  
The Iris dataset contains 150 samples of iris flowers with 4 features:  

- Sepal length  
- Sepal width  
- Petal length  
- Petal width  

The task is to classify flowers into *3 species*:  
- Setosa  
- Versicolor  
- Virginica  

We apply two machine learning models:  
- *K-Nearest Neighbors (KNN)*  
- *Logistic Regression*  

---

## 🚀 Steps Performed  
1. *Load Dataset* using sklearn.datasets.load_iris()  
2. *Split data* into training and testing sets (80-20)  
3. *Standardize features* using StandardScaler  
4. *Train Models*:  
   - KNN Classifier (n_neighbors=5)  
   - Logistic Regression (max_iter=200)  
5. *Evaluate Models* using:  
   - Accuracy Score  
   - Confusion Matrix (heatmap)  
   - Classification Report (precision, recall, f1-score)  

---

## 📊 Results  
- Both KNN and Logistic Regression achieve *95–100% accuracy* on the test set.  
- Confusion matrix shows correct classification for all 3 iris species.  

---
