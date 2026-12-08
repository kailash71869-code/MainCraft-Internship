# 🏠 House Price Prediction using Linear Regression

\<p align="center">
&#x20; \<img src="images/house-price-banner.png" alt="House Price Prediction Banner" width="100%">
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Python-3.10+-blue?logo=python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)" alt="Python">
&#x20; \<img src="[https://img.shields.io/badge/Machine%20Learning-Linear%20Regression-orange](https://img.shields.io/badge/Machine%20Learning-Linear%20Regression-orange)" alt="Machine Learning">
&#x20; \<img src="[https://img.shields.io/badge/Scikit--Learn-ML-yellow?logo=scikitlearn](https://img.shields.io/badge/Scikit--Learn-ML-yellow?logo=scikitlearn)" alt="Scikit-learn">
&#x20; \<img src="[https://img.shields.io/badge/Status-Completed-success](https://img.shields.io/badge/Status-Completed-success)" alt="Status">
\</p>

## 📌 Project Overview

House Price Prediction is a Machine Learning project that predicts house prices based on different housing-related features using **Linear Regression**.

This project uses the California Housing Dataset provided by Scikit-learn to implement a complete Machine Learning workflow, starting from data collection and exploratory data analysis to model training, prediction, and evaluation.

The main objective is to understand how a Linear Regression model learns relationships between input features and house prices and uses those relationships to predict prices for new data.

## 🎯 Objectives

- Understand the fundamentals of Machine Learning.
- Load and explore a real-world housing dataset.
- Perform Exploratory Data Analysis (EDA).
- Understand data preprocessing.
- Separate input features and target variables.
- Split data into training and testing datasets.
- Train a Linear Regression model.
- Predict house prices using new input data.
- Evaluate model performance using MAE, RMSE, and R².
- Visualize actual vs. predicted house prices.

## 🏡 Project Preview

\<p align="center">   \<img src="images/california-house.jpg" alt="California Housing" width="85%"> \</p>

## 🛠️ Technologies Used

| Technology       | Purpose                     |
| ---------------- | --------------------------- |
| Python           | Programming language        |
| Pandas           | Data manipulation           |
| NumPy            | Numerical operations        |
| Scikit-learn     | Machine Learning algorithms |
| Matplotlib       | Data visualization          |
| Seaborn          | Exploratory data analysis   |
| Jupyter Notebook | Development environment     |

## 📂 Dataset Information

**Dataset:** California Housing Dataset

**Source:** Scikit-learn

The dataset contains 20,640 records and 8 input features related to California housing districts.

### Input Features

| Feature    | Description                 |
| ---------- | --------------------------- |
| MedInc     | Median income               |
| HouseAge   | Median house age            |
| AveRooms   | Average number of rooms     |
| AveBedrms  | Average number of bedrooms  |
| Population | Population                  |
| AveOccup   | Average number of occupants |
| Latitude   | Geographic latitude         |
| Longitude  | Geographic longitude        |

**Target Variable:** `MedHouseVal`

It represents the median house value in units of $100,000.

## ⚙️ Machine Learning Workflow

\<p align="center">
&#x20; \<img src="images/ml-workflow\.png" alt="Machine Learning Workflow" width="90%">
\</p>

### 1. Data Loading

Loaded the California Housing Dataset using Scikit-learn.

### 2. Exploratory Data Analysis (EDA)

- Inspected dataset structure.
- Checked data distributions.
- Analyzed feature correlations.
- Checked missing values.
- Visualized important features.

### 3. Data Preprocessing

- Separated input features (X).
- Separated the target variable (y).
- Prepared data for model training.

### 4. Train-Test Split

Divided the dataset into:

- 80% Training Data
- 20% Testing Data

Used `train_test_split()` with `random_state=42`.

### 5. Model Training

Used the Linear Regression algorithm from Scikit-learn.

```python
model = LinearRegression()
model.fit(X_train, y_train)
```

### 6. Prediction

Generated predictions using unseen testing data.

```python
y_pred = model.predict(X_test)
```

### 7. Model Evaluation

Evaluated model performance using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

### 8. Visualization

Created an Actual vs. Predicted scatter plot to understand model performance.

## 📊 Exploratory Data Analysis

The project includes visualizations to understand the dataset and relationships between different housing features.

### Correlation Analysis



### Feature Distribution



## 📈 Model Performance

The Linear Regression model is evaluated using three important metrics.

| Metric   | Description                                           |
| -------- | ----------------------------------------------------- |
| MAE      | Average absolute prediction error                     |
| RMSE     | Root mean squared prediction error                    |
| R² Score | Measures how well the model explains target variation |

### Evaluation Results

| Metric   | Result                 |
| -------- | ---------------------- |
| MAE      | Update after execution |
| RMSE     | Update after execution |
| R² Score | Update after execution |

### Actual vs. Predicted House Prices

\<p align="center">
&#x20; \<img src="images/actual-vs-predicted.png" alt="Actual vs Predicted Graph" width="90%">
\</p>

Points closer to the diagonal reference line indicate more accurate predictions.

## 🧪 Making Predictions with New Inputs

The trained model can predict house prices using new housing information.

Example:

```python
new_house = pd.DataFrame([{
    'MedInc': 5.0,
    'HouseAge': 20,
    'AveRooms': 6.0,
    'AveBedrms': 1.0,
    'Population': 1000,
    'AveOccup': 3.0,
    'Latitude': 34.05,
    'Longitude': -118.25
}])

prediction = model.predict(new_house)

price = prediction[0] * 100000

print("Predicted House Price:", price)
```

The model returns its predicted house value in units of $100,000, which is converted into dollars for display.

## 📁 Project Structure

```text
House-Price-Prediction/
│
├── images/
│   ├── house-price-banner.png
│   ├── california-house.jpg
│   ├── ml-workflow.png
│   ├── correlation-heatmap.png
│   ├── feature-distribution.png
│   └── actual-vs-predicted.png
│
├── reports/
│   └── project_report.pdf
│
├── task1_ml_linear_regression.ipynb
├── requirements.txt
└── README.md
```

## 💻 Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project Folder

```bash
cd House-Price-Prediction
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 4: Activate the Environment

For Windows:

```bash
venv\Scripts\activate
```

### Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

Alternatively:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

### Step 6: Start Jupyter Notebook

```bash
jupyter notebook
```

Open `task1_ml_linear_regression.ipynb` and execute the cells sequentially.

## 🚀 Future Improvements

- Experiment with multiple regression algorithms.
- Perform feature engineering.
- Improve prediction accuracy through hyperparameter tuning.
- Build an interactive house price prediction web application.
- Develop a REST API using FastAPI.
- Deploy the model for real-time predictions.

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Python programming for Machine Learning.
- Data loading and manipulation using Pandas.
- Exploratory Data Analysis and visualization.
- Understanding supervised Machine Learning.
- Implementing Linear Regression.
- Training and testing Machine Learning models.
- Evaluating models using regression metrics.
- Making predictions using new input data.

## 👨‍💻 Author

**N. Kailash**

Second-Year Information Technology Student

- GitHub: [kailash71869-code](https://github.com/kailash71869-code)
- LinkedIn: [Connect with me](https://www.linkedin.com/in/n-kailash/)

## 🙏 Acknowledgement

This project was completed as part of **Artificial Intelligence & Machine Learning – Task 1**, provided by **Maincrafts Technology**.

Special thanks to the organization for providing this opportunity to learn and implement Machine Learning concepts through a practical project.

---

\<p align="center">
&#x20; \<b>⭐ If you find this project useful, please consider giving it a star!\</b>
\</p>

\<p align="center">
&#x20; Made with ❤️ using Python and Machine Learning
\</p>
