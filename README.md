# Learn Probability Density Functions using Roll-Number-Parameterized Non-Linear Model

## 1. Project Overview
This project focuses on analyzing the distribution of Nitrogen Dioxide (NO2) levels using data from the India Air Quality dataset. The core objective is to apply a specific non-linear transformation to the feature set—parameterized by a unique university roll number—and subsequently estimate the parameters of a Probability Density Function (PDF) that best fits the transformed data.

The project demonstrates skills in data preprocessing, mathematical modeling, and non-linear curve fitting using Python.

## 2. Author Information
* **Name:** Pranav Vaish
* **Roll Number:** 102303194
* **LinkedIn:** [LinkedIn](https://www.linkedin.com/in/pranavvaish20/)

## 3. Data Source
The analysis uses the **India Air Quality Data** hosted on Kaggle.
* **Dataset Link:** [India Air Quality Data](https://www.kaggle.com/datasets/shrutibhargava94/india-air-quality-data)
* **Feature Selected:** `NO2` (Nitrogen Dioxide)

## 4. Methodology

### Step 1: Feature Transformation
The raw feature $x$ (NO2) is transformed into a new variable $z$ using a roll-number-based non-linear equation:

$$z = T_r(x) = x + a_r \sin(b_r x)$$

Where the coefficients are derived from the Roll Number ($r = 102303194$):
* $a_r = 0.05 \times (r \mod 7)$
* $b_r = 0.3 \times ((r \mod 5) + 1)$

### Step 2: Probability Density Function Estimation
We model the probability density of the transformed variable $z$ using the following function:

$$\hat{p}(z) = c \cdot e^{-\lambda(z-\mu)^2}$$

The objective is to learn the optimal values for:
* **$c$**: The amplitude/scaling factor.
* **$\lambda$ (Lambda)**: The shape/spread parameter.
* **$\mu$ (Mu)**: The mean/location parameter.

## 5. Implementation Details
The solution is implemented in a **Jupyter Notebook** (`.ipynb`) utilizing the following libraries:
* **Pandas:** Data ingestion and cleaning (handling missing values).
* **NumPy:** Numerical operations for the transformation function $T_r(x)$.
* **Matplotlib:** Visualization of the empirical data histogram vs. the learned PDF.
* **SciPy (`curve_fit`):** Optimization algorithm used to minimize the error between the theoretical PDF and the observed data distribution.

## 6. Results

### Learned Parameters
The optimization algorithm converged with the following parameters for Roll Number **102303194**:

| Parameter | Learned Value |
| :--- | :--- |
| **c** | `0.031985` |
| **λ (lambda)** | `0.003416` |
| **μ (mu)** | `19.742335` |

### Visualization
The plot below displays the histogram of the transformed data (blue bars) and the red curve represents the learned Probability Density Function.

![PDF Estimation Plot](output.png)

## 7. How to Run
1.  **Prerequisites:** Python 3.x installed with the following libraries:
    ```bash
    pip install pandas numpy matplotlib scipy
    ```
2.  **Dataset:** Download `data.csv` from the source link and place it in the root directory.
3.  **Execution:** Open the Jupyter Notebook (`.ipynb` file) and run all cells sequentially to generate the results and the plot.