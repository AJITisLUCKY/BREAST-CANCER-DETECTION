"# BREAST-CANCER-DETECTION" 
# 🩺 Breast Cancer Detection using Deep Learning

This project focuses on developing a **deep learning model** to assist in early detection of **breast cancer** from histopathological images.  
The goal is to accurately classify images as **benign** or **malignant**, helping doctors make faster and more reliable diagnostic decisions.

---

## 🌟 Project Highlights
- Implemented using **Python**, **TensorFlow**, and **Keras**.  
- Built a **Convolutional Neural Network (CNN)** for automated image classification.  
- Achieved high accuracy and robust generalization through **transfer learning**.  
- Designed and tested the model using a structured dataset of breast tissue images.  
- Integrated data visualization and preprocessing techniques for better insights.

---

## 🧠 Approach
1. **Data Preprocessing**
   - Loaded and resized all images to a uniform dimension.
   - Normalized pixel values for stable training.
   - Used data augmentation to prevent overfitting.

2. **Model Architecture**
   - Utilized a pre-trained **DenseNet201** architecture for feature extraction.
   - Added fully connected layers for classification.
   - Optimized using **Adam optimizer** and **Binary Crossentropy loss**.

3. **Training & Evaluation**
   - Split dataset into training and validation sets.
   - Achieved strong accuracy and low validation loss.
   - Evaluated model performance using confusion matrix and accuracy metrics.

---

## 📊 Results
| Metric | Score |
|--------|--------|
| Training Accuracy | ~95% |
| Validation Accuracy | ~92% |
| Loss | 0.18 (approx.) |

---

## 🧾 Dataset
- **Dataset Name:** CBIS-DDSM (Curated Breast Imaging Subset of DDSM)  
- **Type:** Histopathological breast tissue images  
- **Classes:** Benign, Malignant  
- **Source:** Public medical imaging dataset for cancer research  

---

## 💻 Technologies Used
- **Language:** Python  
- **Libraries:** TensorFlow, Keras, NumPy, Pandas, Matplotlib, OpenCV  
- **IDE:** Jupyter Notebook  

---

## 🧩 Key Learnings
- Applied **transfer learning** for faster convergence and higher accuracy.  
- Learned to preprocess medical image datasets effectively.  
- Gained hands-on experience in **deep learning model training** and **evaluation**.  
- Explored **data augmentation** and **visualization techniques**.  

---

## 🖼️ Sample Workflow
1. Load and preprocess dataset  
2. Train CNN model (DenseNet201)  
3. Evaluate accuracy and visualize results  
4. Predict new images (Benign/Malignant classification)  

---

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/Breast-Cancer-Detection.git
   cd Breast-Cancer-Detection
