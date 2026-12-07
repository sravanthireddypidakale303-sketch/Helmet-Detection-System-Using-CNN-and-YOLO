# Helmet Detection Using CNN and YOLO

## Project Overview
This project detects helmet usage using Deep Learning models. It combines CNN-based image classification and YOLO-based object detection with a Flask web application.

## Technologies Used
- Python
- TensorFlow / Keras
- YOLO (Ultralytics)
- Flask
- HTML
- CSS
- JavaScript
- Pillow
- NumPy

## Features
- Helmet classification using CNN
- Helmet detection using YOLO
- Image upload through a web interface
- Prediction confidence display
- Detection result visualization
- Flask frontend and backend integration

## Project Structure
```text
Helmet-Detection/
├── app.py
├── requirements.txt
├── README.md
├── models/
├── templates/
└── static/
```

## Installation
```bash
pip install -r requirements.txt
```

## Run the Application
```bash
python app.py
```

Open the displayed Flask address in your browser.

## Models
Place your trained CNN and YOLO model files inside the `models/` directory.

## Note
The trained model files and dataset are not included in this repository unless explicitly added. Refer to the project setup instructions to obtain them.
