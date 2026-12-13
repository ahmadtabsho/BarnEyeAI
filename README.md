# BarnEyeAI

This project leverages advanced deep learning and machine learning techniques to revolutionize agriculture and livestock sectors. Using the YOLOv8 model for real-time livestock counting, it reduces errors and enhances efficiency. Traditional animal counting methods are time-consuming and error-prone, especially in large farms, leading to high labor costs.

The project includes a Flask web application, enabling easy interaction with the deep learning model. Flask provides a user-friendly interface for performing animal counts, allowing flexible management from anywhere.

BarnEye AI, not only improves efficiency but also enhances animal welfare and management. Accurate data-driven decisions help maintain animal health and reduce operational costs. This project represents a significant step towards digital transformation in agriculture, with potential for future applications and sustainability.

## Example output

![Detected sheep](detected_sheeps.jpg)

## How it works

Separate YOLOv8 models are used for cows, chickens and sheep. Each image is passed through the matching model with ByteTrack, and the number of unique track IDs is the animal count. The Flask page has one button per animal and shows the annotated image with the count.

| Path | Purpose |
|------|---------|
| `app.py` | Flask web app |
| `count_cows.py`, `count_chickens.py`, `count_sheeps.py` | Detection and counting |
| `templates/` | Web pages |
| `confusion_matrix*.png` | Evaluation results |
| `Cow/`, `Chicken/`, `Sheep/` | Sample inputs |

## Run it

```bash
pip install flask ultralytics opencv-python
python app.py
```

Before running, download the model weights (`best.pt`) from the link below and set `model_path` and `file_path` in each `count_*.py` file to their location on your machine. The app opens at `http://localhost:5000`.

## Presentation

For a detailed overview of the project, please view our [Canva Presentation](https://www.canva.com/design/DAGHQygBqFc/_h9vK5uXPwn0jFi2KomfOQ/edit?utm_content=DAGHQygBqFc&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton).

## Models and datasets

https://drive.google.com/drive/folders/1xXggrBlf8VvEZJ5qbTQS3GdWFzgg9Ptt?usp=drive_link
