# South Tangerang Food Price Prediction

This project aims to predict food prices in the South Tangerang region using **Deep Learning (LSTM)** methods. The main focus of this project is to compare the effectiveness of missing value handling methods between **Linear Interpolation** and **KNN Imputation** to determine which yields the best prediction accuracy.

## Description

The dataset used contains daily food price data from various markets in South Tangerang. The analysis is performed by comparing two data preprocessing scenarios for handling _missing values_:

1.  **Data Preprocessing & Imputation Comparison**:
    - Basic data cleaning.
    - **Scenario 1**: Handling _missing values_ using **Linear Interpolation**.
    - **Scenario 2**: Handling _missing values_ using **KNN Imputer**.
    - Data normalization using `MinMaxScaler`.
2.  **Modeling (Prediction)**:
    - Using the **LSTM (Long Short-Term Memory)** algorithm as the single model to predict food prices (_time series forecasting_).
    - The LSTM model is trained separately on data from Linear Interpolation and data from KNN Imputation.
3.  **Evaluation & Comparison**:
    - Comparing the performance of the LSTM model in both scenarios using evaluation metrics (MSE, MAE, RMSE, R2 Score).
    - Determining which imputation method has the best impact on the LSTM model's prediction accuracy.

## Project Structure

- `lstm_knn_linear.ipynb`: Main notebook containing all analysis, preprocessing, and modeling.
- `harga_pangan_tangsel.csv`: Dataset of food prices in South Tangerang.
- `requirements.txt`: List of required Python libraries.
- `.gitignore`: List of files and folders ignored by Git.

## Installation

Ensure you have Python installed (recommended version compatible with the environment, e.g., 3.9+).

1.  Clone this repository or download the project files.
2.  Create a _virtual environment_ (optional but recommended):
    ```bash
    python -m venv .venv
    source .venv/bin/activate  # For macOS/Linux
    # or
    # .venv\Scripts\activate   # For Windows
    ```
3.  Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```

## Usage

1.  Ensure the _virtual environment_ is active.
2.  Run Jupyter Notebook or your preferred editor:
    ```bash
    jupyter notebook
    ```
3.  Open the file `lstm_knn_linear.ipynb`.
4.  Run the cells sequentially to see the analysis process and prediction results.

## Notes

- This project uses `random seed = 42` to ensure consistent results (_reproducible_).
- It is recommended to use a Python environment version that is stable and compatible with the TensorFlow/Keras versions listed in `requirements.txt`.

## Author

[Rahmat Sugiarto](https://github.com/rahmatsugiarto)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
