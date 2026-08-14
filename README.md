# -DEEP-LEARNING-test 
## Project Description

This project implements an image classification system using a **Convolutional Neural Network (CNN)** with TensorFlow and Keras.

The model is trained on the **CIFAR-10 dataset**, which contains 60,000 color images belonging to 10 different classes. The dataset is divided into 50,000 training images and 10,000 testing images. Each image has a resolution of 32×32 pixels with 3 color channels (RGB).

## Classes

The model classifies images into the following 10 categories:

* Airplane
* Automobile
* Bird
* Cat
* Deer
* Dog
* Frog
* Horse
* Ship
* Truck

## Technologies Used

* Python
* TensorFlow
* Keras
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn

## CNN Architecture

The project uses CNN components including:

* Convolutional layers (`Conv2D`)
* Max Pooling (`MaxPooling2D`)
* Batch Normalization
* Flatten layer
* Dense/Fully Connected layers
* Dropout

These layers help the model learn image features and improve classification performance.

## Dataset

The project uses the built-in **CIFAR-10 dataset** provided by TensorFlow/Keras.

Dataset dimensions:

* Training data: 50,000 images
* Testing data: 10,000 images
* Image size: 32 × 32
* Channels: 3 (RGB)
* Number of classes: 10

## Project Workflow

1. Import required libraries.
2. Load the CIFAR-10 dataset.
3. Explore the training and testing data.
4. Visualize sample images.
5. Preprocess the image data.
6. Build the CNN model.
7. Train the model.
8. Evaluate the model on test data.
9. Generate a classification report.
10. Display a confusion matrix.

## Evaluation

The model performance can be evaluated using:

* Accuracy
* Classification Report
* Confusion Matrix

The classification report and confusion matrix are generated using Scikit-learn.

## Applications

Image classification models such as this can be used as a foundation for:

* Object recognition
* Computer vision systems
* Image-based search
* Automated image categorization
* Smart surveillance systems
* Autonomous systems

## How to Run

### 1. Install dependencies

```bash
pip install numpy pandas matplotlib tensorflow scikit-learn seaborn
```

### 2. Open the notebook

Open:

```text
minor6.ipynb
```

using Jupyter Notebook, JupyterLab, or Google Colab.

### 3. Run the cells

Execute the notebook cells in order to load the dataset, train the CNN model, and evaluate its performance.

## Project Structure

```text
CIFAR10-CNN/
│
├── minor6.ipynb
└── README.md
```

## Conclusion

This project demonstrates how **Convolutional Neural Networks can be used for multi-class image classification**. The CNN learns visual patterns from CIFAR-10 images and uses those learned features to classify new images into one of ten predefined categories.
