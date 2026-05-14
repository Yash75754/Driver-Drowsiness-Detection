🌟 Project Overview

Welcome to the Driver Drowsiness Detection System 🚗😴

This project is an advanced Computer Vision + Artificial Intelligence system that detects whether a driver is sleepy or not in real-time using a webcam feed.

The system continuously monitors the driver's eyes and facial movements.
If the eyes remain closed for a certain period, an alert sound is triggered automatically to wake up the driver and prevent accidents.

💡 Why This Project is Important?

Road accidents caused by driver drowsiness are one of the biggest safety issues worldwide.

This AI-powered system helps by:

✅ Monitoring eye movement in real-time
✅ Detecting sleepiness instantly
✅ Triggering alert alarms automatically
✅ Improving road safety using AI

🧠 AI Workflow
Webcam Video Feed
        ↓
Face Detection
        ↓
Eye Detection
        ↓
Eye Aspect Ratio Calculation
        ↓
Drowsiness Detection
        ↓
Alert System Triggered
📂 Project Structure
Driver-Drowsiness-Detection/
│
├── drowsiness_detect.py
├── face_and_eye_detector_single_image.py
├── face_and_eye_detector_webcam_video.py
├── requirements.txt
├── haarcascades/
├── audio/
├── images/
└── README.md
🚀 Key Features

✅ Real-Time Driver Monitoring
✅ Eye Detection using OpenCV
✅ Face Detection using Haar Cascade
✅ Drowsiness Detection using Eye Aspect Ratio (EAR)
✅ Alert Sound System
✅ Live Webcam Processing
✅ Computer Vision Based Safety System
✅ AI-Powered Accident Prevention

📸 System Preview
🚗 Real-Time Driver Monitoring

👁️ Eye Detection System

⚠️ Drowsiness Alert System

📊 Data Visualization & Analysis

The project can also include Data Visualization Dashboards 📈

Visualization helps analyze:

Eye blink frequency
Drowsiness trends
Detection accuracy
Alert frequency
Driver monitoring statistics
📈 1. Eye Aspect Ratio (EAR) Graph

This graph visualizes eye openness over time.

Insights

✅ Lower EAR indicates closed eyes
✅ Continuous low EAR means drowsiness
✅ Helps detect driver fatigue accurately

📉 2. Drowsiness Detection Timeline

This visualization shows the duration of drowsiness events.

📊 3. Alert Trigger Analysis

This graph shows how many times alerts were triggered during monitoring.

🤖 Technologies Used
Technology	Purpose
Python	Core Programming
OpenCV	Computer Vision
Dlib	Facial Landmark Detection
NumPy	Numerical Operations
SciPy	Distance Calculations
Pygame	Alert Sound System
Haar Cascades	Face & Eye Detection
🧠 Core AI Concept

The project uses:

👁️ Eye Aspect Ratio (EAR)

EAR helps determine whether the driver's eyes are:

✅ Open
❌ Closed

If the eye remains closed for too long, the system identifies the driver as drowsy.

📌 Drowsiness Detection Logic

The system calculates the Eye Aspect Ratio continuously.

Detection logic source:

⚙️ Real-Time Webcam Detection

The project uses webcam video feed for live monitoring.

Webcam processing source:

👁️ Face & Eye Detection

The project uses OpenCV Haar Cascades for detecting:

✅ Faces
✅ Eyes

Single image detection source:

🔊 Alert System

If the driver becomes drowsy:

🚨 Alarm sound starts automatically
🚨 Warning message appears on screen
🚨 System continues monitoring

Alert implementation source:

📊 Visual Analytics Included
Visualization	Purpose
EAR Graph	Eye monitoring
Alert Frequency	Drowsiness analysis
Detection Timeline	Driver fatigue trends
Face Detection Visualization	Real-time monitoring
🖥️ System Workflow
🔹 Step 1 — Start Webcam

The system captures live video feed using OpenCV.

🔹 Step 2 — Detect Face

Face detection is performed using Haar Cascade classifiers.

🔹 Step 3 — Detect Eyes

Eye regions are extracted from the detected face.

🔹 Step 4 — Calculate EAR

The Eye Aspect Ratio is computed using facial landmarks.

🔹 Step 5 — Detect Drowsiness

If EAR remains below threshold for several frames:

🚨 Alarm is triggered

📦 Installation Guide
1️⃣ Clone Repository
git clone https://github.com/your-username/Driver-Drowsiness-Detection.git
2️⃣ Navigate to Folder
cd Driver-Drowsiness-Detection
3️⃣ Install Requirements
pip install -r requirements.txt

Requirements source:

4️⃣ Run the Detection System
python drowsiness_detect.py
📊 Expected Output

After running the system:

✅ Webcam opens automatically
✅ Driver face is detected
✅ Eye tracking starts
✅ Drowsiness is monitored
✅ Alert sound triggers if driver sleeps

🎯 Learning Outcomes

This project helps in understanding:

📌 Computer Vision
📌 OpenCV
📌 Dlib Facial Landmarks
📌 Real-Time AI Systems
📌 Eye Tracking
📌 Human Monitoring Systems
📌 Safety AI Applications

🔥 Future Improvements

🚀 Mobile App Integration
🚀 Real-Time Analytics Dashboard
🚀 Driver Identity Recognition
🚀 Cloud Monitoring
🚀 Night Vision Support
🚀 Deep Learning Detection Models
🚀 IoT Vehicle Integration

👨‍💻 Author
Yash 🚀
Machine Learning & AI Enthusiast
⭐ Support the Project

If you like this project:

⭐ Star the repository
🍴 Fork the project
📢 Share with others

📜 Disclaimer

This project is developed for educational and research purposes only.
It should not replace professional vehicle safety systems.
