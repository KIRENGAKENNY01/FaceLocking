Face Recognition with Real-time Tracking

A real-time face recognition system with face locking capabilities, designed to identify and track specific individuals while monitoring their actions. The system supports multi-person environments and provides detailed, timestamped behavioral logs for analysis.

Core Features

Face Recognition

Real-time face detection and identification

Multi-person support

High accuracy using ArcFace embeddings

Face Locking

Lock onto and track specific individuals in real time

Monitor head movements (left/right)

Detect smiles and facial expressions

Automatic action logging with timestamps

Setup
1. Install Dependencies
pip install -r requirements.txt

2. Models

Ensure the following models are available in the models/ directory:

embedder_arcface.onnx – ArcFace face recognition model

face_landmarker.task – MediaPipe FaceMesh landmark model

Model files are not included in the repository and must be added manually.

Usage
1. Enrollment

Enroll new identities by capturing face samples from a live camera feed.

python -m src.enroll


Controls

SPACE – Capture a single face sample

a – Toggle automatic capture

s – Save enrollment data to the database

q – Quit enrollment

2. Recognition

Run real-time multi-face recognition with face locking and action tracking.

python -m src.recognize


Controls

+ / - – Adjust recognition distance threshold in real time

r – Reload face database from disk

d – Toggle debug overlay

l – Lock or unlock the currently recognized face

q – Quit

Face Locking Features

Lock onto a specific person by pressing l when their face is detected

The system prioritizes tracking the locked individual

Detected actions include:

Head movements (left/right)

Smile detection

Face lock and unlock events

All actions are timestamped and saved to:

logs/[Name]_history_[timestamp].txt

3. Evaluation

Evaluate recognition accuracy on enrolled face crops and determine the optimal distance threshold.

python -m src.evaluate

4. Demos

Visualize embeddings and face detection landmarks.

python -m src.embed     # Embedding heatmap visualization
python -m src.haar_5pt  # Face detection and landmark visualization

Face Locking System
How Face Locking Works
1. Activation

Press l when a recognized face appears on screen

The closest recognized face is selected

An orange bounding box indicates an active lock

2. Tracking

The locked face continues to be tracked even when other faces appear

If the face is temporarily lost, the system attempts re-acquisition for 2 seconds

The lock is automatically released if the face is not found within this period

3. Actions Detected

Head Movements

Left and right rotation tracking

Movement threshold: 10 pixels (adjustable)

Facial Expressions

Smile detection using mouth landmark ratios

Smile threshold: Ratio greater than 1.1 (configurable)

System Events

Face locked and unlocked

Face lost and regained

History Files

Location: logs/ directory

Naming Convention

[Name]_history_[timestamp].txt


Example:

Kenny_history_20260131132049.txt


Log Format

[YYYY-MM-DD HH:MM:SS.microseconds] - ACTION_TYPE: Description


Example Entries

2026-01-31 13:20:11.324267 - FACE_LOCKED: Face locked: Bahati
2026-01-31 13:20:20.225528 - HEAD_RIGHT: Moved right by 31.9px
2026-01-31 13:20:21.684933 - SMILE: Smile detected (ratio: 14.97)


Log Management

A new log file is created for each recognition session

Timestamps in filenames differentiate usage sessions

Logs are generated automatically when face locking is used

Technical Details

Face Recognition: ArcFace embeddings for robust identity matching

Landmark Tracking: MediaPipe FaceMesh using five key facial points

Action Detection: Landmark-based geometric analysis

Performance: Optimized for real-time processing on CPU
