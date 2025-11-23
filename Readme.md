# Cat vs Dog Image Classification (CNN using Keras)

This project builds a **Convolutional Neural Network (CNN)** to classify
images of **cats (0)** and **dogs (1)** using the Microsoft Cats vs Dogs
Dataset. The model is trained on **25,000 images** and predicts whether
an image contains a dog or a cat.

---

## 📂 Dataset

Download:

    wget https://download.microsoft.com/download/3/E/1/3E1C3F21-ECDB-4869-8368-6DEBA77B919F/kagglecatsanddogs_3367a.zip

Unzip:

    unzip kagglecatsanddogs_3367a.zip

Dataset structure:

    PetImages/
     ├── Cat/
     └── Dog/

---

## 🛠️ Project Steps

### 1. Import Libraries

Pandas, NumPy, Matplotlib, PIL, Keras, Sklearn, etc.

---

### 2. Create DataFrame of Image Paths

Each image is labeled:

- **0 = Cat**
- **1 = Dog**

---

### 3. Clean Dataset

Remove corrupted images such as:

- `Thumbs.db`
- Misc broken images

---

### 4. Exploratory Data Analysis

Visualize random cat and dog images\
Plot class distribution.

---

### 5. Data Generators

Training generator with augmentation\
Validation generator with only rescaling.

Images resized to **128×128**.

---

### 6. CNN Model

Architecture:

- Conv2D + MaxPool × 3\
- Flatten\
- Dense (512)\
- Dense output (sigmoid)

---

### 7. Training

Train for **10 epochs**.\
Monitor accuracy & loss.

---

### 8. Visualization

Two graphs:

- Accuracy vs Epochs\
- Loss vs Epochs

---

### 9. Prediction on a New Image

    img = load_img("test.jpg", target_size=(128, 128))
    img = np.array(img) / 255.0
    img = img.reshape(1, 128, 128, 3)
    pred = model.predict(img)

    print("Dog" if pred[0] > 0.5 else "Cat")

---

## 🧠 Model Performance

Validation accuracy reaches **77--79%**.

---

## 📁 Project Structure

    ├── PetImages/
    │   ├── Cat/
    │   └── Dog/
    ├── test.jpg
    ├── model_training_script.py
    └── README.md

---

## 📌 Requirements

    pip install tensorflow keras pandas numpy matplotlib seaborn scikit-learn

---
