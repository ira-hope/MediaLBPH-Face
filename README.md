Face Capture & Dataset Collection

A Python application to capture facial images using your webcam and save them in a structured dataset for face recognition projects. The project uses MediaPipe Face Mesh to detect faces and OpenCV to process and save them.

✅ Features

Automatic face detection using MediaPipe Face Mesh.

Crops and saves faces in grayscale for easier recognition.

Supports multiple webcam indexes for robust camera detection.

Real-time mirrored webcam preview.

Saves images in structured folders by user name.

Handles errors gracefully if the camera fails or frames are empty.

📂 Project Structure
FaceCapture/
│
├─ Capture.py            # Main script to capture faces
├─ dataset/              # Folder where user face images are saved
│   └─ [username]/       # Individual folders for each person
│       ├─ 0.jpg
│       ├─ 1.jpg
│       └─ ...
├─ models/               # (Optional) Trained face recognition models
└─ README.md

🛠️ Requirements

Python 3.8+

OpenCV

MediaPipe

NumPy

OS (Windows, Linux, macOS)

Install dependencies:

pip install opencv-python mediapipe numpy

🚀 Usage

Run the Capture Script:

python Capture.py


Enter your name when prompted:

Enter your name: Hope


Position your face in front of the camera.
The program will automatically detect your face and save cropped images in dataset/<name>/.

Press Q to stop capturing.

The saved images can be used for training face recognition models.

⚠️ Tips & Troubleshooting

Camera index issues:
If the camera doesn't open, it may be on a different index (0–4). The script automatically detects working cameras.

Camera in use:
Close other apps like Zoom, Teams, or browser tabs using the webcam.

Slow model loading:
MediaPipe might take a few seconds to initialize. Wait for the first frame to appear.

Empty frames:
If frames are empty, the script will skip them and continue capturing.

📌 Next Steps

After capturing faces, you can:

Train a face recognition model using OpenCV’s LBPH, EigenFace, or FisherFace recognizers.

Integrate with a real-time face recognition system.

Expand the dataset with multiple users for multi-face recognition.