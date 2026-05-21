<div align="center">
  <img src="https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExMDM1djIzY3RnbzA0bG1kampjeWI2dWg4djZhNWo2ZXNqYXpxd3dweSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/PqQIVXwPWkcMg/giphy.gif" width="250">
</div>

<h1 align="center">🔊 VolumeHandControl</h1>

<div align="center">

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green?style=for-the-badge&logo=opencv)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Hand%20Tracking-orange?style=for-the-badge&logo=google)
![Pycaw](https://img.shields.io/badge/Pycaw-System%20Audio-red?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)

### ✨ AI Powered Hand Gesture Volume Controller

Control your system volume in real-time using hand gestures, OpenCV, MediaPipe, and Computer Vision.

</div>

---

<h2 align="center">📌 Project Overview</h2>

VolumeHandControl is a real-time Computer Vision project that allows users to control their system volume using hand gestures captured through a webcam.

The project uses:

- ✋ MediaPipe Hand Tracking
- 🎥 OpenCV Video Processing
- 🔊 Pycaw Audio Control
- 🧠 Gesture Recognition Logic

The distance between the thumb tip and index finger tip is used to dynamically increase or decrease the system volume.

---

<h2 align="center">🚀 Features</h2>

✅ Real-Time Hand Tracking  
✅ Finger Distance Detection  
✅ Dynamic Volume Control  
✅ Smooth Volume Interpolation  
✅ Live Volume Percentage Display  
✅ FPS Counter  
✅ Gesture Visualization  
✅ Beginner Friendly Project Structure  
✅ Reusable Hand Tracking Module  

---

<h2 align="center">🖼️ Hand Landmark Mapping</h2>

<p align="center">
  <img src="hand_landmarks.png" width="950">
</p>

<div align="center">

| Finger | Landmark IDs |
|---|---|
| Wrist | 0 |
| Thumb | 1, 2, 3, 4 |
| Index Finger | 5, 6, 7, 8 |
| Middle Finger | 9, 10, 11, 12 |
| Ring Finger | 13, 14, 15, 16 |
| Pinky Finger | 17, 18, 19, 20 |

</div>

---

<h2 align="center">⚙️ Technologies Used</h2>

| Technology | Purpose |
|---|---|
| Python | Core Programming |
| OpenCV | Computer Vision |
| MediaPipe | Hand Tracking |
| NumPy | Mathematical Operations |
| Pycaw | System Volume Control |

---

<h2 align="center">📂 Project Structure</h2>

```bash
VolumeHandControl/
│
├── VolumeHandControl.py
├── HandTrackingModule.py
├── hand_landmarks.png
├── requirements.txt
├── README.md
└── .gitignore
```

---

<h2 align="center">📦 Installation</h2>

### 1️⃣ Clone Repository

```bash
git clone https://github.com/Prajjwalsen/VolumeHandControl.git
```

---

### 2️⃣ Open Project Folder

```bash
cd VolumeHandControl
```

---

### 3️⃣ Create Virtual Environment

```bash
python -m venv .venv
```

---

### 4️⃣ Activate Virtual Environment

#### Windows

```bash
.venv\Scripts\activate
```

#### Linux / Mac

```bash
source .venv/bin/activate
```

---

### 5️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

<h2 align="center">▶️ How It Works</h2>

1. Webcam captures hand movement  
2. MediaPipe detects hand landmarks  
3. Distance between thumb and index finger is calculated  
4. Distance is mapped to system volume range  
5. Pycaw updates system audio in real-time  

---

<h2 align="center">🧠 Core Gesture Logic</h2>

```python
length = math.hypot(x2 - x1, y2 - y1)

vol = np.interp(length, [35, 210], [minVol, maxVol])

volume.SetMasterVolumeLevel(vol, None)
```

---

<h2 align="center">🎯 Future Improvements</h2>

- 🤚 Gesture Lock System
- 🔇 Mute Gesture
- 🎵 Media Control Gestures
- 🖱️ Virtual Mouse Integration
- 🧠 AI Gesture Recognition
- 🎮 Gesture Controlled Applications

---

<h2 align="center">📸 Output Features</h2>

✔️ Real-Time Finger Tracking  
✔️ Dynamic Volume Bar  
✔️ Volume Percentage Display  
✔️ High FPS Processing  
✔️ Smooth Gesture Response  

---

<h2 align="center">🤝 Contributing</h2>

Contributions are welcome!

If you'd like to improve this project:

1. Fork the repository  
2. Create a feature branch  
3. Commit your changes  
4. Push the branch  
5. Open a Pull Request  

---

<h2 align="center">⭐ Support</h2>

If you found this project useful:

🌟 Star the repository  
🍴 Fork the project  
📢 Share with others  

---

<h2 align="center">👨‍💻 Author</h2>

<div align="center">

## Prajjwal Sen

🎓 B.Tech CSE (AI & DS)  
💻 Computer Vision & AI Enthusiast  

GitHub:  
https://github.com/Prajjwalsen

</div>

---

<h2 align="center">📜 License</h2>

This project is licensed under the MIT License.

---

<h3 align="center">✨ Made with Python, OpenCV & Computer Vision ✨</h3>
