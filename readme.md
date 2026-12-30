# Heart Attack Risk Prediction App

## Project Overview

The **Heart Attack Risk Prediction App** is a Machine Learning-based web application designed to estimate the likelihood of heart disease based on user-provided health parameters.

The application uses a pre-trained **Random Forest Classifier** to analyze input features and generate a prediction. It provides an interactive interface developed using Streamlit, making it easy for users to enter their health-related information and view the prediction.

## Features

- Predicts the likelihood of heart disease using a trained Machine Learning model.
- Interactive and user-friendly interface built with Streamlit.
- Uses a Random Forest Classification algorithm.
- Accepts multiple health-related input parameters.
- Provides prediction results based on user inputs.
- Integrates a pre-trained Machine Learning model into a web application.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation |
| NumPy | Numerical computations |
| Scikit-learn | Machine Learning |
| Random Forest Classifier | Prediction algorithm |
| Streamlit | Web application development |
| Pickle | Loading the trained model |

## Machine Learning Algorithm

This project uses the **Random Forest Classifier**, an ensemble Machine Learning algorithm.

Random Forest combines predictions from multiple decision trees to produce a final classification result. It can capture complex relationships between input features and target variables.

The trained model is saved as `rf_model.pkl` and loaded into the Streamlit application for making predictions.

## Project Structure

```text
Heart-Attack-Risk-Prediction-App/
│
├── app.py
├── rf_model.pkl
├── requirements.txt
└── README.md
```

## Installation and Setup

Follow these steps to run the application locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Shrinidhi44/Heart-Attack-Risk-Prediction-App.git
```

### 2. Navigate to the Project Directory

```bash
cd Heart-Attack-Risk-Prediction-App
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit Application

```bash
streamlit run app.py
```

### 5. Open the Application

Streamlit will generate a local URL in the terminal. Open that URL in your web browser to access the application.

## Application Workflow

1. Launch the Streamlit application.
2. Enter the required health-related information.
3. Submit the input values.
4. The application processes the information using the trained Random Forest model.
5. View the predicted result displayed by the application.

## Learning Outcomes

Through this project, I gained practical experience in:

- Understanding Machine Learning classification techniques.
- Implementing the Random Forest algorithm.
- Working with Scikit-learn.
- Handling and processing input features.
- Saving and loading trained Machine Learning models.
- Integrating Machine Learning models with Streamlit.
- Developing interactive Python-based web applications.

## Disclaimer

This application is developed for educational and demonstration purposes only. Its predictions are not medical diagnoses and must not be used to assess or rule out an actual heart attack. Anyone experiencing possible heart attack symptoms should seek emergency medical assistance immediately.

## Author

**Shrinidhi M Hegde**

GitHub: [Shrinidhi44](https://github.com/Shrinidhi44)

---

If you find this project interesting, feel free to explore the repository and share your feedback!
