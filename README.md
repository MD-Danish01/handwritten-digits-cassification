# Handwritten Digit Recognition using TensorFlow/Keras

A beginner-friendly deep learning project that recognizes handwritten digits from the MNIST dataset using Python, TensorFlow, and Keras.

This project was created to understand the basic workflow of building, training, evaluating, and testing a neural network model.

---

## Project Overview

Handwritten digit recognition is a classic deep learning problem where the model learns to identify digits from images.

The model takes an image of a handwritten digit as input and predicts the digit from **0 to 9**.

Example:

| Input Image | Prediction |
|---|---|
| Handwritten image of 5 | 5 |
| Handwritten image of 0 | 0 |
| Handwritten image of 9 | 9 |

---

## Dataset Used

This project uses the **MNIST dataset**, which contains handwritten digit images.

Dataset details:

- 60,000 training images
- 10,000 testing images
- Each image size: 28 × 28 pixels
- Labels: digits from 0 to 9

The dataset is loaded directly using TensorFlow/Keras:

```python
keras.datasets.mnist.load_data()
```
# Tech Stack
- Python
- Google Colab / Jupyter Notebook
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Seaborn
- Deep Learning Workflow

## The project follows this workflow:

- Import required libraries
- Load the MNIST dataset
- Visualize sample digit images
- Normalize pixel values from 0–255 to 0–1
- Flatten 28 × 28 images into 784 input features
- Build a neural network using Keras
- Compile the model using Adam optimizer
- Train the model on training data
- Evaluate the model on test data
- Generate predictions
- Visualize results using a confusion matrix
- Model Architecture

## A simple neural network model was used:
```
model = keras.Sequential([
    keras.layers.Dense(10, input_shape=(784,), activation='sigmoid')
])

The model was compiled using:

model.compile(
    optimizer='adam',
    loss='sparse_categorical_crossentropy',
    metrics=['accuracy']
)
```
## Results

The model was trained for 5 epochs.

Final test result:

Test Accuracy: 92.6%
Test Loss: 0.2662

The model successfully learned to classify handwritten digits from the MNIST dataset.

Confusion Matrix

A confusion matrix was used to compare actual labels with predicted labels.

This helps identify:

Correct predictions
Wrong predictions
Digits that the model confuses with other digits

Example code:
```
cm = tf.math.confusion_matrix(labels=y_test, predictions=y_predicted_labels)
```
## Project Structure
```handwritten-digit-recognition/
│
├── Handwritten_Digit_Recognition.ipynb
├── README.md
└── .gitignore
```
