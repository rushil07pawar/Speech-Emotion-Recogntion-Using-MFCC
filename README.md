# Speech-Emotion-Recogntion-Using-MFCC
Speech Emotion Recognition system using MFCC feature extraction with CNN and SVM models to classify human emotions from speech audio. The project combines deep learning and machine learning techniques for accurate emotion detection and audio signal analysis.
# Speech Emotion Recognition using MFCC, CNN, SVM and Deep Learning

## Project Overview

This project is a Speech Emotion Recognition (SER) system developed using Deep Learning and Machine Learning techniques.
The system detects human emotions from speech audio using MFCC feature extraction and models such as CNN, BiLSTM, and SVM.

The project supports both English and Hindi speech emotion datasets and provides an interactive Gradio interface for prediction.

---

## Features

* Speech Emotion Recognition using audio input
* Supports English and Hindi datasets
* MFCC, Chroma, Mel Spectrogram, Spectral Contrast, and Tonnetz feature extraction
* Deep Learning using BiLSTM
* Audio augmentation techniques
* Gradio-based interactive interface
* Model training for:

  * Male dataset
  * Female dataset
  * Combined dataset
* Automatic dataset download using KaggleHub
* Google Drive integration for dataset storage

---

## Technologies Used

* Python
* TensorFlow / Keras
* Scikit-learn
* Librosa
* NumPy
* Pandas
* Matplotlib
* Gradio
* KaggleHub

---

## Dataset Information

### English Emotion Datasets

The following datasets are automatically downloaded using KaggleHub:

1. RAVDESS
2. TESS
3. CREMA-D
4. SAVEE

### Hindi Dataset

Download the Hindi dataset from the following Google Drive link:

https://drive.google.com/drive/folders/1XB8RUfkm3w0OJRKbr6-iKxTBqBa2VoBy?usp=sharing

After downloading, place the Hindi dataset folder inside:

/content/drive/MyDrive/HindiSER/my Dataset

---

## Folder Structure

```bash
HindiSER/
│
├── datasets/
│   ├── ravdess/
│   ├── tess/
│   ├── cremad/
│   └── savee/
│
├── my Dataset/
│   └── Hindi audio files
│
├── features_Male.csv
├── features_Female.csv
├── features_Combined.csv
│
├── model_Male.h5
├── model_Female.h5
├── model_Combined.h5
│
├── scaler_Male.pkl
├── scaler_Female.pkl
├── scaler_Combined.pkl
│
└── main.ipynb
```

---

## Installation Steps

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git
```

### Step 2: Open Google Colab

Open the notebook in Google Colab.

### Step 3: Install Required Libraries

Run the following command:

```python
!pip install librosa kagglehub gradio tensorflow scikit-learn joblib seaborn
```

### Step 4: Mount Google Drive

```python
from google.colab import drive
drive.mount('/content/drive')
```

### Step 5: Add Hindi Dataset

1. Download the Hindi dataset from the Google Drive link.
2. Upload the dataset folder to:

```bash
/content/drive/MyDrive/HindiSER/my Dataset
```

### Step 6: Run the Notebook

Run all cells sequentially.

The notebook will:

* Download English datasets
* Extract features
* Train models
* Save trained models
* Launch the Gradio interface

---

## Feature Extraction

The following audio features are extracted:

* MFCC
* Chroma Features
* Mel Spectrogram
* Spectral Contrast
* Tonnetz Features

---

## Audio Augmentation Techniques

The project uses multiple augmentation methods:

* Pitch Shifting
* Time Stretching
* Noise Addition

---

## Model Architecture

The Deep Learning model consists of:

* Bidirectional LSTM Layers
* Dense Layers
* Dropout Layers
* Batch Normalization

Optimizer Used:

* Adam Optimizer

Loss Function:

* Categorical Crossentropy

---

## Running the Gradio Interface

After training completes, Gradio launches automatically.

You can:

* Upload audio
* Record voice
* Select dataset split
* Predict emotions
* View waveform and probabilities

---

## Common Error and Solution

### Error

```python
NameError: name 'load_hindi_dataset' is not defined
```

### Solution

This error occurs because the dataset loader functions are missing.

Add the following functions before dataset assembly:

* load_hindi_dataset()
* parse_ravdess()
* parse_cremad()
* parse_tess()
* parse_savee()

These functions are required to load and organize datasets correctly.

---

## Future Improvements

* Real-time emotion recognition
* Transformer-based models
* Mobile application deployment
* Noise robust training
* Multilingual SER system

---

## Author

Rushil Dileep Pawar

BE Artificial Intelligence and Data Science

Mumbai University

---

## License

This project is developed for educational and research purposes.
