# Hand Tracking using OpenCV

> **Domain:** Computer Vision  
> **Tech Stack:** Python 3.10+, opencv-python, mediapipe

## Overview
This Python script utilizes OpenCV and MediaPipe to perform real-time hand tracking using a webcam. The code captures video input from the default camera, processes the frames to detect and track hand landmarks using the MediaPipe Hands module, and subsequently visualizes the landmarks on the live feed. For each detected hand, the script identifies and prints the coordinates of the landmarks, with a distinctive filled circle highlighting the first landmark (index 0). The frame rate is calculated and displayed in the corner, providing insights into the processing speed. Overall, this script combines the power of computer vision libraries to create a hands-on experience, quite literally, by bringing hand-tracking capabilities to your fingertips. It's a practical demonstration of the intersection between software and real-world interaction, opening doors to diverse applications such as virtual reality, gaming, and accessibility interface.

## Project Structure
```text
hand-tracking-using-opencv/
├── .gitignore
├── Data Sources and Artifacts/
├── Hand Tracking from Media .py
├── LICENSE
├── README.md
├── app.py
├── requirements.txt
```

## Setup & Usage
### 1. Clone the Repository
```bash
git clone https://github.com/Abrarafick/computer-vision-deep-learning-projects.git
cd computer-vision-deep-learning-projects/hand-tracking-using-opencv
```

### 2. Create a Virtual Environment & Install Dependencies
```bash
python -m venv .venv
# On Windows:
.venv\Scripts\activate
# On macOS/Linux:
# source .venv/bin/activate
pip install -r requirements.txt
```

### Run the Project
```bash
python app.py
```

## Acknowledgements
Inspired by [AI-Project-Gallery](https://github.com/KalyanMurapaka45/Hand-Tracking-Using-Opencv).
