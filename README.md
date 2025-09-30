# 🧠 Brain Tumor MRI Classification (AlexNet, Keras)

4-class brain MRI classification using **Keras**.  
This project builds a baseline **AlexNet-style CNN** and demonstrates preprocessing (RGB conversion, resizing to 224×224) and classification into **glioma, meningioma, notumor, pituitary**.

---

## 🎥 Analysis Video
Watch the analysis walkthrough here:  
👉 https://drive.google.com/file/d/1-T9jm7ODvASQqBUNAqnr_dhAR-dwHzH6/view?usp=sharing

---

## 📊 Dataset

The dataset used in this project is the **Brain Tumor MRI Dataset (2A)**, containing T1-weighted contrast-enhanced MRI images.  

👉 *(insert dataset link if public, or mention local use only)*

### Classes
- `glioma`  
- `meningioma`  
- `notumor`  
- `pituitary`  

### Preprocessing
- Convert images to **RGB JPEG**  
- Resize all images to **224×224**  
- Split into **Training** and **Testing** sets  

---

## ✨ Highlights
- Baseline CNN with **AlexNet-style architecture** in Keras  
- Input shape fixed at **224×224×3**  
- Loss: `categorical_crossentropy`  
- Optimizer: `Adam(1e-4)`  
- Metric: `accuracy`  
- Data augmentation applied during training  
- Complete workflow: **EDA → preprocessing → training → evaluation**  

---

## 📂 Repository Layout
```
brain-tumor-mri-alexnet/
├─ notebook/
│ └─ brain-tumor-mri-alexnet.ipynb
├─ README.md
├─ requirements.txt
├─ LICENSE
└─ .gitignore
```
---

## 🛠 Environment
Install dependencies:
```
pip install -r requirements.txt
Dependencies include:
tensorflow
opencv-python
numpy
pandas
matplotlib
pillow
scikit-learn
```

---

## 🚀 Run the Notebook
```
jupyter notebook notebook/brain-tumor-mri-alexnet.ipynb
```

---

