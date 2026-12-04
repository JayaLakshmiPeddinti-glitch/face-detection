# Face Detection Using Python and OpenCV

## 📌 Project Description
This project is a real-time face detection application developed using Python and OpenCV. It uses your computer's webcam to detect human faces and highlights them with rectangular bounding boxes.

## ✨ Features
- Real-time face detection using a webcam.
- Uses OpenCV Haar Cascade Classifier.
- Highlights detected faces with blue rectangles.
- Press the **ESC** key to exit the application.

## 🛠️ Technologies Used
- Python
- OpenCV
- Computer Vision
- Haar Cascade Classifier

## 📂 Project Structure

```text
face-detection/
│
├── main.py
├── requirements.txt
├── haarcascade_frontalface_default.xml
├── README.md
├── LICENSE
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the repository
```bash
git clone https://github.com/YOUR-USERNAME/face-detection.git
cd face-detection
```

### 2. Create a virtual environment
```bash
python -m venv .venv
```

### 3. Activate the virtual environment

**Windows:**
```powershell
.venv\Scripts\activate
```

### 4. Install dependencies
```bash
pip install -r requirements.txt
```

### 5. Run the project
```bash
python main.py
```

## 🎮 Controls

| Key | Action |
|---|---|
| ESC | Exit the application |

## 📷 How It Works
1. The application accesses the computer's webcam.
2. OpenCV captures video frames.
3. The Haar Cascade Classifier detects faces.
4. Blue rectangular boxes are drawn around detected faces.
5. Press ESC to close the application.

## 📋 Requirements
- Python 3.x
- Webcam
- OpenCV

## 👩‍💻 Author
**Your Name**

## 📜 License
This project is licensed under the MIT License.

---
⭐ If you like this project, consider giving it a star on GitHub!
