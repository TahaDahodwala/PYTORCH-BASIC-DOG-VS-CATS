# Dog vs Cat Classifier (PyTorch)

A simple Convolutional Neural Network (CNN) built using **PyTorch** to classify images of dogs and cats.

## 🧠 Overview
This project trains a CNN model on a dataset of dog and cat images. The model can predict whether a given image is a **dog 🐶** or a **cat 🐱**.

## ⚙️ Features
- Image preprocessing and normalization
- Batch training using mini-batches
- CNN model built from scratch using PyTorch
- Training loop with loss and optimizer updates
- Image classification with visualization of predictions

## 📁 Project Structure
```
├── dataset/
│   ├── PetImages/
│   │   ├── Dog/
│   │   ├── Cat/
├── model.py
├── train.py
├── predict.py
└── README.md
```

## 🚀 How to Run

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/dog-vs-cat-classifier.git
cd dog-vs-cat-classifier
```

### 2. Install Dependencies
```bash
pip install torch torchvision tqdm matplotlib
```

### 3. Train the Model
```bash
python train.py
```

### 4. Run Predictions
```bash
python predict.py
```

## 🖼️ Sample Output
When predicting, the model will display the image along with its predicted label (Dog or Cat).

## 🧩 Model Architecture
- 2 Convolutional layers with ReLU activation
- Max pooling layers
- Fully connected linear layers
- Softmax output for classification

## 🏁 Future Improvements
- Implement GPU training (CUDA)
- Add more convolutional layers
- Improve data augmentation

## 🧑‍💻 Author
**Taha Dahodwala**  
Computer Engineering Student | Machine Learning Enthusiast  
GitHub: [Taha-Dahodwala](https://github.com/Taha-Dahodwala)
