# 🚀 LeNet CNN Demo

A hands-on deep learning project demonstrating the **LeNet Convolutional Neural Network (CNN) architecture** using the **MNIST handwritten digit dataset** with TensorFlow and Keras.

This project focuses on understanding the fundamental building blocks of CNNs and how LeNet-style architectures can be used for image classification.

---

## 📌 Project Overview

**LeNet-5** is one of the earliest and most influential Convolutional Neural Network architectures, originally designed for handwritten digit recognition.

The architecture introduced several important ideas that are still fundamental to CNNs today:

* Convolution
* Activation functions
* Pooling
* Fully connected layers
* Image classification

This notebook provides a practical implementation and demonstration of a LeNet-style CNN using Keras and the MNIST dataset.

---

## 🎯 Objectives

The main objectives of this project are:

* Understand the **LeNet CNN architecture**
* Learn how convolution layers extract image features
* Understand pooling and spatial downsampling
* Learn how CNN layers work together for classification
* Implement a CNN using **Keras**
* Train a neural network on MNIST handwritten digits
* Understand the basic workflow of image classification

---

## 📊 Dataset

### MNIST Handwritten Digit Dataset

The project uses the built-in MNIST dataset provided by Keras.

MNIST contains grayscale images of handwritten digits ranging from **0 to 9**.

Each image has a resolution of:

```text
28 × 28 pixels
```

The dataset is loaded using:

```python
from tensorflow.keras.datasets import mnist

(X_train, y_train), (X_test, y_test) = mnist.load_data()
```

---

## 🧠 What is LeNet?

**LeNet-5** is a classic CNN architecture developed by Yann LeCun and colleagues for handwritten digit recognition.

A simplified LeNet-style architecture can be represented as:

```text
Input Image
    ↓
Convolution
    ↓
Activation
    ↓
Pooling
    ↓
Convolution
    ↓
Activation
    ↓
Pooling
    ↓
Flatten
    ↓
Fully Connected Layers
    ↓
Output Layer
```

The exact implementation may vary depending on the Keras architecture used in the notebook.

---

## 🏗️ Main Components of LeNet

### 1. Input Layer

The network receives a grayscale MNIST image as input.

The original MNIST image size is:

```text
28 × 28 × 1
```

The final `1` represents the single grayscale channel.

---

### 2. Convolution Layers

Convolution layers apply learnable filters to the image.

These filters learn to detect useful visual patterns such as:

* Edges
* Curves
* Shapes
* Local structures

Early layers generally learn simple patterns, while deeper layers can learn more complex representations.

---

### 3. Activation Function

An activation function introduces non-linearity into the network.

A commonly used activation function in modern Keras CNN implementations is:

```text
ReLU
```

ReLU helps the network learn complex relationships rather than behaving like a simple linear model.

---

### 4. Pooling Layers

Pooling reduces the spatial dimensions of feature maps.

For example, a pooling operation can transform:

```text
28 × 28
```

into a smaller representation.

Pooling helps reduce computational requirements while retaining important information.

---

### 5. Flatten Layer

After convolution and pooling operations, the resulting feature maps are converted into a one-dimensional vector.

```text
Feature Maps
     ↓
   Flatten
     ↓
1D Feature Vector
```

This allows the extracted features to be passed to fully connected layers.

---

### 6. Fully Connected Layers

Dense layers use the extracted features to learn patterns useful for classification.

The final layer produces predictions for the **10 MNIST digit classes**.

---

## 🔄 CNN Workflow

The overall workflow is:

```text
MNIST Dataset
      ↓
Data Loading
      ↓
Image Preprocessing
      ↓
Reshape Input
      ↓
Convolution
      ↓
Activation
      ↓
Pooling
      ↓
Convolution
      ↓
Pooling
      ↓
Flatten
      ↓
Dense Layers
      ↓
Digit Classification
```

---

## 🛠️ Technologies Used

* **Python**
* **TensorFlow**
* **Keras**
* **NumPy**
* **Matplotlib**
* **MNIST Dataset**
* **Jupyter Notebook**

---

## 🔑 Key Concepts Covered

### Convolution

Extracts meaningful local features from images using learnable filters.

### Kernel

A small matrix that slides across the image and performs convolution operations.

### Feature Map

The output generated after applying a convolution filter.

### Pooling

Reduces the spatial dimensions of feature maps.

### ReLU

Introduces non-linearity into the neural network.

### Flattening

Converts multi-dimensional feature maps into a one-dimensional vector.

### Dense Layer

Uses extracted features for final classification.

---

## 🧩 Why LeNet is Important

Although LeNet is a relatively small and old CNN architecture, it is extremely important for understanding modern computer vision models.

Many concepts introduced through LeNet remain relevant today:

```text
Image
 ↓
Convolution
 ↓
Feature Extraction
 ↓
Downsampling
 ↓
Classification
```

Understanding this basic pipeline makes it easier to learn more advanced architectures such as **AlexNet, VGG, ResNet, EfficientNet, and modern vision models**.

---

## ⚖️ LeNet-Style CNN vs Traditional Neural Network

| Feature              | Traditional ANN                     | CNN / LeNet                 |
| -------------------- | ----------------------------------- | --------------------------- |
| Image handling       | Less efficient                      | Designed for images         |
| Spatial structure    | Mostly ignored                      | Preserved                   |
| Feature extraction   | Mostly learned from flattened input | Learned through convolution |
| Parameter efficiency | Lower for images                    | Higher                      |
| Local patterns       | Not explicitly modeled              | Captured by filters         |

---

## 🧪 Practical Learning

This project helps develop an intuitive understanding of how a CNN transforms an image through different stages.

For an MNIST digit:

```text
Raw Image
   ↓
Low-Level Features
   ↓
Edges & Shapes
   ↓
Higher-Level Features
   ↓
Digit Representation
   ↓
Prediction
```

The network gradually transforms raw pixel information into useful representations for classification.

---

## 🚀 Possible Improvements

This project can be extended by:

* Visualizing intermediate feature maps
* Experimenting with different kernel sizes
* Comparing different pooling strategies
* Comparing LeNet with a modern CNN
* Adding Batch Normalization
* Adding Dropout
* Experimenting with different optimizers
* Performing hyperparameter tuning
* Comparing training and validation curves
* Testing the model on custom handwritten digits
* Comparing CNN performance with a fully connected ANN

---

## 📚 Key Takeaway

LeNet provides a simple and powerful way to understand the core idea behind **Convolutional Neural Networks**.

The central concept is:

> **CNNs automatically learn useful visual features through convolution and then use those features for classification.**

By implementing LeNet on MNIST, this project builds a strong foundation for understanding more advanced CNN architectures and computer vision systems.

---

## 👨‍💻 Project Purpose

This project is part of my hands-on **Deep Learning and Computer Vision learning journey**, where I implement important neural-network architectures practically to strengthen my understanding of how CNNs process and classify images.
