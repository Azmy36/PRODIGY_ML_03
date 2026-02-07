# Image Classification: Cats vs. Dogs
**Computer Vision | SVM & HOG Feature Extraction**

## 1. Project Description
This project implements an image classification system designed to distinguish between **Cats** and **Dogs**. Unlike modern deep learning approaches that use end-to-end CNNs, this system utilizes traditional computer vision techniques, specifically HOG (Histogram of Oriented Gradients) for feature extraction and a Support Vector Machine (SVM) for robust binary classification.

The workflow demonstrates the effectiveness of handcrafted features and classical machine learning in visual recognition tasks.

## 2. Objectives
- Classify images as either "Cat" or "Dog" with high precision.
- Implement a feature extraction pipeline using HOG.
- Train and evaluate a Linear Support Vector Machine (SVM) classifier.
- Demonstrate the full computer vision pipeline: Preprocessing $\rightarrow$ Feature Extraction $\rightarrow$ Classification.

## 3. Dataset
The dataset comprises a collection of feline and canine images:
- **Input:** RGB/Grayscale images of varying resolutions.
- **Preprocessing:** All images are resized to a consistent resolution (e.g., 64x128) and normalized to improve feature extraction quality.

## 4. Methodology
### 4.1 Data Preparation
- Conversion of images to grayscale to reduce dimensionality and focus on structural patterns.
- Image resizing to maintain a fixed-length feature vector across the dataset.
- Normalization of pixel intensities to mitigate lighting variations.

### 4.2 Feature Extraction (HOG)
- **HOG (Histogram of Oriented Gradients):** Captures local shape information by calculating gradients and orientations in small cells.
- This provides the model with structural features that are invariant to small transformations and lighting changes.

### 4.3 Model Architecture & Training
- **Model:** Linear Support Vector Classifier (LinearSVC).
- **Optimization:** Minimizing the hinge loss while maximizing the margin between the two classes (Cats and Dogs).
- The model is trained on the extracted HOG feature vectors.

## 5. Evaluation and Results
The performance is measured using:
- **Accuracy Score:** Percentage of correct predictions on the test set.
- **Confusion Matrix:** To analyze the model's sensitivity to false positives and false negatives.
- **Visual Validation:** Qualitative check of predictions on sample test images.

## 6. Limitations and Future Work
- **Limitations:** Traditional features (HOG) may struggle with high background clutter or complex poses compared to deep learning.
- **Future Work:** Transitioning to Convolutional Neural Networks (CNNs) for automatic feature learning. Exploring different kernels (e.g., RBF) for the SVM to handle non-linear decision boundaries.

## 7. Implementation Environment
- **Languages:** Python.
- **Libraries:** OpenCV, Scikit-image, Scikit-learn, NumPy, Matplotlib.
- **Platform:** Jupyter Notebook.

## 8. Author
**Youssef Moussa**
