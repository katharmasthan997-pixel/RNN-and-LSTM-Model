# Household Power Consumption Prediction using RNN and LSTM

## 📌 Project Overview

This project focuses on predicting household electricity consumption using Recurrent Neural Networks (RNN) and Long Short-Term Memory (LSTM) models.

The objective is to analyze historical household power consumption data and build deep learning models capable of learning sequential patterns from time-series data.

Both models are trained and evaluated using the same dataset to compare their prediction performance.

## 🎯 Objectives

- Perform data preprocessing and cleaning.
- Handle missing values in the dataset.
- Apply MinMaxScaler for feature normalization.
- Create time-series sequences using a 40-time-step window.
- Build and train a Simple RNN model.
- Build and train an LSTM model.
- Compare both models using Mean Squared Error (MSE).
- Visualize actual vs predicted electricity consumption.

## 📂 Dataset

**Dataset:** Individual Household Electric Power Consumption

The dataset contains household electricity consumption measurements collected at one-minute intervals.

**Dataset size:**
- Total records: 2,075,259
- Total columns: 9
- Training data: 80%
- Testing data: 20%

**Target variable:** `Global_active_power`

The target variable represents the global active power consumed by the household.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- TensorFlow
- Keras
- Jupyter Notebook

## ⚙️ Project Workflow

### 1. Data Preparation
- Loaded the household power consumption dataset.
- Identified missing values represented by `?`.
- Replaced missing values with NaN.
- Converted columns into numeric data types.
- Handled missing values using median imputation.
- Removed Date and Time columns.
- Split the dataset into 80% training and 20% testing data.

### 2. Data Preprocessing
- Selected `Global_active_power` as the target variable.
- Applied MinMaxScaler with a range of 0 to 1.
- Created sequential data using a 40-time-step window.
- Reshaped the input into a 3D format required by RNN and LSTM models.

### 3. RNN Model Development

Built a Simple RNN architecture using:
- 4 SimpleRNN layers.
- 50 units in each recurrent layer.
- Tanh activation function.
- Dropout layers with a rate of 0.2.
- Dense output layer with 1 neuron.
- Adam optimizer.
- Mean Squared Error loss function.

**Training Configuration:**
- Epochs: 5
- Batch Size: 32

### 4. LSTM Model Development

Built an LSTM architecture using:
- 4 LSTM layers.
- 50 units in each recurrent layer.
- Tanh activation function.
- Dropout layers with a rate of 0.2.
- Dense output layer with 1 neuron.
- Adam optimizer.
- Mean Squared Error loss function.

**Training Configuration:**
- Epochs: 5
- Batch Size: 30

### 5. Model Evaluation

Evaluated both models using Mean Squared Error (MSE).

Visualized actual and predicted electricity consumption values using Matplotlib.

## 📊 Model Performance Comparison

| Model | Test Loss (MSE) |
|---|---:|
| Simple RNN | 0.000511 |
| LSTM | 0.000339 |

**Result:**

The LSTM model achieved a lower test loss of 0.000339 compared to the Simple RNN model's 0.000511.

This indicates that the LSTM model performed better on this time-series prediction task based on the evaluated MSE.

## 📈 Visualization

The project includes:
- Actual vs Predicted Power Consumption using RNN.
- Actual vs Predicted Power Consumption using LSTM.

These visualizations help compare how closely each model follows the actual household electricity consumption patterns.

## 📁 Repository Structure

```text
RNN-and-LSTM-Time-Series-Prediction/
│
├── RNN_and_LSTM_Model_.ipynb
├── README.md
└── Dataset/
    └── household_power_consumption.zip
```

*The dataset folder is optional if you provide instructions for downloading the dataset separately.*

## 🚀 How to Run the Project

**Step 1: Clone the repository**

```bash
git clone https://github.com/your-username/your-repository-name.git
```

**Step 2: Install the required libraries**

```bash
pip install pandas numpy matplotlib scikit-learn tensorflow jupyter
```

**Step 3: Open Jupyter Notebook**

```bash
jupyter notebook
```

**Step 4:** Open `RNN_and_LSTM_Model_.ipynb`.

**Step 5:** Update the dataset file path in the notebook according to your local system.

**Step 6:** Run the notebook cells sequentially.

## 💡 Key Learnings

- Understanding time-series forecasting.
- Handling missing values in large datasets.
- Applying MinMaxScaler for normalization.
- Creating sequential input data using sliding windows.
- Understanding Simple RNN and LSTM architectures.
- Training deep learning models using TensorFlow and Keras.
- Evaluating models using Mean Squared Error.
- Comparing recurrent neural network architectures.

## 👨‍💻 Author

**Kathar Masthan**

Aspiring Data Scientist | Machine Learning | Deep Learning | Python

GitHub: [katharmasthan997-pixel](https://github.com/katharmasthan997-pixel)

---

⭐ If you find this project useful, feel free to explore the repository!
