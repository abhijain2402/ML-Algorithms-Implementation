# Machine Learning Algorithms Collection 🤖

**A comprehensive collection of machine learning projects implementing various supervised and unsupervised learning algorithms using Python, scikit-learn, and Jupyter notebooks.**

---

## 🔍 Project Overview

This repository serves as a learning resource and reference for machine learning enthusiasts. It covers a wide range of algorithms from basic to advanced, with practical implementations on real datasets. Each algorithm is demonstrated through Jupyter notebooks with step-by-step explanations, data analysis, model training, and evaluation.

## 📁 Repository Structure

### Supervised Learning Algorithms
- **Linear Regression** (`supervised_ML/Linear_regression/`)
  - House price prediction
  - Insurance data analysis
- **Logistic Regression** (`supervised_ML/Logistic_regression/`)
  - Employee turnover prediction
  - Heart disease classification
- **K-Nearest Neighbors (KNN)** (`supervised_ML/KNN/`)
  - Heart disease classification with cross-validation
- **Decision Trees** (`supervised_ML/Decision_Tree/`)
  - E-commerce analysis
- **Random Forest** (`supervised_ML/Random_Forest/`)
  - Ensemble learning implementation
- **Support Vector Machines (SVM)** (`supervised_ML/SVM/`)
  - Classification and regression
- **Naive Bayes** (`supervised_ML/naive_bayes/`)
  - Heart disease classification
- **AdaBoost** (`supervised_ML/Ada_Boost/`)
  - Adaptive boosting implementation
- **Gradient Boosting** (`supervised_ML/Gradiend_Boosting_Regressor/`)
  - Regression and classification
- **XGBoost** (`supervised_ML/XG_boost/`)
  - Extreme gradient boosting
- **Ensemble Methods** (`supervised_ML/voting/`, `supervised_ML/hetrogenious/`)
  - Voting classifiers and stacking

### Unsupervised Learning Algorithms
- **K-Means Clustering** (`Unsupervised Learning/`)
  - Iris dataset clustering
- **Hierarchical Clustering** (`Unsupervised Learning/`)
- **DBSCAN** (`Unsupervised Learning/`)
- **Principal Component Analysis (PCA)** (`Unsupervised Learning/`)
- **Isolation Forest** (`Unsupervised Learning/`)
  - Anomaly detection
- **Local Outlier Factor (LOF)** (`Unsupervised Learning/`)

## 🔧 Requirements

- Python 3.8+
- Jupyter Notebook or JupyterLab
- Required packages (install via pip):
  - pandas
  - numpy
  - scikit-learn
  - matplotlib
  - seaborn
  - xgboost (for XGBoost projects)

### Quick Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/machine-learning-algorithms.git
cd machine-learning-algorithms
```

2. Create a virtual environment:
```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate
```

3. Install dependencies:
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyterlab xgboost
```

Some individual projects have their own `requirements.txt` files for specific dependencies.

## ▶️ Usage

1. Activate your virtual environment
2. Launch Jupyter:
```bash
jupyter lab
# or
jupyter notebook
```

3. Navigate to any algorithm folder and open the `.ipynb` notebook
4. Run cells sequentially to follow the implementation

Each notebook includes:
- Data loading and exploration
- Preprocessing steps
- Model implementation
- Evaluation metrics
- Visualizations

## 📊 Datasets

Datasets are included within their respective project folders:
- Iris flower dataset
- Heart disease dataset
- House price data
- Insurance data
- E-commerce data
- Thyroid dataset
- Employee turnover data

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Add new algorithm implementations
- Improve existing code
- Add more datasets
- Enhance documentation
- Fix bugs

Please create a pull request with a clear description of your changes.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Contact

If you have any questions or suggestions, feel free to open an issue or reach out!

---

*Happy Learning! 🚀*