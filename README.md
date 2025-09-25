# 🎤 Lip-Sync Detection in Video with CNN

This project implements a **Lip-Sync Detection model** using **deep learning**.  
The goal is to determine whether the **spoken audio** is **synchronized** with the **lip movements** in a video.  

The model uses:
- **CNN branch** → Extracts spatial features from cropped lip-region frames.  
- **RNN (BiLSTM) branch** → Extracts temporal features from audio (MFCCs / spectrogram).  
- **Fusion Layer** → Combines video and audio features for final classification (Synced / Not Synced).  

---

## 🚀 Features
- End-to-end deep learning pipeline in **TensorFlow / Keras**.  
- Modular design: separate **video CNN** and **audio RNN** branches.  
- Fusion-based classification (`Synced` vs `Not Synced`).  
- Dummy data generator included (for quick Colab runs).  
- Ready for extension with real video + audio datasets (e.g., LRS2, GRID).  

---

## 📂 Project Structure
├── lip_sync_detection.ipynb # Main Google Colab notebook
├── lip_sync_model.py # Model architecture (CNN + RNN + Fusion)
├── utils/ # Utility functions (data loading, preprocessing)
├── README.md # Project documentation
└── requirements.txt # Python dependencies
