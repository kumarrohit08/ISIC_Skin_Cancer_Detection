🩺 ISIC Skin Cancer Detection Using Deep Learning

📌 Project Overview

Skin cancer is one of the most common types of cancer worldwide. Early identification and classification of suspicious skin lesions can help support timely medical evaluation.

ISIC Skin Cancer Detection is a Machine Learning and Deep Learning project focused on classifying skin lesion images using the ISIC (International Skin Imaging Collaboration) dataset.

The project explores different deep learning architectures and modelling approaches to analyse skin lesion images. It also investigates the use of patient-related metadata alongside image features to improve classification.

🎯 Project Objectives

- Perform Exploratory Data Analysis (EDA) on the ISIC dataset.
- Understand the distribution of different skin lesion categories.
- Preprocess and analyse skin lesion images.
- Develop deep learning models for multiclass skin lesion classification.
- Experiment with ResNet50 and GoogleNet architectures.
- Explore the combination of image features and metadata.
- Investigate oversampling techniques to address class imbalance.
- Compare different modelling approaches.

🧠 Methodology

The project follows these major steps:

1. Data Exploration and Analysis

- Analyse the dataset and its structure.
- Examine class distribution and identify class imbalance.
- Perform visualisation and exploratory data analysis.
- Study image characteristics and available metadata.

2. Data Preprocessing

- Prepare and preprocess skin lesion images.
- Organise image data for model training.
- Handle class imbalance using oversampling experiments.
- Prepare image and metadata features for combined modelling.

3. Deep Learning Model Development

The project explores the following approaches:

A. Image-Based Classification

Uses skin lesion images as input to deep learning models for multiclass classification.

B. Image + Metadata-Based Classification

Combines image features with available metadata to explore multimodal classification.

C. ResNet50

Uses the ResNet architecture to extract meaningful features from skin lesion images.

D. GoogleNet

Explores GoogleNet as an alternative deep learning architecture for image classification.

E. Oversampling vs. No Oversampling

Compares modelling approaches with and without oversampling to investigate the impact of class imbalance.

4. Model Evaluation and Inference

The project includes experiments for evaluating trained models and performing inference on skin lesion images.

🛠️ Technologies Used

- Programming Language: Python
- Development Environment: Jupyter Notebook
- Machine Learning: Scikit-learn
- Deep Learning: ResNet50, GoogleNet
- Data Processing: NumPy, Pandas
- Data Visualisation: Matplotlib, Seaborn
- Computer Vision: Image Processing

Note: The exact library versions and framework dependencies should be aligned with the notebook implementations.

📂 Repository Structure

ISIC_Skin_Cancer_Detection/
│
├── EDA_1.ipynb
├── EDA_2.ipynb
├── EDA_3.ipynb
│
├── ISIC_MC_Deep Learning_Images.ipynb
│
├── ISIC_MC_Deep Learning_MetaData_Images_ResNet_GoogleNet.ipynb
│
├── ISIC_MC_Deep Learning_MetaData_Images_Resnet_Feedforward.ipynb
│
├── Image+MetaCombined.ipynb
│
├── Oversampling_only.ipynb
│
├── No_oversampling_Resnet50.ipynb
│
├── 10k_to1k_2_models.ipynb
│
├── ISIC_inference.ipynb
│
└── README.md

🚀 Getting Started

Prerequisites

Make sure you have Python installed along with Jupyter Notebook.

Step 1: Clone the Repository

git clone https://github.com/kumarrohit08/ISIC_Skin_Cancer_Detection.git

Step 2: Navigate to the Project Directory

cd ISIC_Skin_Cancer_Detection

Step 3: Install Required Libraries

pip install numpy pandas matplotlib seaborn scikit-learn
pip install tensorflow keras opencv-python pillow
pip install jupyter

Install any additional dependencies required by individual notebooks.

Step 4: Download the Dataset

Download the relevant ISIC dataset from the official ISIC Archive:

https://www.isic-archive.com/

Organise the downloaded images and metadata according to the paths referenced in the notebooks.

Note: Dataset files are not included in this repository. You may need to update the dataset paths in the notebooks according to your local environment.

Step 5: Run the Notebooks

Start Jupyter Notebook:

jupyter notebook

Open the notebooks and execute the cells in the appropriate order.

📊 Experiments

The repository contains multiple experimental notebooks:

Notebook| Purpose
EDA_1.ipynb, EDA_2.ipynb, EDA_3.ipynb| Exploratory Data Analysis
ISIC_MC_Deep Learning_Images.ipynb| Image-based deep learning
ISIC_MC_Deep Learning_MetaData_Images_ResNet_GoogleNet.ipynb| Image and metadata modelling
ISIC_MC_Deep Learning_MetaData_Images_Resnet_Feedforward.ipynb| ResNet and feedforward modelling
Image+MetaCombined.ipynb| Combined image and metadata experiments
Oversampling_only.ipynb| Oversampling experiments
No_oversampling_Resnet50.ipynb| ResNet50 without oversampling
10k_to1k_2_models.ipynb| Dataset-size and model experiments
ISIC_inference.ipynb| Model inference

🔮 Future Improvements

- Experiment with additional CNN architectures such as EfficientNet and DenseNet.
- Perform hyperparameter optimisation.
- Improve model generalisation using data augmentation.
- Compare precision, recall, F1-score and confusion matrices.
- Develop an interactive web application for image-based predictions.
- Explore explainable AI techniques such as Grad-CAM.
- Improve model performance on underrepresented classes.
