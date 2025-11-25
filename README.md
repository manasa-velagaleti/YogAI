# YogAI
README – YogAI: AI-Powered Yoga Pose Detection System

YogAI is an AI-based yoga assistant that detects a user’s yoga pose in real time using their webcam.
It uses Mediapipe BlazePose, OpenCV, and a trained SVM classifier to evaluate pose accuracy and guide users through customized routines.

This system runs locally because pose detection requires direct webcam access, which cloud hosting platforms do not support.

Features

Real-time webcam yoga pose detection

Pose classification using SVM model

Mediapipe BlazePose landmark extraction

Beginner / Intermediate / Advanced difficulty levels

Timer-based pose holding & score calculation

Side-by-side example pose display

Interactive frontend using HTML, CSS, JS, Flask templates

Technologies Used

Python 3

Flask

OpenCV

Mediapipe

Scikit-learn

HTML / CSS / JavaScript

Jinja Templates

Project Structure
YogAI/
│
├── app.py  (Main Flask application)
├── app1.py (Alternate Flask version)
├── pose_classifier.pkl
├── pose_list.txt
├── pose_difficulty_list.txt
│
├── example_poses/
│     └── <pose images>
│
├── templates/
│     ├── index.html
│     ├── beginner.html
│     ├── intermediate.html
│     ├── advanced.html
│     ├── b_stream.html
│     ├── i_stream.html
│     ├── a_stream.html
│     └── <single pose info pages>
│
└── static/
      ├── images/
      ├── css/
      └── js/

Installation Guide
1. Install Python Dependencies

If you have a requirements.txt:

pip install -r requirements.txt


Or manually:

pip install flask mediapipe opencv-python scikit-learn numpy


Make sure Python 3.8+ is installed.

Running the Project
Step 1 — Open Terminal

Navigate to the project folder:

cd path/to/project

Step 2 — Run the Flask App

You can run either file:

python3 app.py


or

python3 app1.py

Step 3 — Open the Web App

The terminal will show something like:

 * Running on http://127.0.0.1:5000/


Open this URL in your browser:

 http://127.0.0.1:5000

or
 http://localhost:5000

 How the System Works

User selects difficulty level (Beginner / Intermediate / Advanced)

The system loads pose list from:

pose_list.txt

pose_difficulty_list.txt

Webcam starts streaming through /video_feed_* endpoints

Mediapipe extracts pose landmarks

SVM classifier predicts pose

Accuracy, example image, and timers appear on screen

User performs the pose while accuracy score updates

Important Notes

This app cannot be deployed fully on cloud because:

Cloud servers do not support webcam access.

Mediapipe + OpenCV + live streaming requires local hardware.

The professor-approved approach is to submit a working local version.

This is why:
You run the app → It generates a local URL → You interact with the interface in your browser.


📄 License

This project is developed for
ITCS 6150/8150 — Artificial Intelligence Term Project, Fall 2025
