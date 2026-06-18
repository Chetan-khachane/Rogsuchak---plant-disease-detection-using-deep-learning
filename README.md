# Plant Disease Detection System

A  deep learning application that detects and classifies **88 distinct plant and fruit diseases** in real time. The system leverages **Transfer Learning** with a pretrained **ConvNeXtV2** architecture, served via a low-latency **FastAPI** pipeline, and features a responsive **React** web frontend for instant camera-based or file-upload diagnoses.

## 🚀 Features

*   **Multi-Class Detection:** Supports 88 target disease classes across multiple crop and plant species.
*   **Dual Data Ingestion:** Accepts real-time photo capture from user cameras or manual image uploads from local storage.
*   **Transfer Learning Pipeline:** Utilizes a fine-tuned ConvNeXtV2 deep learning architecture for high-accuracy predictions.
*   **High-Speed Inference:** Optimized asynchronous model serving layer using FastAPI to eliminate bottlenecks.
*   **Decoupled Architecture:** Separated React client and Python backend to guarantee high modularity and a lag-free UI.

## 📊 Dataset

The model was trained on the **Plant Disease Classification Merged Dataset** hosted on Kaggle, containing thousands of annotated high-resolution agricultural images. 
*   **Source:** [Kaggle Dataset Link](https://kaggle.com)

## 🛠️ Tech Stack

*   **Frontend:** React, HTML5 Camera API, Axios, Tailwind CSS
*   **Backend:** FastAPI (Python), Uvicorn
*   **Machine Learning:** PyTorch / TensorFlow, ConvNeXtV2, Torchvision, OpenCV

## 📂 Project Structure

```text
├── .gitignore
├── LICENSE                  # MIT License
├── README.md                # Project documentation
├── local.py                 # Local client execution script / image capturing testing tool
└── main.py                  # Core backend FastAPI application, model serving, and evaluation logic
```

## ⚙️ Installation & Setup

### Prerequisites
*   Python 3.9+
*   Node.js v16+ (If running the standalone React frontend repository)

### 1. Clone & Environment Setup
1. Clone the repository to your local machine:
   ```bash
   git clone https://github.com
   cd Rogsuchak---plant-disease-detection-using-deep-learning
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```
3. Install required Python packages:
   ```bash
   pip install fastapi uvicorn torch torchvision opencv-python pillow
   ```

### 2. Running the Application
*   **To run the primary FastAPI backend server:**
    ```bash
    uvicorn main:app --reload
    ```
    *The interactive API documentation will be available at `http://127.0.0`.*

*   **To run local scripts / webcam testing interfaces:**
    ```bash
    python local.py
    ```

## 💡 What I Learned

*   **Fine-Tuning Deep CNNs:** Gained hands-on experience using state-of-the-art ConvNeXtV2 structures for custom domain-specific datasets.
*   **Asynchronous API Design:** Engineered low-latency model inference endpoints capable of running computer vision pipelines efficiently inside FastAPI.
*   **Full-Stack Engineering:** Developed and decoupled client-server communications to deploy full-stack, production-ready software systems.
*   **Data Pipeline Management:** Built image normalization, validation, and augmentation routines to handle varying external image constraints.
