# Streamlit To-Do Web App

A lightweight, multi-page To-Do web application built with **Python** and **Streamlit**, featuring persistent file storage and a bonus webcam-to-grayscale filter app.

## Features
- **Add & Complete Tasks:** Real-time task management backed by `todos.txt` via a modular backend (`functions.py`).
- **Multi-Page Navigation:** Automatic sidebar routing using Streamlit's `pages/` directory (`pages/about.py`).
- **Responsive Design:** Adapts cleanly to both desktop and mobile viewports.
- **Bonus Grayscale Camera App (`bonus19_2.py`):** Captures webcam photos in-browser and converts them to grayscale using Pillow (`PIL`).

## Run Locally
```bash
pip install -r requirements.txt
streamlit run web.py
