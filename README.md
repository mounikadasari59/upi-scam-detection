
# UPI Scam Message Detection Using Machine Learning

## Project Overview

This project detects potentially fraudulent UPI scam messages using Machine Learning. It uses TF-IDF text feature extraction and Logistic Regression to classify messages as Legitimate or Potential Scam.

The application is developed using Python, Streamlit and FastAPI. It provides scam risk analysis and is deployed on Render.

 ## Objectives

- To identify potentially fraudulent UPI messages.
- To classify messages as Legitimate or Potential Scam.
- To detect suspicious words and patterns in messages.
- To help users become aware of UPI-related scams.
- To provide a simple and user-friendly detection system.

  ## Software Requirements

### Hardware Requirements
- Computer or Laptop
- Minimum 4 GB RAM
- Internet Connection

### Software Requirements
- Windows Operating System
- Python 3.x
- Visual Studio Code
- Google Chrome or any web browser

### Python Libraries
- Pandas
- Scikit-learn
- Streamlit
- FastAPI
- Uvicorn
- Joblib
  
## Project Structure
```text
upi-scam-detection/
├── app.py                 # Application and prediction endpoint
├── train.py               # Trains and evaluates the ML model
├── scam_messages.csv      # Dataset used for training
├── scam_model.pkl         # Trained machine learning model
├── requirements.txt       # Required Python libraries
└── README.md              # Project documentation
```

## Step 1 — Prepare Your Dataset

The project uses `scam_messages.csv` as its training dataset.

The dataset contains text messages with labels identifying them as Legitimate or Scam. It includes different scam categories and messages in multiple languages, including English, Hindi and Telugu.

Make sure the CSV file is available in the project folder before training.

## Step 2 — Prepare the Project on Your Computer

1. Open the project folder in VS Code.
2. Check that `app.py`, `train.py`, `scam_messages.csv`, and `requirements.txt` are present.
3. Open Terminal in VS Code at the project folder.

## Step 3 — Install Dependencies and Train the Model

Windows PowerShell:

```powershell
pip install -r requirements.txt
python train.py
```

Successful training creates or updates the trained model file:

`scam_model.pkl`

The training script also evaluates the model using the available test data.

**Model Evaluation:** The previously reported accuracy was 97.14%, obtained on a small test set of 35 messages. Actual performance depends on the dataset and test split.

## Step 4 — Run and Test the Application

Run the FastAPI application using:

```powershell
python -m uvicorn app:app --reload
```

Open the API documentation in your browser:

`http://127.0.0.1:8000/docs`

Use the available API endpoint to enter a message and check its prediction.

To run the Streamlit interface, use:

```powershell
streamlit run app.py
```

Use the command only if your `app.py` contains the Streamlit interface; otherwise run the actual Streamlit file.

## Dataset Details

- Dataset File: scam_messages.csv
- Data Type: Text Messages
- Languages: English, Hindi and Telugu
- Labels: Legitimate and Scam
- Purpose: Used to train and evaluate the Machine Learning model for UPI scam message detection.

  ## Expected Output

- The application accepts a text message as input.
- The Machine Learning model analyses the message.
- It predicts whether the message is Legitimate or Potential Scam.
- It displays the prediction and risk level.
- This helps users identify suspicious UPI scam messages.

## Files Used in the Project

- `app.py`: Handles application functionality and message predictions.
- `train.py`: Trains and evaluates the machine learning model.
- `scam_messages.csv`: Contains the message dataset.
- `scam_model.pkl`: Stores the trained machine learning model.
- `requirements.txt`: Lists the required Python libraries.

## Features

- Detects potentially fraudulent UPI messages.
- Classifies messages as Legitimate or Potential Scam.
- Displays scam risk levels.
- Supports messages in multiple languages.
- Provides a simple application interface.

## Machine Learning Algorithms and Techniques

- TF-IDF Vectorization
- Logistic Regression
- Text Classification

## Technologies Used

- Python
- Machine Learning
- Scikit-learn
- Pandas
- TF-IDF Vectorizer
- Logistic Regression
- Streamlit
- FastAPI
- Render

## Live Deployment

The application is deployed on Render.

**Live Demo:** https://upi-scam-detection1.onrender.com

## Author

MCA Student Project

**Project Title:** UPI Scam Message Detection Using Machine Learning

## Team Member Details

**Project Type:** Individual Project

**Student Name:** Mounika Dasari

**Course:** Master of Computer Applications (MCA)

**Project Title:** UPI Scam Message Detection Using Machine Learning
