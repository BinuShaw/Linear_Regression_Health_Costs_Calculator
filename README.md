#  Linear Regression Health Costs Calculator

This project predicts **health insurance costs** using a **linear regression model** implemented in **TensorFlow**. Built in a Google Colab notebook, it walks through:

- Data preprocessing (encoding, normalization, train-test split)
- Building and training a neural network-based regression model
- Evaluating performance with MAE and MSE
- Visualizing results to assess model reliability

---

##  Project Highlights

- **Built in Colab** using the shared notebook at:
  https://colab.research.google.com/drive/1pLHX0bDIEVHInr8b9aVpPsimJuuIf9NJ?usp=sharing

- Uses the `insurance.csv` dataset from freeCodeCamp's health-costs project.

- Handles categorical variables:
  - `sex`, `smoker`, `region` transformed via encoding (e.g., mapping or factorization).

- Utilizes TensorFlow’s **Normalization layer** and **Sequential API** for regression with multiple hidden layers and dropout.

- Compiled with:
  - **Loss:** Mean Absolute Error (`mae`)
  - **Metrics:** `mae`, `mse`

- Evaluates performance on a test set, checking if MAE is below the threshold of **3500** to pass the challenge.

---

##  Folder Structure

health-costs-calculator/
├── Insurance_Linear_Regression.ipynb # Colab notebook with full implementation
├── README.md # Project overview (this file)
└── requirements.txt # Required dependencies

---

##  Quick Instructions

1. **Clone the repo** or open the notebook from the Colab link above.  
2. If running locally, install dependencies:  
   ```bash
   pip install -r requirements.txt
