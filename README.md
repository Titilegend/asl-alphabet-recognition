# asl-alphabet-recognition
ASL Alphabet Recognition with Convolutional Neural Networks in TensorFlow/Keras.
## **Overview**

This project implements a deep learning model to recognize American Sign Language (ASL) alphabet letters from images. The model was trained on a dataset of over 87,000 images, achieving high accuracy in classifying hand gestures into the 26 English alphabets.

The solution demonstrates how machine learning can be applied to assistive communication, with potential applications in accessibility and real-time sign language translation.

## **Dataset**

Dataset size: 87,000+ labeled images of ASL hand signs.

Preprocessing included normalization and image augmentation to improve robustness.

Dataset sourced from [Kaggle](https://www.kaggle.com/datasets/grassknoted/asl-alphabet).

## **Model**

Architecture: Convolutional Neural Network (CNN)

Frameworks: TensorFlow, Keras

Key steps:

Image preprocessing and augmentation

Model training with CNN layers

Evaluation on test data

Real-time prediction pipeline (via webcam)


