# AI Photo Editor using OpenCV and Streamlit

## Overview

This project is an AI Photo Editor web application built using Python, OpenCV, and Streamlit. It allows users to upload an image and perform various image processing operations in real time through an interactive user interface.

## Features

* Upload and edit images
* Resize images dynamically
* Adjust brightness and contrast
* Apply filters:

  * Grayscale
  * Blur
  * Sharpen
  * Warm effect
* Portrait mode (background blur using face detection)
* Advanced effects:

  * Edge detection
  * Cartoon effect
  * Sketch effect
* Image transformations:

  * Rotate
  * Flip (horizontal and vertical)
* Zoom functionality
* Download edited image

## Project Flow

Upload Image → Adjust Settings → Apply Filters → Preview → Download

## Tech Stack

* Python
* OpenCV
* Streamlit
* NumPy
* PIL

## Installation

1. Clone the repository:

```
git clone https://github.com/your-username/ai-photo-editor-opencv-streamlit.git
```

2. Navigate to the project folder:

```
cd ai-photo-editor-opencv-streamlit
```

3. Install dependencies:

```
pip install -r requirements.txt
```

## Run the Application

```
streamlit run app.py
```

## File Structure

```
ai-photo-editor-opencv-streamlit/
│── app.py
│── requirements.txt
│── README.md
│── assets/
```

## Future Improvements

* Add AI-based background removal
* Add filters using deep learning
* Add image history (undo/redo)
* Deploy on cloud platforms

## Author

Gayathri Polepalli

## License

This project is open-source and available under
