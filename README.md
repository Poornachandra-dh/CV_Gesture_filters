# Gesture Vision 🖐️📸

An interactive, real-time computer vision application that applies dynamic filters to a webcam feed using hand gesture controls. Built with **Python**, **OpenCV**, and **MediaPipe**.

---

## 🌟 Key Features

* **Gesture-Controlled Filter Switching:**
  * **Right Hand Pinch** (bringing thumb and index tips close together) cycles forward to the **next filter**.
  * **Left Hand Pinch** (bringing thumb and index tips close together) cycles backward to the **previous filter**.
* **Dynamic Region-of-Interest (ROI) Filtering:**
  * When **both hands** are in the camera frame, the application dynamically constructs a filtering "portal" (a quadrilateral) connecting:
    * Left Thumb Tip (`L4`)
    * Right Thumb Tip (`R4`)
    * Right Index Tip (`R8`)
    * Left Index Tip (`L8`)
  * The selected filter is **applied exclusively inside this moving box**, leaving the rest of the camera stream completely unfiltered!
* **Aesthetic Visual Filters:**
  1. `None` (Normal unfiltered webcam feed)
  2. `GRAY` (High-contrast grayscale)
  3. `THERMAL` (Jet colormap simulation)
  4. `INVERT` (Inverted colors)
  5. `SKETCH` (Pencil sketch effect with adaptive thresholding)
  6. `VINTAGE` (Sepia color transform matrix)
* **Real-time Landmark Overlays:** Overlays the active 21 hand landmarks and connection lines dynamically.
* **Robust Compatibility:** Built-in runtime patch ensures compatibility with newer `protobuf` versions.

---

## 🛠️ Tech Stack & Dependencies

* **Python 3.10+**
* **OpenCV (`opencv-python`)** - For video capture, frame processing, masking, and GUI window.
* **MediaPipe (`mediapipe`)** - For precise 21-point hand landmark tracking.
* **NumPy (`numpy`)** - For fast matrix operations and custom color transformations.

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/Poornachandra-dh/CV_Gesture_filters.git
cd CV_Gesture_filters
```

### 2. Set Up a Virtual Environment (Recommended)
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the Application
```bash
python hand_detection.py
```

---

## 🎮 How to Use

1. **Start the app:** Run the script, and the camera feed window titled `"Hand Filter"` will appear.
2. **Navigate Filters:** 
   * Hold up **one hand**.
   * Perform a **pinch gesture** (bring your thumb and index fingertips together within 50 pixels).
   * Right hand pinch cycles forward; Left hand pinch cycles backward.
3. **Activate the Filtering Portal:**
   * Hold up **both hands** in front of the camera.
   * Watch the active filter frame itself within the dynamic box connecting your thumbs and index fingers.
4. **Exit the App:**
   * Focus the `"Hand Filter"` window and press **`Q`** on your keyboard to close the app cleanly.

---

## 📂 Project Structure

```text
CV_Gesture_filters/
├── .gitignore          # Git exclusion rules
├── README.md           # Project documentation
├── requirements.txt    # Application dependencies
├── hand_detection.py   # Main interactive application
└── scratch/            # Development/Testing scratchpad
    ├── camara_app.py   # Boilerplate camera script
    └── test.py         # MediaPipe installation diagnostic script
```

---

## 📝 License

This project is open-source and available under the [MIT License](LICENSE).
