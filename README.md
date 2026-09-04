# 🎯 Engagement Analyzer

An AI-powered Engagement Analyzer designed to detect and analyze human engagement, emotions, and activities using Computer Vision and Machine Learning.

The system uses deep learning models and real-time video/image processing to monitor facial expressions and engagement levels.

---

## 🚀 Features

- Real-time engagement detection
- Emotion recognition using Deep Learning
- Person/Object detection using YOLOv8
- Video and image processing using OpenCV
- User authentication system
- Admin dashboard
- Session analysis and reporting
- Database integration using SQLite
- Interactive web interface

---

## 🛠️ Technologies Used

### Frontend
- HTML
- CSS
- JavaScript

### Backend
- Python
- Flask

### Artificial Intelligence & Machine Learning
- TensorFlow / Keras
- YOLOv8
- Ultralytics
- OpenCV

### Database
- SQLite
- Flask-SQLAlchemy

---

## 📁 Project Structure

```text
engagement_analyzer/
│
├── app.py                    # Main Flask application
├── app2.py                   # Alternative application version
├── engagement.py             # Engagement analysis logic
├── init_db.py                # Database initialization
│
├── emotion_model.hdf5        # Emotion recognition model
├── model.pt                  # Custom trained model
├── yolov8n.pt                # YOLOv8 model
│
├── database.db               # SQLite database
├── requirements.txt          # Python dependencies
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── templates/
│   ├── base.html
│   ├── login.html
│   ├── dashboard.html
│   └── admin_panel.html
│
└── README.md
