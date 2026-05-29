# 📦 Box Quality Management & Control System

An automated system that uses a **Raspberry Pi camera** and a **YOLOv8 model** to detect and classify the condition of cardboard boxes in real time — identifying whether they are **damaged**, **in good condition**, or **not detected**.

Results are displayed in a desktop interface (Tkinter) and sent to an **OutSystems web dashboard** for monitoring and history tracking.

---

## 🔍 What it does

- Streams a live camera feed from the Raspberry Pi
- On demand, captures an image and runs it through a YOLOv8 model
- Classifies the box as:
  - ✅ Good condition (`normal_box`)
  - ❌ Damaged (`destroyed_box`)
  - ❓ Not detected / uncertain
- Sends the result, timestamp, and image to an OutSystems API
- Shows a local history table with all previous detections

---

## ⚙️ Requirements

- Python 3.8+
- Raspberry Pi running the camera Flask server (see `Embedded-System-BoxSense-AI-sensei-main/`)
- YOLOv8 model weights file: `best.pt`

Install dependencies:

```bash
pip install ultralytics opencv-python pillow requests
```

---

## 🚀 How to run

1. Make sure the Raspberry Pi camera server is running and accessible on the network.

2. In `script.py`, update the camera URL to match your Raspberry Pi's IP:

```python
camera_url = "http://<RASPBERRY_PI_IP>:5000/capture"
```

3. Place the trained model weights (`best.pt`) in the root of the project.

4. Run the application:

```bash
python script.py
```

5. Click **"Capturar e Processar Imagem"** to capture and classify a box.

---

## 📁 Project Structure

```
├── script.py                          # Main application (UI + detection logic)
├── best.pt                            # YOLOv8 trained model weights
├── Embedded-System-BoxSense-AI-sensei-main/   # Raspberry Pi Flask camera server
├── runs/detect/predict/               # Auto-generated prediction output images
└── captured_image.jpg                 # Last captured image
```

---

## 🧠 Model

Trained with **YOLOv8** on Google Colab using a dataset from [Roboflow](https://roboflow.com), with two classes: `normal_box` and `destroyed_box`. Achieves ~0.9 precision.