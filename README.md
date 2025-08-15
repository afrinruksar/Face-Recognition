# Face Recognition

A deep learning-based Face Recognition system built using Python and TensorFlow/Keras.  
This project detects and recognizes faces from images or real-time webcam input.

---

## 📌 Features
- Detects faces from images or webcam.
- Recognizes known faces using a trained deep learning model.
- Easily extendable with new face data.
- Supports `.h5` Keras model files.

---

## 📂 Project Structure
face-recognition/
│
├── face/ # Main project folder
│ ├── best_model.h5 # Trained model (not included, download separately)
│ ├── detect_faces.py # Face detection script
│ ├── train_model.py # Model training script
│ └── requirements.txt # Python dependencies
│
├── README.md # Project documentation
└── ...

---

## 🚀 Getting Started

### 1️⃣ Clone the repository
```bash
git clone https://github.com/afrinruksar/Face-Recognition.git
cd Face-Recognition

2️⃣ Install dependencies

Make sure you have Python 3.8+ installed, then run:

pip install -r requirements.txt

3️⃣ Download the trained model

The trained model file (best_model.h5) is not included in this repository because it exceeds GitHub's file size limit.

📥 Download here: Google Drive Link
Place it inside the face/ folder:

face/best_model.h5

4️⃣ Run the project

To recognize faces using your webcam:

python face/detect_faces.py

🛠 Technologies Used

Python

TensorFlow / Keras

OpenCV

NumPy

Pandas

📄 License

This project is licensed under the MIT License.

✨ Author
Afrin Ruksar
GitHub: afrinruksar
