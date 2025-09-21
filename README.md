# Store Sales Forecasting using Deep Learning

This repository contains the code and resources for a deep learning project focused on forecasting weekly sales for various store departments. This project utilizes historical sales data to build and train a Long Short-Term Memory (LSTM) neural network to predict future sales.

## Project Overview

The primary goal of this project is to predict weekly sales for individual store-department combinations. The model is built using historical data that includes information about stores, departments, weekly sales, and external factors like holidays, temperature, fuel prices, and economic indicators.

## Dataset

The dataset used in this project is the Walmart Recruiting - Store Sales Forecasting dataset from Kaggle. It is composed of the following files:

* **`train.csv`**: Contains the historical training data, which includes Store, Dept, Date, Weekly\_Sales, and IsHoliday.
* **`features.csv`**: Contains additional data related to the store, department, and regional activity for the given dates.
* **`stores.csv`**: Contains anonymized information about the 45 stores, indicating the type and size of each store.

## Methodology

The project follows these key steps:

1.  **Exploratory Data Analysis (EDA)**: Initial analysis of the dataset to understand the features, distributions, and relationships between variables.
2.  **Data Preprocessing**:
    * Merging the different data files into a single DataFrame.
    * Handling missing values in the `MarkDown` columns.
    * Converting the `Date` column to a datetime format.
    * Feature engineering to extract relevant time-based features from the date.
3.  **Model Building**:
    * An LSTM-based model is constructed using TensorFlow and Keras.
    * The model architecture is designed to handle time-series data and capture temporal dependencies.
4.  **Model Training and Evaluation**:
    * The model is trained on the preprocessed data.
    * The performance of the model is evaluated using metrics such as Mean Squared Error (MSE) and Mean Absolute Error (MAE).

## Technologies and Libraries Used

* **Python**
* **Pandas**: For data manipulation and analysis.
* **NumPy**: For numerical operations.
* **Matplotlib & Seaborn**: For data visualization.
* **Scikit-learn**: For data preprocessing and evaluation metrics.
* **TensorFlow & Keras**: For building and training the deep learning model.

## How to Use

To run this project, you will need to have Python and the above-mentioned libraries installed.

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/your-repository-name.git](https://github.com/your-username/your-repository-name.git)
    ```
2.  **Install the dependencies:**
    ```bash
    pip install pandas numpy matplotlib seaborn scikit-learn tensorflow
    ```
3.  **Run the Jupyter Notebook:**
    Open and run the `GSLC_NO2_untill_END.ipynb` notebook in a Jupyter environment.

## Results

The LSTM model was trained to forecast weekly sales. The results of this project serve as a practical application of deep learning for time-series forecasting in a retail context. While the model shows predictive capabilities, there is room for improvement and further optimization. This project is a great learning experience and a solid foundation for more advanced forecasting models.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
