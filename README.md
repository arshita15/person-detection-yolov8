\# Person Detection using YOLOv8



This project demonstrates a Computer Vision pipeline for real-time person detection using YOLOv8.

It is relevant for applications such as drone-based surveillance, disaster response, and human presence detection.



\## Pipeline Overview

1\. Video input capture

2\. Frame-wise processing

3\. YOLOv8-based object detection

4\. Person class filtering

5\. Bounding box visualization

6\. Person count display



\## Technologies Used

\- Python

\- YOLOv8 (Ultralytics)

\- OpenCV



\## Project Structure

person-detection-yolov8/

├── detect.py

├── requirements.txt

└── sample\_input/

&nbsp;    └── people.mp4





\## How to Run

1\. Install dependencies:

&nbsp;  pip install -r requirements.txt





2\. Run the detection script:

&nbsp;  python detect.py





\## Output

The script detects humans in the video feed, draws bounding boxes, and displays the total number of persons detected per frame.

The output is generated locally during execution.



\## Notes

\- This repository focuses on demonstrating human detection logic using YOLOv8.

\- The same pipeline can be deployed on edge devices such as NVIDIA Jetson platforms with suitable optimization.



