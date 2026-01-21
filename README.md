# 🌿 Plant Disease Prediction using CNN

An **end-to-end Deep Learning project** that detects plant leaf diseases from images using **Convolutional Neural Networks (CNNs)**. The project is deployed as an interactive **Streamlit web application**, allowing users to upload a leaf image and instantly receive disease predictions.

---

## 🚀 Live Demo

👉 **Web App:** https://plantdiseasepredictionusingcnn-nq3un6viyxhsug8enrgsca.streamlit.app

## 📂 GitHub Repository

👉 **Source Code:** https://github.com/KrishnaJiii/Plant-Disease-Prediction-using-CNN-Updated-

---

## 📌 Project Overview

Plant diseases significantly affect agricultural productivity. Early and accurate detection can help farmers take timely action. This project uses **Computer Vision and Deep Learning** to classify plant leaf images into healthy or diseased categories.

The model is trained on the **PlantVillage dataset** and integrated into a user-friendly web interface for real-time predictions.

---

## 🧠 Key Features

* ✅ CNN-based image classification model
* ✅ Trained on PlantVillage dataset (multiple crops & diseases)
* ✅ Image preprocessing & normalization
* ✅ Model saved using **.h5 format**
* ✅ Class labels stored using pickle
* ✅ Interactive **Streamlit web app**
* ✅ Real-time image upload & prediction
* ✅ Deployed and accessible online

---

## 🛠️ Tech Stack

* **Programming Language:** Python
* **Deep Learning:** TensorFlow, Keras
* **Computer Vision:** CNN
* **Libraries:** NumPy, Matplotlib, PIL
* **Web Framework:** Streamlit
* **Model Storage:** HDF5 (.h5), Pickle
* **Version Control:** Git & Git LFS

---

## 📊 Model Performance

* **Validation Accuracy:** ~86%
* Trained with proper train-validation split
* Monitored using accuracy & loss curves

---

## 🖼️ How the App Works

1. User uploads a plant leaf image
2. Image is preprocessed (resize & normalization)
3. CNN model predicts the disease class
4. Predicted disease name is displayed on the UI

---

## 📁 Project Structure

```
plant_disease_app/
│
├── app.py                         # Streamlit application
├── plant_disease_prediction_model.h5  # Trained CNN model (Git LFS)
├── class_names.pkl               # Class label mappings
├── requirements.txt              # Project dependencies
├── .gitattributes                # Git LFS configuration
├── .gitignore
└── README.md
```

---

## ⚙️ Installation & Local Setup

### 1️⃣ Clone the repository

```bash
git clone <YOUR_GITHUB_REPO_LINK_HERE>
cd plant_disease_app
```

### 2️⃣ Create virtual environment (optional but recommended)

```bash
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
```

### 3️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Run the Streamlit app

```bash
streamlit run app.py
```

---

## 📚 What I Learned

* End-to-end Deep Learning project workflow
* CNN architecture design & training
* Image preprocessing techniques
* Handling real-world image datasets
* Model evaluation & overfitting analysis
* Model deployment using Streamlit
* Using Git LFS for large ML models

---

## 🔮 Future Improvements

* 🔹 Improve accuracy using transfer learning (ResNet, EfficientNet)
* 🔹 Add confidence score for predictions
* 🔹 Support more plant species & diseases
* 🔹 Mobile-friendly UI

---

## 👨‍💻 Author

**Krishna Bedi**
Data Science & Machine Learning Practitioner
📍 India

* LinkedIn: https://www.linkedin.com/in/krishna-bediofficial/
* GitHub: https://github.com/KrishnaJiii

---

⭐ If you found this project useful, feel free to star the repository!
