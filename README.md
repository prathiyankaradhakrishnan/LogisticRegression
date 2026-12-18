💼 Salary Increment Prediction Using Logistic Regression

## Project Overview
This project is an educational machine learning application that predicts whether an employee may receive a salary increment based on years of experience and performance score.

The model uses **Logistic Regression** and the application is built with **Streamlit**.

## Dataset
The project notebook provides these 10 sample records:

| Experience (Years) | Performance Score | Increment |
|---:|---:|---:|
| 1 | 35 | 0 |
| 2 | 40 | 0 |
| 3 | 45 | 0 |
| 4 | 50 | 0 |
| 5 | 60 | 1 |
| 6 | 70 | 1 |
| 7 | 75 | 1 |
| 8 | 80 | 1 |
| 9 | 90 | 1 |
| 10 | 95 | 1 |

- `0` = No Increment
- `1` = Increment

## Technologies Used
- Python
- Pandas
- Matplotlib
- Scikit-learn
- Streamlit

## Project Structure
```text
Salary-Increment-Prediction/
├── salary_increment_streamlit.py
├── requirements.txt
└── README.md
```

## Run Locally

### 1. Clone this repository
```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Open the project folder
```bash
cd Salary-Increment-Prediction
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Start the Streamlit app
```bash
streamlit run salary_increment_streamlit.py
```

## How to Use
1. Open the Streamlit application.
2. Enter the employee's years of experience.
3. Select the performance score.
4. Click **Predict Increment**.
5. View the predicted class and estimated probability.

## Model Workflow
1. Create the sample dataset.
2. Separate the input features and target.
3. Split the data into 80% training and 20% testing sets using `random_state=42`.
4. Train a Logistic Regression classifier.
5. Evaluate it using accuracy and a confusion matrix.
6. Predict the result for a new employee.

## Deployment
This application can be deployed for free using [Streamlit Community Cloud](https://share.streamlit.io/).

After deployment, add your public application URL here:

**Live App:** Add your deployed Streamlit URL.

## Author
**Prathiyanka Radhakrishnan**

Student Mini-Project — Machine Learning

## Important Note
This is a small educational example based on only 10 sample records. Its predictions and evaluation metrics are not reliable for real-world salary, promotion, or HR decisions.
