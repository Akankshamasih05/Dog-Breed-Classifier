# Dog Breed Classifier

A Flask web application that identifies dog breeds from images using a MobileNet-based deep learning model trained on 30 dog breeds.

## Overview

Upload a photo of a dog and the app returns the top 5 predicted breeds along with their confidence percentages. The model is built using transfer learning on MobileNet and trained on a dataset of 30 dog breeds.

## Supported Breeds

Afghan Hound, Basenji, Basset, Beagle, Bloodhound, Boxer, Bull Mastiff, Chihuahua, Collie, Doberman, French Bulldog, German Shepherd, Golden Retriever, Great Dane, Irish Water Spaniel, Italian Greyhound, Kerry Blue Terrier, Labrador Retriever, Miniature Pinscher, Miniature Poodle, Old English Sheepdog, Pug, Rottweiler, Saint Bernard, Samoyed, Shih-tzu, Siberian Husky, Standard Poodle, Tibetan Mastiff, Yorkshire Terrier

## Features

- Image upload via web interface
- Top-5 breed predictions with confidence scores
- MobileNet transfer learning model (~88MB)
- Flask backend with Jinja2 templates
- Automatic cleanup of old uploaded images

## Tech Stack

| Component | Technology |
|---|---|
| Backend | Flask |
| Deep Learning | TensorFlow 2.3, Keras |
| Model Architecture | MobileNet (transfer learning) |
| Image Processing | Pillow, NumPy |
| Frontend | HTML, Bootstrap, jQuery |
| Deployment | Gunicorn, Heroku (Procfile) |

## Project Structure

```
dog-breed-classifier/
├── app.py                        # Flask routes
├── utils.py                      # Model loading and prediction pipeline
├── smart_model_mobile.h5         # Trained MobileNet model
├── final_model_building.ipynb    # Model training notebook
├── requirements.txt
├── runtime.txt
├── Procfile                      # Heroku deployment config
├── static/
│   ├── images/                   # Static assets
│   └── uploads/                  # Uploaded images (auto-cleared)
└── templates/
    ├── main.html
    ├── breed.html
    ├── predict.html
    └── base.html
```

## Installation

```bash
# Clone the repository
git clone https://github.com/Akankshamasih05/Dog-Breed-Classifier.git
cd Dog-Breed-Classifier

# Install dependencies
pip install -r requirements.txt

# Run the app
python app.py
```

The app runs at `http://localhost:8000`.

## How It Works

1. User uploads a dog image via the `/predict` route
2. Image is resized to 299x299 and normalized to [0, 1]
3. The MobileNet model predicts probabilities across 30 classes
4. Top 5 predictions are extracted and displayed with confidence scores
5. Old uploads are automatically cleaned up if more than 5 files accumulate

## Model Details

- Architecture: MobileNet (transfer learning)
- Input size: 299 x 299 x 3
- Output: 30 breed classes
- Training notebook: `final_model_building.ipynb`

## Author

**Akankshamasih05**
