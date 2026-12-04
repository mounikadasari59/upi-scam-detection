# UPI Scam Message Detection Using Machine Learning

## Project Overview
This project detects potentially fraudulent UPI scam messages using Machine Learning.

It analyzes the entered message and predicts whether it is Legitimate or a Potential Scam.

## Technologies Used
- Python
- Machine Learning
- Scikit-learn
- TF-IDF Vectorizer
- Logistic Regression
- FastAPI
- Streamlit
## Project Files
- app.py – Application code
- train.py – Model training code
- scam_messages.csv – Dataset
- scam_model.pkl – Trained model
- requirements.txt – Required libraries

## Live Demo
https://upi-scam-detection1.onrender.com

## How to Run
1. Install dependencies:
   pip install -r requirements.txt

2. Train the model:
   python train.py

3. Run the application:
   python -m uvicorn app:app --reload

## Author
MCA Student Project
