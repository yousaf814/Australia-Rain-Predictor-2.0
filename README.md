# 🌧 **Australia Rain Predictor 2.0**
### ✅ *ML-powered Rain Prediction Web App (with Gradio UI)*

![](https://img.shields.io/badge/Machine%20Learning-CatBoost-blue)
![](https://img.shields.io/badge/Frontend-Gradio-green)
![](https://img.shields.io/badge/Accuracy-87%25-success)
![](https://img.shields.io/badge/Status-Active-brightgreen)

Australia Rain Predictor 2.0 is a machine-learning powered web app that predicts **whether it will rain tomorrow** based on simple weather inputs.

The app is efficient, user-friendly, and requires very few inputs because the model uses smart default values while maintaining high accuracy.

✅ Built with **CatBoost Classifier**  
✅ Uses real **Australian Weather dataset (WeatherAUS)**  
✅ Gradio UI with dropdowns & sliders  
✅ ~87% Accuracy

---

## 📌 **Project Files**
├── app.py # Gradio web app

├── rain_model.pkl # Trained ML model

├── label_encoders.pkl # Encoded categorical values

├── default_values.pkl # Stored default (median/mode) values

├── requirements.txt # Dependencies

└── README.md

---

## 🚀 **How It Works**

Users input:
- Location
- Min Temperature
- Max Temperature
- Humidity at 3PM
- Wind Gust Speed
- Rain Today (Yes/No)

Model returns:
✅ *"🌧️ Yes, it will rain tomorrow"*  
or  
❌ *"☀️ No, it will not rain tomorrow"*

---

## 🛠 **Installation Instructions**

### Clone repository

git clone https://github.com/yousaf814/Australia-Rain-Predictor-2.0.git
cd Australia-Rain-Predictor-2.0

## 🚀 Run the Application

### ✅ Install dependencies

pip install -r requirements.txt

### ✅ Run the app
python app.py
✅ The app will open automatically in a browser window

---

## 🧠 Tech Stack

| Component | Library |
|----------|---------|
| ML Model | **CatBoostClassifier** |
| Web UI | **Gradio** |
| Data Processing | **Pandas, NumPy** |
| Model Saving | **joblib** |

---

## 📊 Model Performance

✅ Achieved **~87% Accuracy**  
✅ Strong feature importance insights  
✅ Clean handling of missing data & categorical encoding

---

## 🌐 Deploy for Free

### ✅ 1️⃣ HuggingFace Spaces (Recommended)

Create a Space → Select **Gradio**

Upload:

✅ `app.py`  
✅ `rain_model.pkl`  
✅ `label_encoders.pkl`  
✅ `default_values.pkl`  
✅ `requirements.txt`

✅ Done — **Rain Predictor is now public! 🎉**

---

### ✅ 2️⃣ Render Deployment

- Connect GitHub repo  
- Create a **Free Web Service**  
- Start command:

python app.py
✅ Auto deployment + always online

---

## 🧪 Possible Future Improvements

✅ Add **Rain Probability** output  
✅ Support **multi-day** forecast  
✅ Add **weather charts**  
✅ Mobile **responsive UI**

---

## 🏆 Credits

**Created by :** `Yousaf Sulaiman`  
**Dataset :** `WeatherAUS`

**LinkedIn Profile :** www.linkedin.com/in/yousaf-sulaiman-4ab7212a8

⭐ If you find this useful, please **star the repository!**  
Your support encourages future work 😊

---
