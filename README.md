# AI-Driven Melanoma Classification 🩺

### **Project Overview**
This project focuses on the early detection of melanoma using deep learning techniques. By leveraging Convolutional Neural Networks (CNN) and Transfer Learning, the system provides an automated tool to assist in the diagnostic process of skin lesions. 

The primary challenge addressed in this project is the **significant class imbalance** common in medical datasets, where malignant cases are far fewer than benign ones.

### **Team**
Final project in a Deep Learning course, B.Sc. in Digital Medical Technologies, HIT.
* **Students:** Tal Meillet, Hodaya Yasayev Klenter, Ido Lazarovich, Maor Sharon
* **Supervisor:** Dr. Revital Marbel

---

### **The Dataset**
* **Source:** ISIC (International Skin Imaging Collaboration) Archive, sourced via Kaggle.
* **Content:** 33,126 dermoscopic images (512x512 JPEG format).
* **Challenge:** Only 550 images were initially labeled as melanoma, representing a high class imbalance.

---

### **Methodology**
#### **1. Data Preprocessing & Augmentation**
To handle the limited number of melanoma samples, we applied **Data Augmentation** on the positive class only, including:
* Model 1: random rotation, flipping (horizontal/vertical), and noise injection.
* Model 2: random rotation, shifting, shearing, zooming, and horizontal flipping.
* Image resizing: Model 1 used 64x64, while Model 2 used 224x224.
* Pixel normalization and color format conversion.

#### **2. Model Architectures**
We evaluated two distinct approaches to determine the most effective classification method:

* **Model 1: Custom CNN** - A built-from-scratch architecture consisting of two Conv2D layers (32/64 filters), Max-Pooling, Batch Normalization, and Dropout layers to prevent overfitting.
* **Model 2: MobileNetV2 (Transfer Learning)** - Utilizing a pre-trained model (on ImageNet) as a feature extractor, with custom dense layers for binary classification.

---

### **Results**

Validation results, as shown in the notebooks:

| Metric | Model 1 (Custom CNN) | Model 2 (MobileNetV2) |
| :--- | :--- | :--- |
| **Accuracy** | 88.2% | 99.7%* |
| **Precision** | 71.8% | 99.8%* |
| **Recall** | 67.3% | 99.4%* |

\* Not reliable, see the first limitation below.

* **Model 1** was trained with the Adam optimizer and Binary Crossentropy loss. **Early Stopping** ended the training after 10 epochs and restored the weights of epoch 6, which had the lowest validation loss.
* **Model 2** looked almost perfect on validation, so we also ran it on the 550 original melanoma images. It identified only 8 of them.

Model 1 training curves (the confusion matrix is on the training set):
![Model 1 evaluation](images/model_1_evaluation_metrics.png)

---

### **Limitations and Lessons Learned**
* **Color channels in Model 2:** the red and blue channels were swapped when the augmented melanoma images were saved, so only the melanoma class had altered colors. The model most likely learned the color difference instead of the lesion itself, which explains the gap between its validation results and the check on the original images.
* **Augmentation before the split:** augmented versions of the same image can appear in both training and validation, so the validation results of both models are probably optimistic.
* **No labeled test set:** the dataset's test images have no published labels, so the models were used for prediction on them but could not be scored.
* For these reasons the two models cannot be compared fairly yet. The next step is to split the data before augmentation, fix the channel order, and retrain both models.

---

### **Tech Stack**
* **Frameworks:** TensorFlow
* **Data Processing:** Pandas, NumPy, OpenCV, ImageDataGenerator.
* **Visualization:** Matplotlib

---

### **Future Work**
* Expanding the dataset to include multi-class classification for different types of skin lesions.
* Implementing advanced architectures like **EfficientNet** or **ResNet** for further fine-tuning.
* Integrating clinical metadata (patient history) to enhance prediction accuracy.
