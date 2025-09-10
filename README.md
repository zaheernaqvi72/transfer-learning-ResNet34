
# 🐾 Transfer Learning – Oxford-IIIT Pets (ResNet34)

This project applies **Transfer Learning** using **ResNet34** to classify images from the **Oxford-IIIT Pets dataset**. The model leverages pre-trained ImageNet weights and fine-tuning to achieve strong multi-class classification performance.

---

## 🚀 Features
- Transfer learning with ResNet34  
- Data augmentation and preprocessing for generalization  
- Fine-tuning with learning rate scheduling (ReduceLROnPlateau)  
- High accuracy with reduced training time  

---

## 📂 Project Structure
````

transferlearning-oxford-iiit-pets/
│── transferlearning-oxford-iiit-pets-resnet34.ipynb   # Jupyter Notebook
│── requirements.txt                                   # Dependencies
│── README.md                                          # Project Documentation

````

---

## 🛠️ Installation
```bash
# Clone repository
git clone https://github.com/zaheernaqvi72/transfer-learning-ResNet34.git
```
```bash
cd transferlearning-oxford-iiit-pets
```
```bash
# Install dependencies
pip install -r requirements.txt
````

---

## 📊 Using Oxford-IIIT Pet Dataset (37 Classes)

The **[Oxford-IIIT Pets](https://www.robots.ox.ac.uk/~vgg/data/pets/)** is a popular benchmark dataset created by the Visual Geometry Group (VGG), University of Oxford.  

It contains images of **cats and dogs belonging to 37 different breeds**.  

###  Key Highlights:
-  ~7,400 images of pets (cats & dogs)  
-  37 distinct categories (e.g., Persian cat, Boxer dog, etc.)  
-  Images vary in **scale, pose, and lighting**  
-  Each image comes with:
  - **Class label** (breed category)  
  - **Pixel-level segmentation masks**


---

## ▶️ Usage

Run the Jupyter Notebook:

```bash
jupyter notebook transferlearning-oxford-iiit-pets-resnet34.ipynb
```

---

## 📈 Results

* Transfer Learning with ResNet34 achieved strong classification accuracy across 37 pet classes.
* Visualization includes loss/accuracy plots during training.

---

## 🧑‍💻 Tech Stack

* PyTorch, TorchVision
* NumPy, Matplotlib
* Python

---

## 🔮 Future Improvements

* Deploy as a web app with Streamlit
* Experiment with ResNet50 or EfficientNet
* Add Grad-CAM visualizations for model explainability

---


## 👨‍💻 Author

**Sayed Zaheer Abass**
Machine Learning & AI Developer | Data Scientist

🔗 [LinkedIn](https://www.linkedin.com/in/sayed-zaheer-abass/) | [GitHub](https://github.com/zaheernaqvi72)

---


© 2025 Sayed Zaheer Abass. All rights reserved.
    