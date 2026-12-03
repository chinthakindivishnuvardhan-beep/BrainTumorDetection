# Brain Tumor Detection Using MRI Images

A Machine Learning and Deep Learning-based project for classifying brain MRI images to identify the presence of brain tumors.

## About the Project

Brain tumor detection using MRI images is an image classification task that helps identify whether a brain MRI scan indicates a tumor.

This project explores image classification using Convolutional Neural Networks (CNN) and transfer learning techniques to classify MRI images into two categories: **Tumor** and **No Tumor**.

## Objectives

- Classify brain MRI images into tumor and no-tumor categories.
- Understand image preprocessing and classification techniques.
- Implement CNN-based image classification.
- Explore transfer learning using EfficientNetB0.
- Evaluate model performance using classification metrics.

## Dataset

The project uses a Brain MRI image dataset containing two categories:

| Category | Description |
|---|---|
| Yes | MRI images showing brain tumors |
| No | MRI images without brain tumors |

### Dataset Structure

```text
brain_tumor_dataset/
│
├── yes/
│   ├── image1.jpg
│   ├── image2.jpg
│   └── ...
│
└── no/
    ├── image1.jpg
    ├── image2.jpg
    └── ...
```

**Dataset Source:** [Brain Tumor Detection Dataset – Kaggle](https://www.kaggle.com/datasets/navoneel/brain-mri-images-for-brain-tumor-detection)

The dataset is organized into two folders based on the presence or absence of tumors.

*Note: The dataset is not included in this repository. Download it from the source above and place it in the appropriate directory before running the notebook.*

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab
- Jupyter Notebook

## Project Workflow

1. Dataset collection and exploration
2. Image preprocessing
3. Data preparation
4. CNN model development
5. Transfer learning using EfficientNetB0
6. Model training and evaluation
7. Performance visualization

## Repository Structure

```text
Brain-Tumor-Detection-ML/
│
├── notebooks/
│   └── brain_tumor_classification.ipynb
│
├── dataset/
│   └── README.md
│
├── results/
│   └── README.md
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation

Clone the repository:

```bash
git clone https://github.com/chinthakindivishnuvardhan-beep/Brain-Tumor-Detection-ML.git
```

Navigate to the project directory:

```bash
cd Brain-Tumor-Detection-ML
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

## Running the Project

1. Download the dataset from the Kaggle link provided above.
2. Extract the dataset into the appropriate directory.
3. Open the notebook using Google Colab or Jupyter Notebook.
4. Update the dataset path if required.
5. Run the notebook cells sequentially.
6. Train and evaluate the classification models.

## Results

Model performance and evaluation results will be documented here after running the notebook.

Evaluation may include:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Future Improvements

- Improve classification performance.
- Experiment with additional machine learning and deep learning architectures.
- Add more MRI images for better model evaluation.
- Explore explainable AI techniques for model interpretability.

## Disclaimer

This project is developed for educational and academic purposes only. It is not intended to replace professional medical diagnosis or clinical decision-making.

## Author

**Chinthakindi Vishnu Vardhan**

B.Tech – Computer Science and Engineering (AI & ML)  
Marwadi University

- GitHub: [chinthakindivishnuvardhan-beep](https://github.com/chinthakindivishnuvardhan-beep)
- LinkedIn: [Vishnu Vardhan](https://www.linkedin.com/in/vishnu-vardhan-chinthakindi-871784321)
