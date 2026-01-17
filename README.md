# 🌧️ Australian Weather Rainfall Prediction

A machine learning project that predicts whether it will rain tomorrow based on today's weather conditions using Australian weather data from 2008-2017.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-green.svg)
![Status](https://img.shields.io/badge/Status-Complete-success.svg)

## 📊 Project Overview

This project builds and compares multiple classification models to predict rainfall in Australia. The goal is to classify whether it will rain tomorrow (`RainTomorrow`) based on various weather metrics collected today.

**Key Highlights:**
- 🎯 Binary Classification Problem (Rain: Yes/No)
- 📈 Multiple ML Algorithms Compared
- 🔍 Comprehensive Data Preprocessing
- 📊 Model Performance Evaluation
- 🧪 10+ years of weather data

## 🗂️ Dataset

**Source:** Australian Government's Bureau of Meteorology  
**Data Range:** 2008 - 2017  
**Records:** ~145,000 daily weather observations  
**Features:** 23 weather metrics

### Key Features:
- **Temperature:** MinTemp, MaxTemp, Temp9am, Temp3pm
- **Rainfall:** Rainfall amount, RainToday
- **Wind:** WindGustDir, WindGustSpeed, WindSpeed9am/3pm
- **Humidity:** Humidity9am, Humidity3pm
- **Pressure:** Pressure9am, Pressure3pm
- **Cloud Cover:** Cloud9am, Cloud3pm
- **Target Variable:** RainTomorrow (Yes/No)

## 🛠️ Technologies Used

- **Python 3.8+**
- **Libraries:**
  - `pandas` - Data manipulation
  - `numpy` - Numerical computing
  - `matplotlib` & `seaborn` - Data visualization
  - `scikit-learn` - Machine learning models
  - `jupyter` - Interactive development

## 🧠 Machine Learning Models

The project implements and compares multiple classification algorithms:

1. **Logistic Regression**
2. **K-Nearest Neighbors (KNN)**
3. **Decision Trees**
4. **Support Vector Machine (SVM)**
5. **Random Forest** (and other ensemble methods)

## 📁 Project Structure

```
rainfall-prediction/
│
├── FinalProject_AUSWeather.ipynb    # Main Jupyter notebook
├── README.md                         # Project documentation
├── requirements.txt                  # Python dependencies
├── .gitignore                        # Git ignore file
└── data/                             # Dataset folder (if applicable)
```

## 🚀 Getting Started

### Prerequisites
- Python 3.8 or higher
- Jupyter Notebook or JupyterLab

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/rainfall-prediction.git
   cd rainfall-prediction
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook FinalProject_AUSWeather.ipynb
   ```

## 📊 Workflow

1. **Data Loading & Exploration**
   - Load the Australian weather dataset
   - Perform exploratory data analysis (EDA)
   - Visualize feature distributions

2. **Data Preprocessing**
   - Handle missing values
   - Feature scaling (normalization)
   - One-hot encoding for categorical variables
   - Train-test split

3. **Model Training**
   - Train multiple classification models
   - Tune hyperparameters
   - Cross-validation

4. **Model Evaluation**
   - Accuracy scores
   - Confusion matrices
   - Precision, Recall, F1-Score
   - ROC curves and AUC

5. **Results & Comparison**
   - Compare model performances
   - Select the best model
   - Draw conclusions

## 📈 Results

| Model | Accuracy | Precision | Recall | F1-Score |
|-------|----------|-----------|--------|----------|
| Logistic Regression | XX% | XX% | XX% | XX% |
| KNN | XX% | XX% | XX% | XX% |
| Decision Tree | XX% | XX% | XX% | XX% |
| SVM | XX% | XX% | XX% | XX% |
| Random Forest | XX% | XX% | XX% | XX% |

*Note: Fill in actual results after running the notebook*

## 🎯 Key Insights

- Feature importance analysis reveals which weather metrics most strongly predict rainfall
- Model comparison shows [best model] performs best with XX% accuracy
- The project demonstrates practical application of classification algorithms

## 🔮 Future Improvements

- [ ] Add more recent weather data (post-2017)
- [ ] Implement deep learning models (Neural Networks)
- [ ] Create a web app for real-time predictions
- [ ] Add geographic visualization of rainfall patterns
- [ ] Feature engineering for better predictions
- [ ] Deploy model using Flask/FastAPI

## 📚 Learning Outcomes

Through this project, I gained hands-on experience with:
- End-to-end machine learning pipeline
- Data preprocessing and feature engineering
- Multiple classification algorithms
- Model evaluation and comparison
- Real-world data challenges (missing values, imbalanced classes)

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## 📝 License

This project is licensed under the MIT License.

## 👤 Author

**Your Name**
- GitHub: [@YOUR_USERNAME](https://github.com/YOUR_USERNAME)
- LinkedIn: [Your LinkedIn](https://linkedin.com/in/YOUR_PROFILE)

## 🙏 Acknowledgments

- Australian Bureau of Meteorology for the dataset
- Kaggle for hosting the dataset
- IBM Developer Skills Network for project inspiration

---

⭐ **If you found this project helpful, please give it a star!** ⭐
