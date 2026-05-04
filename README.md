# 🚦 Traffic Violation Detection System

An AI-powered real-time traffic monitoring system that detects multiple traffic violations, generates challans, and sends automated email alerts with evidence.

---

## 📌 Overview

This system uses Computer Vision and Deep Learning to monitor road traffic in real-time and detect violations such as:

* 🚫 Red Light Jump
* 🪖 No Helmet
* 🚗 Over Speeding
* 🔁 Wrong Direction
* 🛣️ Lane Crossing

It automatically generates challans, stores evidence, and sends email notifications.

---

## 🚀 Features

* ✅ Real-time vehicle detection using YOLO
* ✅ Multi-violation detection per vehicle
* ✅ Speed estimation using tracking
* ✅ Lane detection & wrong direction detection
* ✅ Red light violation detection
* ✅ Helmet detection system
* ✅ Evidence image generation
* ✅ Automatic challan generation
* ✅ Email alert system with attached proof
* ✅ SQLite database for history tracking
* ✅ Live video streaming dashboard (Flask)

---

## 🧠 Tech Stack

**Languages:**

* Python

**Frameworks & Libraries:**

* Flask
* OpenCV
* NumPy
* PyTorch
* YOLO (Ultralytics)
* Transformers (Mask2Former)

**Database:**

* SQLite

**Other:**

* SMTP (Email automation)
* REST APIs

---

## 🏗️ System Architecture

1. Video input (Camera / Video / Stream)
2. Vehicle Detection (YOLO)
3. Tracking (ByteTracker)
4. Violation Detection Engine
5. Evidence Capture
6. Database Storage
7. Challan Generation
8. Email Notification

---

## ⚙️ Installation

```bash
git clone https://github.com/yourusername/traffic-violation-detection-system.git
cd traffic-violation-detection-system
pip install -r requirements.txt
```

---

## ▶️ Run the Project

```bash
python app.py
```

Open browser:

```
http://localhost:5000
```

---

## 📂 Project Structure

```
├── app.py
├── helmet_detection.py
├── overspeed.py
├── wrong_lane.py
├── red_light_jump.py
├── templates/
├── uploads/
├── evidence/
├── traffic_history.db
```

---

## 📸 Output

* Annotated live video stream
* Violation logs
* Evidence images
* Challan records

---

## 📧 Email Notification

The system sends automated emails with:

* Violation type
* Fine amount
* Vehicle number
* Timestamp
* Evidence image

---

## 📊 Database Tables

* `violations`
* `vehicles`
* `challans`

---

## 🔥 Key Highlights

* Handles **multiple violations per vehicle**
* Real-time performance optimization
* Modular architecture
* Scalable system design

---

## 📈 Future Improvements

* 🚀 License Plate Recognition (ANPR)
* ☁️ Cloud deployment
* 📱 Mobile app integration
* 🔍 AI model accuracy improvements

---

## 👨‍💻 Author

**Girivardhan Reddy**
AI/ML Developer | Java Full Stack Developer

* GitHub: https://github.com/Girivardhan-Reddy
* LinkedIn: https://www.linkedin.com/in/girivardhan-reddy

---

## ⭐ If you like this project, give it a star!
