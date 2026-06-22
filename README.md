# 🌱 Plantify - AI Powered Smart Agriculture Platform

Plantify is an AI-powered agriculture platform designed to assist farmers and agricultural enthusiasts in making data-driven decisions. The platform combines Machine Learning, Deep Learning, and real-time weather information to provide intelligent crop recommendations, fertilizer suggestions, and plant disease detection.

## 🚀 Features

### 🌾 Crop Recommendation System

* Recommends the most suitable crop based on:

  * Nitrogen (N)
  * Phosphorous (P)
  * Potassium (K)
  * Soil pH
  * Rainfall
  * Temperature
  * Humidity
* Integrates real-time weather information using the OpenWeather API.
* Powered by Machine Learning models trained on agricultural datasets.

### 🧪 Fertilizer Recommendation System

* Analyzes soil nutrient levels.
* Detects nutrient deficiencies or excesses.
* Provides fertilizer and soil improvement suggestions.

### 🍃 Plant Disease Detection

* Upload a leaf image and receive instant disease predictions.
* Deep Learning based image classification using ResNet9.
* Displays prediction confidence and disease-specific recommendations.

### 🔐 User Authentication

* Secure user registration and login.
* Password hashing for enhanced security.
* Session management using Flask-Login.

---

## 🏗️ System Architecture

User Input → Flask Backend → ML/DL Models → Prediction Engine → Result Dashboard

### Crop Recommendation Pipeline

User Inputs + Weather Data → Random Forest Model → Crop Recommendation

### Disease Detection Pipeline

Leaf Image → Image Preprocessing → ResNet9 Model → Disease Prediction

### Fertilizer Recommendation Pipeline

Soil Parameters → Nutrient Analysis Logic → Fertilizer Suggestion

---

## 🛠️ Tech Stack

### Frontend

* HTML5
* CSS3
* Bootstrap
* JavaScript

### Backend

* Flask
* Flask-Login
* SQLite

### Machine Learning

* Scikit-learn
* Random Forest
* Decision Tree
* SVM
* Naive Bayes

### Deep Learning

* PyTorch
* ResNet9

### Data Processing

* NumPy
* Pandas

### APIs

* OpenWeather API

---

## 📂 Project Structure

```text
Plantify/
│
├── app/
│   ├── templates/
│   ├── static/
│   ├── models/
│   ├── utils/
│   └── app.py
│
├── models/
├── notebooks/
├── Data-processed/
├── Data-raw/
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/Neha103607/Plantify.git
cd Plantify
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

Windows:

```bash
venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Application

```bash
python -m app.app
```

Application will be available at:

```text
http://127.0.0.1:5002
```

---

## 🎯 Future Enhancements

* AI-powered chatbot for farmers
* Multi-language support
* Crop yield prediction
* Mobile application
* Advanced disease treatment recommendations
* Cloud deployment and scalability improvements

---

## 👩‍💻 Author

**Neha Kumari**

B.Tech (Computer Science with Data Science)
Bhagwan Parshuram Institute of Technology (GGSIPU)

---

## ⭐ Project Highlights

* End-to-End Full Stack ML Application
* Real-Time Weather Integration
* Deep Learning Based Disease Detection
* Secure Authentication System
* Production-Oriented Project Structure
* Practical Agricultural Decision Support System

