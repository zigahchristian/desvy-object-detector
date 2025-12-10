Desvy International School -- Browser-Based Object Detection

Real-time object detection in your web browser using TensorFlow.js and
the COCO-SSD model. This project uses your device's webcam to detect 80+
object categories with a modern UI built using TailwindCSS.

## 📸 Live Object Detection in the Browser

This web application loads a pre-trained AI model (COCO-SSD) directly in
the browser---no backend required. Users can:

-   Start/stop real-time detection\
-   Adjust confidence threshold\
-   Adjust detection speed\
-   View FPS, inference time, and detection stats\
-   Capture screenshots\
-   See color-coded labels for object categories (people, vehicles,
    animals, electronics, food, etc.)

## Screenshots

![Homepage 1](img/1.png)

![Homepage 2](img/2.png)

![Homepage 3](img/3.png)

![Homepage 4](img/4.png)


![Image Capture](img/detection-DESVY.png)

## ✨ Features

### 🔥 Real-Time Detection

-   Runs smoothly using your webcam\
-   Detects 80 objects from the COCO dataset\
-   Draws bounding boxes and labels on a canvas

### 🎨 Beautiful UI

-   Modern glass-morphism design\
-   TailwindCSS with custom gradients & animations\
-   Color legend for object categories\
-   Responsive layout (mobile & desktop)

### ⚙️ Custom Detection Settings

-   Confidence threshold slider\
-   Detection speed slider\
-   Performance statistics (FPS, inference time, total detections)

### 📋 Live Detection List

-   A scrolling panel showing all detected objects per frame\
-   Category-based color coding

## 🧠 Technologies Used

  Technology             Purpose
  ---------------------- --------------------------------------
  TensorFlow.js          Runs neural networks in the browser
  COCO-SSD Model         Pre-trained 80-class object detector
  JavaScript             Detection logic & canvas rendering
  TailwindCSS            UI styling
  HTML5 Video + Canvas   Live video + annotation layer

## 🚀 Getting Started

### 1. Download or Clone the Project

    git clone https://github.com/your-repo/object-detection
    cd object-detection

### 2. Open the HTML File

Open:

    index.html

If browser blocks webcam on local files, run a server:

#### Option A -- VS Code Live Server

Right-click → **Open with Live Server**

#### Option B -- Python Server

    python -m http.server 8000

Visit:

    http://localhost:8000/

## 🎯 How It Works

-   Loads the lite mobilenet v2 version of COCO-SSD\
-   Sets up webcam as a video stream\
-   Draws bounding boxes using `<canvas>`\
-   Filters detections by confidence threshold\
-   Updates UI panels (FPS, object count, total detections)

## 🧪 Controls

### ▶ Start Detection

Activates webcam + model inference

### ⏹ Stop Detection

Stops webcam and clears annotations

### 📸 Capture Image

Saves a screenshot from the canvas

### Sliders

  Slider                 Function
  ---------------------- -----------------------------
  Confidence Threshold   Minimum detection score
  Detection Speed        Controls inference interval

## 🗂️ Project Structure

    /project
    │── index.html
    │── /img
    │── README.md

## 🧩 Supported Object Classes

Includes: - People\
- Cars, trucks, buses, bikes\
- Dogs, cats, horses\
- Food items\
- Electronics\
- Furniture\
- And many more...

## 📷 Screenshot

![Screenshot](assets/screenshot.png)

## 🛠️ Customization

You can customize: - UI colors\
- Object color categories\
- Detection speed\
- Canvas drawing style\
- Webcam resolution

## 📄 License

Free for educational use under MIT License.

## 🙌 Acknowledgements

-   TensorFlow.js Team\
-   COCO Dataset Creators\
-   Desvy International School
# desvy-object-detector
