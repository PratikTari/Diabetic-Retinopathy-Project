# 🩺 Diabetic Retinopathy Detection (ML Project)

This project is focused on building a **Machine Learning based system** to detect **Diabetic Retinopathy (DR)** from retinal fundus images.  
We followed a step-by-step approach, and this README documents the work done.

---

## Current Progress

### **Step 1: Dataset Exploration**
**What we have:**  
- Listed dataset classes (`DR` and `No_DR`) and counted images in each class.  
- Displayed 3 random sample images from each class to visualize data quality and variation.

**Why we do this:**  
- To understand dataset distribution and ensure class balance.  
- To check sample images for quality and characteristics before training.

---

### **Step 2: Preprocessing**
**What we have:**  
- Implemented `preprocess_image` function:
  - Resize images to **224x224**  
  - Convert BGR → RGB  
  - Normalize pixel values (0–1 range)  
- Tested the preprocessing on one sample image.

**Why we do this:**  
- ML models require uniform image size and normalized input.  
- Ensures consistent and ready-to-use data for model training.

---

### **Step 3: Dataset Preparation & Augmentation**
**What we have:**  
- Loaded train, validation, and test datasets using `ImageDataGenerator`.  
- Applied augmentation to training set (rotation, flip, zoom, brightness).  
- Validation and test sets only rescaled for evaluation.

**Why we do this:**  
- Augmentation increases training data diversity → better generalization.  
- Validation/test sets remain unaltered to accurately measure model performance.

---

### **Step 4: Model Definition & Training**
**What we have:**  
- Used **Transfer Learning** with **ResNet50 (pretrained on ImageNet)**.  
- Added custom layers for binary classification.  
- Trained model on training data and validated on validation set.  
- Plotted **accuracy and loss curves** to monitor learning.

**Why we do this:**  
- Pretrained models achieve higher accuracy with fewer training samples.  
- Training allows the model to learn features specific to DR detection.  
- Curves help detect overfitting or underfitting.

---

### **Step 5: Model Fine-Tuning**
**What we have:**  
- Fine-tuned the pretrained ResNet50 model on the retinal image dataset.  
- Plotted **fine-tuning accuracy curves** to track improvement.  

**Why we do this:**  
- Fine-tuning adapts the pretrained model to retinal-specific features.  
- Improves classification performance for DR detection.

---

### **Step 6: Model Evaluation**
**What we have:**  
- Predicted on test set images.  
- Generated **confusion matrix** and **classification report**.  
- Displayed sample predictions with actual vs predicted labels.

**Why we do this:**  
- To measure real performance of the model on unseen data.  
- Helps understand strengths and weaknesses of the model.

---

### **Step 7: Prediction Function / Inference**
**What we have:**  
- Created a function to preprocess any new retina image and predict DR or No_DR.  
- Successfully tested the function on a sample test image.  
- Saved the fine-tuned model and loaded it for inference.

**Why we do this:**  
- Allows the model to be used on new images for predictions.  
- Saved model can be reused without retraining.

---

### **Step 8: User Interface (Streamlit)**
**What we have:**  
- Built a **Streamlit UI** for user-friendly image upload and prediction.  
- Interface shows prediction result, confidence score, and DR risk probability.  
- Added doctor panel features: Dashboard, Add Patient, Generate Report.

**Why we do this:**  
- Makes the system easy to use for doctors without technical knowledge.  
- Enables real-time prediction and report generation from retinal images.

---

## Future Scope 
- Try lightweight models (MobileNet) for faster deployment.  
- Evaluate and compare model accuracy vs efficiency.  
- Add explainable AI (e.g., Grad-CAM) to visualize model predictions.  
- Extend to multi-class DR severity grading using larger datasets.
