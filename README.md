# Breast Cancer Detection Using Deep Learning

## Overview

This project is an AI-powered Breast Cancer Detection System that analyzes breast ultrasound images using Deep Learning techniques. The system performs image processing, segmentation, and classification to assist in identifying potential breast cancer cases.

The application consists of a FastAPI backend, a React frontend, and Deep Learning models built using PyTorch.

## Features

* Upload breast ultrasound images
* Automated image preprocessing
* Tumor segmentation
* Benign/Malignant classification
* Prediction history storage using MongoDB
* Downloadable medical reports
* Interactive web interface

## Tech Stack

### Backend

* Python
* FastAPI
* PyTorch
* OpenCV
* MongoDB

### Frontend

* React.js
* JavaScript
* HTML/CSS

### Machine Learning

* CNN-based Classification Model
* Segmentation Model
* Breast Ultrasound Images Dataset (BUSI)

## Project Structure

```text
backend/
frontend/
weights/
uploads/
fast_train.py
requirements.txt
docker-compose.yml
```

## Installation

### Clone Repository

```bash
git clone https://github.com/Shreyanshyadav04/breast-cancer-detection-using-deep-learning.git
cd breast-cancer-detection-using-deep-learning
```

### Create Virtual Environment

```bash
python -m venv env
```

### Activate Environment

Windows:

```bash
env\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Install Frontend Dependencies

```bash
cd frontend
npm install
```

## Running the Application

### Start Backend

```bash
python -m uvicorn backend.main:app --reload
```

### Start Frontend

```bash
cd frontend
npm start
```

## Dataset

This project uses the BUSI (Breast Ultrasound Images) Dataset.

Due to dataset size restrictions, the dataset is not included in this repository.

## Model Weights

Large trained model files are excluded from GitHub because of file size limitations.

To generate weights:

```bash
python fast_train.py
```

## Results

The system can:

* Segment suspicious regions in ultrasound images
* Classify images as Benign or Malignant
* Generate prediction reports

## Future Improvements

* Higher accuracy models
* Cloud deployment
* Multi-class classification
* Real-time inference

## Author

Shreyansh Yadav

## License

This project is intended for educational and research purposes.
