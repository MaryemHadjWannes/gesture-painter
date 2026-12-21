# 🖐️ Virtual Hand Painter 🎨

Draw using your hand gestures with your webcam in real-time!  
Built with Python, OpenCV, and MediaPipe.

## 🧠 Features
- ✏️ Draw with index finger
- 🛑 Stop drawing with 2 fingers
- 🎨 Change color with 3 fingers
- 🧼 Clear canvas with 5 fingers

## 🗺️ How it works

![One webcam frame through the Virtual Hand Painter](docs/diagrams/how-it-works.svg)

Each webcam frame is mirrored and sent to MediaPipe Hands, which returns 21 points on your hand. A finger counts as raised when its tip is higher than its joint. The number of raised fingers picks the tool, the stroke is drawn on a separate black canvas, and that canvas is blended 50/50 with the live frame before it is shown.

## 💻 Requirements

- Python 3.10+
- OpenCV
- MediaPipe
- NumPy

```bash
pip install -r requirements.txt
```

## ▶️ Run

Open `gesture_painter.ipynb` in Jupyter and run the cell. A window called **Virtual Painter** opens; press `q` to quit.
