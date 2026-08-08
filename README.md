# SMS Spam Detection using Machine Learning

## Overview
A Machine Learning project that classifies SMS messages as `ham` (normal) or `spam`.

## Technologies
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Workflow
Dataset → Cleaning → Train/Test Split → TF-IDF → Logistic Regression → Prediction → Evaluation

## Dataset
- Original messages: 5572
- Duplicates removed: 403
- Final messages: 5169
- Ham: 4825
- Spam: 747

## Model
TF-IDF was used to convert text into numerical features.

Logistic Regression was used for classification.

## Results
- Accuracy: **96.42%**
- Spam Precision: **96%**
- Spam Recall: **75%**
- Spam F1-Score: **84%**

## Confusion Matrix
- Correct Ham: 899
- Correct Spam: 98
- Ham predicted as Spam: 4
- Spam predicted as Ham: 33

## Project Structure

Task-4-ML-Model/
- spam_detection.ipynb
- spam.csv
- README.md
- requirements.txt

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook


Open spam_detection.ipynb and run the cells sequentially.

## 🚀 Future Improvements

- Improve spam recall using advanced ML models
- Try Naive Bayes, SVM and Random Forest
- Add real-time SMS prediction
- Build a simple web interface
- Use larger and more diverse datasets

Conclusion

The Logistic Regression model achieved 96.42% accuracy in classifying SMS messages as ham or spam.