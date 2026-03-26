Alzheimer-Disease-Classification-CNN
Deep Learning model for early-stage Alzheimer’s disease classification using MRI images

 

 Overview

This project presents a deep learning-based approach for the early classification of Alzheimer’s disease using MRI brain scan images. The model leverages Convolutional Neural Networks (CNNs) to automatically extract features and classify images into different stages of dementia.

Early detection of Alzheimer’s disease is critical for timely intervention and improved patient outcomes. This project explores how AI can assist in medical diagnosis.

---

 Objectives

* To classify MRI brain images into different stages of Alzheimer’s disease
* To build a CNN model for automated feature extraction
* To improve classification performance using data augmentation and SMOTE
* To evaluate model performance using accuracy and confusion matrix

---
Dataset

The dataset consists of MRI brain scan images categorized into four classes:

* Mild Demented
* Moderate Demented
* Non Demented
* Very Mild Demented

Data Characteristics:

* Image-based dataset
* Multi-class classification problem
* Imbalanced dataset (handled using SMOTE)

---

 Methodology

1. Data Preprocessing

* Image resizing (128x128)
* Normalization (rescaling pixel values)
* Data augmentation (brightness, zoom, horizontal flip)

2. Handling Imbalance

* SMOTE (Synthetic Minority Oversampling Technique) was applied to balance class distribution

3. Model Architecture

A Convolutional Neural Network (CNN) was implemented with:

* Multiple Conv2D layers for feature extraction
* MaxPooling layers for dimensionality reduction
* Batch Normalization for training stability
* Dropout for regularization
* Fully connected Dense layers for classification

 4. Training

* Loss Function: Categorical Crossentropy
* Optimizer: Adam
* EarlyStopping used to prevent overfitting

 Results

The model demonstrates strong performance in classifying Alzheimer’s stages from MRI images.

Evaluation metrics include:

* Accuracy
* Confusion Matrix
* Classification Report



## 📊 Sample Outputs

🔹 Confusion Matrix

(Add your screenshot here)

🔹 Training Performance

(Add loss/accuracy graph here)

---

 Technologies Used

* Python
* TensorFlow / Keras
* NumPy, Pandas
* Matplotlib, Seaborn
* Scikit-learn
* imbalanced-learn (SMOTE)

 How to Run

1. Clone the repository:

```bash
git clone https://github.com/yourusername/Alzheimer-Disease-Classification-CNN.git
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Open notebook:

* Run using Jupyter Notebook or Google Colab

---

Key Insights

* CNNs are highly effective for medical image classification
* Data imbalance significantly affects model performance
* SMOTE improves classification of minority classes

---

 Future Improvements

* Use Transfer Learning (ResNet, VGG16)
* Increase dataset size
* Deploy as a clinical decision support system

 Author

I am Best Iyanuoluwa by name
AI Engineer | Data Science Enthusiast
Interested in AI for Healthcare & Medical Imaging

Contact

[blessedbestone@gmail.com](mailto:blessedbestone@gmail.com)

 License: For academic and research purposes only

