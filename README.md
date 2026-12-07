```markdown
# Network Intrusion Detection System (UNSW-NB15)

This repository contains an end-to-end Machine Learning pipeline and a web-based demonstration interface for detecting network intrusions using the UNSW-NB15 dataset. The system preprocessing handles large-scale network logging data, extracts key features, trains multiple classifier models (such as Random Forest, Gradient Boosting, SVM, and Logistic Regression), and deploys the optimized model using a Gradio web application.

## 🚀 Project Overview

- **Data Source**: UNSW-NB15 Dataset (consisting of raw network connection logs, event classifications, and ground truth files).
- **Data Engine**: Processed 2.5 million+ records, handled missing values, corrected feature alignments, and extracted critical communication indicators.
- **Feature Engineering & Selection**: Implemented Random Forest feature selection to isolate the top 10 most impactful features from the raw input to minimize training footprints and latency.
- **Optimized Model**: Trained a tuned **Gradient Boosting Classifier** achieving an outstanding **F1-Score (~0.87)** and **AUC-ROC (~0.97)** on the test set with no data leakage.
- **Interactive Interface**: Powered by **Gradio**, providing security analysts with live predictions, confidence levels, rule-based traffic anomaly classifications, and preset demo behaviors (Normal vs Attack scenarios).

## 🛠️ Tech Stack

- **Python 3.x**
- **Machine Learning**: `scikit-learn`, `xgboost`, `lightgbm`, `optuna`
- **Data Processing**: `pandas`, `numpy`
- **Interface**: `gradio`
- **Serialization**: `joblib`
- **Visualization**: `matplotlib`, `seaborn`

## 📁 Key Files
- `UNSW_NB15_Merged_Labeled.csv` - The consolidated dataset featuring corrected labels.
- `unsw_nb15_intrusion_detection_model.pkl` - Serialized model and preprocessors for deployment.
- `model_performance_report.json` - Comprehensive performance breakdown metrics of the final optimized model.

## 💻 Getting Started / Installation

Clone the repository and install the dependencies:

```bash
git clone https://github.com/your-username/unsw-nb15-ids.git
cd unsw-nb15-ids
pip install -r requirements.txt
```

*If you do not have a `requirements.txt` file yet, you can install the essentials manually:* 
```bash
pip install pandas numpy scikit-learn joblib gradio matplotlib seaborn
```

## 🖥️ Running the Gradio Web App
To initiate the local server and start testing network logs for anomalies, run:
```python
# Run inside your python environment or Colab notebook cell
python app.py
```
Once launched, navigate to the local host URL or use the generated public share link provided in the console to inspect incoming packet streams.

## 📊 Model Evaluation Summary
| Model | Accuracy | Precision | Recall | F1-Score | AUC-ROC | MCC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Gradient Boosting** | **84.1%** | **78.2%** | **98.7%** | **87.2%** | **97.4%** | **0.701** |

*The extremely high recall rates ensure that critical attacks are successfully flagged, with robust confidence parameters designed to filter false alerts.* 
```
