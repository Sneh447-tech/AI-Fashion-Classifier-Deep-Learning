# AI Fashion Classifier using Deep Learning

## Project Overview

This project implements a **Deep Learning based Image Classification System** that predicts different types of fashion items using the **Fashion-MNIST dataset**. The system also includes a **user authentication module (Registration and Login)**, a **dashboard to run the AI model**, and a **payment simulation system**.

The deep learning model is built using **TensorFlow and Keras** and trained to classify clothing images into categories such as **T-shirt, Shirt, Dress, Coat, Sneaker, Bag, etc.**

---

# What is Deep Learning?

Deep Learning is a subset of **Machine Learning** that uses **Artificial Neural Networks with multiple layers** to learn patterns from large datasets automatically.

Unlike traditional machine learning methods, deep learning models can automatically extract complex features from raw data such as images, text, or audio.

Deep learning is widely used in many applications including:

- Image Recognition
- Speech Recognition
- Natural Language Processing
- Medical Diagnosis
- Self-driving cars
- Recommendation systems

In this project, deep learning is used to **identify clothing items from images**.

---

# Dataset Used

This project uses the **Fashion-MNIST dataset**, which is a popular dataset for image classification tasks.

Fashion-MNIST contains **70,000 grayscale images of fashion products**.

### Dataset Distribution

| Dataset | Number of Images |
|-------|----------------|
| Training Data | 60,000 |
| Testing Data | 10,000 |

### Image Size

```
28 x 28 pixels
```

### Dataset Classes

| Label | Fashion Item |
|-----|---------------|
| 0 | T-shirt/top |
| 1 | Trouser |
| 2 | Pullover |
| 3 | Dress |
| 4 | Coat |
| 5 | Sandal |
| 6 | Shirt |
| 7 | Sneaker |
| 8 | Bag |
| 9 | Ankle Boot |

---

# Technologies Used

The project is developed using the following technologies:

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Google Colab / Jupyter Notebook

---

# Project Modules

The project consists of multiple modules that simulate a real application workflow.

### 1. Registration System
Allows new users to register by storing their information in a CSV file.

### 2. Login System
Authenticates users using email and password stored in the dataset.

### 3. Dashboard
After login, the user can access the dashboard which contains options to:
- Run AI Model
- Payment Simulation
- Logout

### 4. Deep Learning Model
A neural network model trained on the Fashion-MNIST dataset to classify clothing images.

### 5. Payment Simulation
Simulates a simple payment system for accessing the AI model.

---

# Deep Learning Model Architecture

The neural network used in this project contains the following layers:

### 1. Flatten Layer
Converts the 28x28 image into a 1D vector.

### 2. Dense Layer (128 Neurons)
Activation Function: **ReLU**

### 3. Dense Layer (64 Neurons)
Activation Function: **ReLU**

### 4. Output Layer
10 neurons representing 10 fashion categories.

Activation Function: **Softmax**

---

# Project Workflow

```
User Registration
        ↓
User Login
        ↓
Dashboard Access
        ↓
Run AI Model
        ↓
Model Training
        ↓
Model Evaluation
        ↓
Prediction on Unseen Data
        ↓
Payment Simulation
```

---

# Steps of the Project

Step 1: Import required libraries  
Step 2: Load Fashion-MNIST dataset  
Step 3: Normalize image pixel values  
Step 4: Convert labels into categorical format  
Step 5: Build deep learning model  
Step 6: Compile the model using Adam optimizer  
Step 7: Train the model using training dataset  
Step 8: Evaluate the model using test dataset  
Step 9: Perform predictions on unseen data  
Step 10: Display prediction results and accuracy graph  

---

# Model Training Code

```python
model = Sequential([
    Flatten(input_shape=(28,28)),
    Dense(128, activation='relu'),
    Dense(64, activation='relu'),
    Dense(10, activation='softmax')
])

model.compile(
optimizer='adam',
loss='categorical_crossentropy',
metrics=['accuracy']
)

model.fit(X_train, y_train, epochs=10, batch_size=32)
```

---

# Model Evaluation

After training the model, it is evaluated using the **test dataset** to measure performance.

Example Output:

```
Test Accuracy: 0.92
```

The model achieves approximately **90–92% accuracy** on unseen test images.

---

# Prediction on Unseen Data

The trained model predicts fashion items from images that were **not used during training**.

Example Prediction:

```
Predicted: T-shirt
```

This demonstrates the model’s ability to classify clothing items correctly.

---

# Visualization

The project also visualizes the model performance by displaying:

- Training Accuracy Graph
- Validation Accuracy Graph
- Predicted Image Output

These visualizations help analyze how well the model learns from the dataset.

---

# Future Improvements

The project can be further improved by adding:

- Web application deployment
- Image upload for real-time prediction
- Secure password encryption
- Model saving and loading
- Integration with real payment gateways
- Advanced deep learning architectures

---

# Conclusion

This project demonstrates the application of **Deep Learning for image classification** using the Fashion-MNIST dataset.

The system integrates:

- User Authentication
- Deep Learning Model Training
- Prediction on Unseen Data
- Data Visualization

This makes it a complete **end-to-end AI application**.

---

# Author

Name:Sneh  
Project: AI Fashion Classifier using Deep Learning  
