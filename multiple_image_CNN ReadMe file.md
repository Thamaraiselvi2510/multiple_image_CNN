# 🖼️ CIFAR-10 Image Classification using ANN & CNN

## 📌 Overview

This project trains two models on the **CIFAR-10 dataset**:\
1. **ANN (Artificial Neural Network)**\
2. **CNN (Convolutional Neural Network)**

The dataset contains **60,000 images** (32×32×3) across **10 classes**
such as airplane, bird, cat, ship, etc.

## 📂 Dataset

Loaded directly from TensorFlow:

``` python
from tensorflow.keras import datasets
(X_train, y_train), (X_test, y_test) = datasets.cifar10.load_data()
```

## 🧠 Project Steps

### ✔️ 1. Load & preprocess the data

-   Normalize pixel values\
-   Reshape labels\
-   Define class names\
-   Visualize samples

### ✔️ 2. Artificial Neural Network (ANN)

Model:

``` python
layers.Flatten(),
layers.Dense(3000, activation='relu'),
layers.Dense(1000, activation='relu'),
layers.Dense(10, activation='softmax')
```

Trained for **5 epochs**.

### ✔️ 3. Evaluate ANN

-   Predictions\
-   Classification report\
-   Confusion matrix

### ✔️ 4. Convolutional Neural Network (CNN)

Architecture:

``` python
Conv2D(32) → MaxPool
Conv2D(64) → MaxPool
Flatten → Dense(64) → Dense(10)
```

Trained for **10 epochs**.

### ✔️ 5. Test CNN

-   Accuracy\
-   Predictions\
-   Sample outputs

## 🔧 Technologies Used

-   Python\
-   TensorFlow / Keras\
-   NumPy\
-   Matplotlib\
-   Seaborn\
-   Scikit-learn

## ▶️ How to Run the Code

Install required packages:

``` bash
pip install tensorflow numpy matplotlib seaborn scikit-learn
```

Run the script:

``` bash
python cifar10_ann_cnn.py
```

## 📊 Results

-   ANN gives moderate accuracy\
-   CNN performs significantly better on images\
-   Confusion matrix + classification report included\
-   Predicted class names can be displayed for test samples

## 📁 CIFAR-10 Classes

    ['airplane','automobile','bird','deer','dog',
     'frog','horse','ship','truck']

## 🎯 Future Improvements

-   Data augmentation\
-   Batch normalization\
-   Dropout layers\
-   More CNN layers\
-   Learning-rate scheduling

## 👤 Author

Created by **Thamarai Selvi**.
