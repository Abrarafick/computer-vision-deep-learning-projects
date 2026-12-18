# Respire: Chest Disease Detection

> **Domain:** Classification  
> **Tech Stack:** Python 3.10+, Flask, Jupyter Notebook, tensorflow, pandas, gdown, dvc, mlflow, notebook, numpy, matplotlib

## Overview
By [<b>Hema Kalyan Murapaka</b>](https://kalyanm45.github.io) Connect with me on social media and explore my work: **Special Thanks to GitHub Sponsors** Medical imaging has transformed healthcare by providing detailed insights into various diseases, particularly in the chest area. However, the current reliance on manual interpretation of imaging data by radiologists leads to delays, errors, and inefficiencies in diagnosing chest diseases. With a growing demand for healthcare services and a shortage of radiologists in some areas, there's an urgent need for automated systems to accurately detect and classify chest diseases from imaging data. These systems would not only improve diagnostic accuracy and efficiency but also alleviate strain on healthcare resources, enhancing patient care and outcomes.

## Project Structure
```text
respire-chest-disease-detection/
├── .dockerignore
├── .dvc/
├── .dvcignore
├── .github/
├── .gitignore
├── .jenkins/
├── Artifacts/
├── Config/
├── Dockerfile
├── Notebook_Experiments/
├── README.md
├── Respire/
├── app.py
├── docker-compose.yml
├── docs/
├── dvc.lock
├── dvc.yaml
├── main.py
├── params.yaml
├── requirements.txt
```

## Setup & Usage
### 1. Clone the Repository
```bash
git clone https://github.com/Abrarafick/computer-vision-deep-learning-projects.git
cd computer-vision-deep-learning-projects/respire-chest-disease-detection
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
jupyter notebook Notebook_Experiments/Model_Training.ipynb
```

## Acknowledgements
Inspired by [AI-Project-Gallery](https://github.com/KalyanM45/End-to-End-Chest-Disease-Classification).
