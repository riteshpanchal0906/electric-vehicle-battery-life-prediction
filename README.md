# Electric Vehicle Battery Life Prediction 🔋⚡

A Deep Learning project that predicts the remaining life/health of an Electric Vehicle (EV) battery using a neural network built with Keras/TensorFlow.

## 📌 About

This project uses a trained deep learning model to predict EV battery life based on various battery and usage parameters. A Streamlit web app is used to take user input and display predictions in real time.

## 🛠️ Tech Stack

- Python
- TensorFlow / Keras
- Streamlit
- Scikit-learn (StandardScaler, LabelEncoder)
- NumPy, Pandas

## 📂 Project Structure

```
Electric Vehicle Battery Life Prediction/
│
├── app.py                                    # Streamlit application
├── battery_life_model.h5                     # Trained Keras model
├── battery_life_model.pkl                    # Trained model (pickle format)
├── scaler.pkl                                 # Feature scaler
├── label_encoder.pkl                          # Label encoder for categorical features
├── electric_battery_life_prediction.ipynb     # Model training notebook
└── metadata.csv                                # Dataset
```

## 🚀 How to Run

1. Clone the repository
```bash
git clone https://github.com/riteshpanchal0906/electric-vehicle-battery-life-prediction.git
cd electric-vehicle-battery-life-prediction
```

2. Install dependencies
```bash
pip install -r requirements.txt
```

3. Run the app
```bash
streamlit run app.py
```

4. Open in browser
```
http://localhost:8501
```

## 📊 Dataset

The model is trained on EV battery metadata, using features such as usage patterns, charge cycles, and other battery health indicators to predict remaining battery life.

## ✨ Output

The app takes battery/vehicle usage parameters as input and predicts:
- **Estimated Battery Life** 🔋

## 🙋‍♂️ Author

**Ritesh Panchal**
[GitHub](https://github.com/riteshpanchal0906)
