# Nike-Vs-Adidas-Shoe-Classification
A Deep Learning-based image classification project that identifies whether a shoe belongs to the Nike or Adidas brand using a Convolutional Neural Network (CNN).

📌 Project Overview

This project uses Deep Learning and Computer Vision techniques to classify shoe images into two categories:

Nike
Adidas

The model learns visual patterns such as shape, design, logo, and other image features from the training dataset and predicts the brand of a new shoe image.

🛠️ Technologies Used
Python
TensorFlow
Keras
NumPy
Matplotlib
OpenCV
Jupyter Notebook

🧠 Model

Model: Convolutional Neural Network (CNN)

The workflow includes:

Collecting and organizing Nike and Adidas shoe images
Image preprocessing and resizing
Data augmentation
Splitting data into training and validation sets
Building the CNN model
Training the model
Evaluating model performance
Predicting the brand of new shoe images

📂 Project Structure
Nike-Adidas-Shoe-Classification/
│
├── dataset/
│   ├── Nike/
│   └── Adidas/
│
├── notebooks/
│   └── Nike_Adidas_Classification.ipynb
│
├── model/
│   └── shoe_classifier.h5
│
├── test_images/
│
├── requirements.txt
├── README.md
└── .gitignore

🔄 Project Workflow
Shoe Images
     ↓
Image Preprocessing
     ↓
Image Resizing
     ↓
Data Augmentation
     ↓
Train / Validation Split
     ↓
CNN Model
     ↓
Model Training
     ↓
Model Evaluation
     ↓
Nike / Adidas Prediction

📊 Classification
The model performs binary image classification:
| Input             | Output |
| ----------------- | ------ |
| Nike Shoe Image   | Nike   |
| Adidas Shoe Image | Adidas |

🔮 Future Enhancements
Add more shoe brands such as Puma, Reebok, and Converse
Improve model accuracy using transfer learning
Deploy the model as a Flask web application
Add real-time image prediction
Create a responsive user interface
Deploy the application on a cloud platform

🎯 Learning Outcomes
Through this project, I gained practical experience in:

Convolutional Neural Networks (CNN)
Image preprocessing
Data augmentation
Deep Learning model development
Image classification
TensorFlow/Keras
Model evaluation

👩‍💻 Author
Lahari Grandhi
