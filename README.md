# 📈 Sales Prediction using Machine Learning

> A Machine Learning based sales prediction system developed to forecast product sales using Linear Regression with data preprocessing, correlation analysis, and performance evaluation techniques.

---

# 📑 Table of Contents

- [Project Title](#project-title)
- [Brief One Line Summary](#brief-one-line-summary)
- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Dataset](#dataset)
- [Tools and Technologies](#tools-and-technologies)
- [Methods](#methods)
- [Key Insights](#key-insights)
- [Model Workflow & Output](#model-workflow--output)
- [Project Structure](#project-structure)
- [How to Run this Project?](#how-to-run-this-project)
- [Results & Conclusion](#results--conclusion)
- [Future Work](#future-work)
- [Author & Contact](#author--contact)

---

<h2 id="project-title">📌 Project Title</h2>

# Sales Prediction using Machine Learning

---

<h2 id="brief-one-line-summary">📝 Brief One Line Summary</h2>

A Machine Learning based sales forecasting system developed to predict product sales using Linear Regression with advertising dataset analysis and performance evaluation.

---

<h2 id="overview">📖 Overview</h2>

This project focuses on predicting product sales using supervised Machine Learning techniques.

The system analyzes advertising expenditures across different media platforms such as TV, Radio, and Newspaper to estimate future sales performance.

The project includes:

- Data preprocessing
- Correlation analysis
- Data visualization
- Model training
- Model evaluation
- Sales prediction system

This project demonstrates how Machine Learning can help businesses forecast sales trends and optimize marketing strategies.

---

<h2 id="problem-statement">⚠️ Problem Statement</h2>

Sales forecasting is an important business problem because:

- Companies need accurate sales predictions
- Marketing budgets influence sales performance
- Manual forecasting may lead to inaccurate decisions
- Businesses require data-driven strategies

This project aims to:

- Predict future sales accurately
- Analyze advertising impact on sales
- Improve business decision-making
- Build a scalable prediction pipeline
- Evaluate model performance effectively

---

<h2 id="dataset">📂 Dataset</h2>

The dataset used in this project is an advertising sales dataset containing marketing expenditure details and corresponding sales values.

### Dataset Characteristics

- Structured tabular dataset
- Regression based Machine Learning problem
- Numerical features
- Real-world business data

### Dataset Features

The dataset contains:

- TV advertising budget
- Radio advertising budget
- Newspaper advertising budget
- Sales output

### Dataset Workflow

```text
Raw Advertising Dataset
        ↓
Data Cleaning
        ↓
Correlation Analysis
        ↓
Train-Test Split
        ↓
Model Training
        ↓
Sales Prediction
```

---

<h2 id="tools-and-technologies">🛠️ Tools and Technologies</h2>

## Programming Language

- Python

## Machine Learning Libraries

- Scikit-learn
- Pandas
- NumPy

## Visualization Libraries

- Matplotlib
- Seaborn

## Model Saving

- Joblib

## Development Tools

- Jupyter Notebook
- VS Code

---

<h2 id="methods">⚙️ Methods</h2>

## 1. Data Preprocessing

The preprocessing stage includes:

- Dataset loading
- Dataset inspection
- Null value checking
- Feature & target separation
- Train-test splitting

---

## 2. Correlation Analysis

A heatmap was used to analyze relationships between features and target variables.

### Benefits

- Identifies feature importance
- Detects strong correlations
- Improves understanding of dataset patterns

---

## 3. Machine Learning Model

### Linear Regression

- Supervised regression algorithm
- Predicts continuous numerical values
- Efficient and interpretable model
- Suitable for sales forecasting problems

---

## 4. Model Evaluation

The model was evaluated using:

- Mean Squared Error (MSE)
- R2 Score

### Evaluation Metrics

| Metric | Description |
|---|---|
| Mean Squared Error | Measures prediction error |
| R2 Score | Measures model performance accuracy |

---

## 5. Prediction System

The trained model predicts sales output based on advertising expenditures across multiple media platforms.

---

<h2 id="key-insights">📊 Key Insights</h2>

- TV advertising showed strong correlation with sales
- Linear Regression effectively modeled sales trends
- Correlation analysis improved feature understanding
- Data visualization helped identify important patterns
- Machine Learning can support business forecasting systems

---

<h2 id="model-workflow--output">🖥️ Model Workflow & Output</h2>

## Workflow

```text
Advertising Dataset
        ↓
Data Preprocessing
        ↓
Correlation Analysis
        ↓
Train-Test Split
        ↓
Linear Regression Training
        ↓
Sales Prediction
        ↓
Model Evaluation
```

---

## 📊 Data Visualization

The project includes visualizations for:

- Correlation heatmap
- Feature relationships
- Dataset analysis

---

## 📈 Model Evaluation

### Mean Squared Error (MSE)

Used to measure prediction errors between actual and predicted sales values.

---

### R2 Score

Used to measure how well the model explains the variability in sales data.

---

## 🖼️ Prediction Output

The system predicts:

- Expected sales values
- Advertising impact on sales
- Business forecasting insights

---

<h2 id="project-structure">📁 Project Structure</h2>

```bash
project/
│
├── dataset/
│   └── advertising.csv
│
├── models/
│   └── sales_prediction_model.pkl
│
├── notebooks/
│   └── model.ipynb
│
├── outputs/
│
├── images/
│
├── requirements.txt
└── README.md
```

---

<h2 id="how-to-run-this-project">🚀 How to Run this Project?</h2>

## Step 1: Clone the Repository

```bash
git clone https://github.com/yashrajmohanty03-ai/sales-prediction-ml.git

cd sales-prediction-ml
```

---

## Step 2: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

---

## Step 3: Run the Jupyter Notebook

```bash
jupyter notebook
```

Open:

```bash
model.ipynb
```

---

## Step 4: Train the Model

Run all notebook cells to:

- Preprocess data
- Analyze correlations
- Train Linear Regression model
- Evaluate model performance
- Save trained model

---

<h2 id="results--conclusion">📈 Results & Conclusion</h2>

## Results

The project successfully:

- Predicted sales values accurately
- Analyzed advertising impact on sales
- Built a regression-based prediction system
- Achieved effective model performance
- Visualized feature relationships clearly

---

## Conclusion

The Sales Prediction system demonstrated effective forecasting performance using Linear Regression techniques.

The project highlights the importance of Machine Learning and data analysis in business forecasting, marketing optimization, and sales prediction systems.

---

<h2 id="future-work">🔮 Future Work</h2>

Future enhancements include:

- Advanced regression models
- Real-time sales forecasting
- Web deployment using Flask or Streamlit
- Hyperparameter tuning
- Dashboard integration
- Cloud deployment
- Business analytics automation

---

<h2 id="author--contact">👨‍💻 Author & Contact</h2>

# Yashraj Mohanty

### Areas of Interest

- Machine Learning
- Data Science
- Business Analytics
- Artificial Intelligence
- Predictive Modeling

### Contact

- GitHub: https://github.com/yashrajmohanty03-ai
- LinkedIn: https:// linkedin.com/in/yashraj-mohanty
- Email: yashrajmohanty3@gmail.com
---

<p align="center">
⭐ If you found this project useful, consider giving it a star on GitHub!
</p>