# Smart-Money(Random Forest Classifier)

## Project Overview

This project focuses on predicting short-term market direction (UP/DOWN) using derivatives market data such as price, volume, and open interest. The goal is to build a machine learning model that can identify patterns in options trading data and provide predictive insights.

## Objective

To develop a classification model that predicts whether the market will move **up (1)** or **down (0)** in the next time step based on historical trading data.

## Dataset Description

The dataset contains derivatives (options) market data with the following key features:

* **Price Data**: OPEN, HIGH, LOW, CLOSE
* **Open Interest**: OPEN_INT, CHG_IN_OI
* **Volume**: CONTRACTS
* **Time Information**: TIMESTAMP, EXPIRY_DT
* **Option Type**: CALL (CE) and PUT (PE)

## Data Processing Pipeline

### 1. Data Cleaning

* Removed unnecessary columns
* Handled missing values using forward fill
* Converted date columns to proper datetime format
* Sorted data based on timestamp

### 2. Feature Engineering

Created meaningful features such as:

* Price Change
* High-Low Difference
* Volume and OI-based features
* Time-based features (Hour, Day, Month)
* Days to Expiry
* Moving Averages (MA_5, MA_10)
* Momentum and Volatility
* Call/Put indicators
* OI-Price Signal (Smart Money Logic)

### 3. Target Creation

* Target variable created using:

  * `1` → Price goes UP
  * `0` → Price goes DOWN

## Model Used

### Random Forest Classifier

* A powerful ensemble learning method
* Works well for tabular data
* Handles non-linear relationships effectively

## Model Performance

* **Accuracy**: `0.65` (65%)

### Interpretation:

* The model correctly predicts market direction 65% of the time
* This is considered **good performance** for financial market prediction due to high noise and uncertainty

## Future Improvements

* Use advanced ML algorithms to increase its accuracy
* Implement sequence models (LSTM / Transformer)

## Tech Stack

* Python
* Pandas, NumPy
* Scikit-learn
* Matplotlib / Seaborn ( for further UI enhancements)

## Conclusion

This project demonstrates how machine learning can be applied to financial markets to extract patterns and make predictive decisions. While perfect accuracy is not achievable, the model provides meaningful insights into market behavior.

## Author
Aradhya Rasotgi
B.Tech | ML1
Krishna
B.Tech | Core
Bronika 
B.Tech | ML2
Aditya
B.Tech | ML1

## UI
We have used Streamlit for UI 
1. Ease of Use: Streamlit provides a simple and intuitive API, allowing rapid UI development with minimal code.
2. Fast Development: It enables quick prototyping and deployment of applications.
3. Python-Based: Since the problem of the project is implemented in Python, Streamlit integrates naturally without additional setup.
4.Interactive Features: Supports widgets like sliders, buttons, text inputs, and file uploads.

Real-time Updates: Automatically updates the UI when the underlying code changes.

Features
User input fields for data entry
File upload functionality 
Display of processed results in real-time
Visualization of data (charts/graphs if used)

Working of the UI
The Streamlit application runs on a local server and is accessed through a web browser. When the user interacts with the interface (e.g., entering data or clicking a button), Streamlit processes the input, executes the corresponding backend logic, and dynamically updates the output on the same page.













##We have also try to use Temporal Fusion Transformer for training complex data


# Smart-Money (Temporal Fusion Transformer)

## Project Overview

This project focuses on predicting short-term market direction (UP/DOWN) using derivatives market data. Along with traditional ML, we implemented a **Temporal Fusion Transformer (TFT)** to capture time-based dependencies and complex patterns in financial data.

## Objective

To develop a deep learning model that predicts whether the market will move **up (1)** or **down (0)** using sequential historical data.

## Dataset Description

The dataset includes:

* **Price Data**: OPEN, HIGH, LOW, CLOSE  
* **Open Interest**: OPEN_INT, CHG_IN_OI  
* **Volume**: CONTRACTS  
* **Time Info**: TIMESTAMP, EXPIRY_DT  
* Sequential nature suitable for time-series modeling  

## Data Processing Pipeline

### 1. Data Cleaning

* Handled large dataset using chunk processing  
* Removed inconsistent rows and missing values  
* Converted timestamps and sorted data  

### 2. Feature Engineering

* Price-based features (returns, volatility)  
* Moving averages and momentum indicators  
* Time-based features (hour, day, expiry gap)  
* Smart money signals using OI and price  

### 3. Sequence Preparation

* Converted data into time sequences  
* Created input windows for temporal learning  
* Normalized features for stable training  

## Model Used

### Temporal Fusion Transformer (TFT)

* Captures long-term and short-term dependencies  
* Uses attention mechanism for feature importance  
* Handles multi-variable time-series data effectively  

## Model Performance

* Achieved strong predictive performance on sequential data  
* Better pattern recognition compared to traditional models  

## Future Improvements

* Hyperparameter tuning for better accuracy  
* Integration with real-time data  
* Hybrid models combining TFT with other architectures  

## Tech Stack

* Python, Pandas, NumPy  
* PyTorch  
* Deep Learning (Transformer Architecture)  

## Conclusion

This project demonstrates the power of advanced deep learning models like TFT in financial time-series prediction, providing deeper insights into market behavior.

## Author

Aradhya Rastogi  
Krishna  
Bronika  
Aditya  




