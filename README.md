# Project Description

This repository contains a complete workflow for building a deep learning–based animal image classifier.
The system uses a Convolutional Neural Network (CNN) trained on 15 different animal classes, capable of accurately predicting the animal from any uploaded image.

# 📂 Dataset Structure
dataset/
│
├── Cat/
├── Dog/
├── Horse/
├── Elephant/
├── Tiger/
├── Lion/
├── Cow/
├── Bear/
├── Deer/
├── Monkey/
├── Panda/
├── Sheep/
├── Giraffe/
├── Zebra/
└── Others/

# Features
✔️ Classifies 15 animal species
✔️ Uses CNN architecture built with TensorFlow/Keras
✔️ High accuracy with data augmentation
✔️ Shows prediction with confidence percentage
✔️ Can display top-3 predicted classes
✔️ Model saved as .h5 for easy reuse
✔️ Jupyter Notebook included

# Technologies Used
Python
TensorFlow / Keras
NumPy
Matplotlib
Jupyter Notebook
PIL (Pillow)

# Making Predictions
# Run:
python predict.py --image samples/lion.jpg

# Output:
Predicted class
Confidence score
Display of the input image
Optional: Top-3 class probabilities
