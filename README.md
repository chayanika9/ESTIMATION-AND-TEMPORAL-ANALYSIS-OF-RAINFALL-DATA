Objectives

Analyze annual and seasonal rainfall trends

Detect statistically significant changes in precipitation

Estimate missing rainfall data using the Normal Ratio Method

Build ANN-based models for rainfall prediction

Evaluate model performance using RMSE and R² metrics 



🧠 Key Technical Concepts

Time-Series Analysis

Mann-Kendall Trend Test

Sen’s Slope Estimator

Artificial Neural Networks (ANN)

Multi-Layer Perceptron (MLP)

Backpropagation

Regression Analysis

Data Normalization

⚙️ Methodology
📊 Data Collection

Historical rainfall data from active stations was obtained from the National Centre for Environmental Information (NCEI) and processed using Python for analysis. 



📈 Trend Detection

Applied the non-parametric Mann-Kendall test to identify trends and used Sen’s Slope estimator to measure the magnitude of rainfall changes over time. 



🔧 Missing Data Estimation

Implemented the Normal Ratio Method to estimate missing rainfall values by leveraging long-term averages from neighboring stations. 



🤖 Neural Network Modeling

Developed ANN models using MLP architecture with training/testing splits to capture nonlinear rainfall patterns and improve prediction accuracy. 



Performance was evaluated using:

R² → Measures goodness of fit

RMSE → Indicates prediction error 



🚀 Key Results

✅ Identified significant rainfall trends across multiple stations
✅ Demonstrated ANN’s ability to model complex hydro-meteorological patterns
✅ Achieved strong correlations between observed and predicted rainfall
✅ Highlighted limitations of traditional estimation methods compared to ML approaches 



🛠️ Tech Stack

Python

MATLAB Neural Network Toolbox

Pandas / NumPy

Machine Learning Models (MLP)

Statistical Analysis
