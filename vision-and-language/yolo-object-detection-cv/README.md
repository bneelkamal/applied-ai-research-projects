# Object Detection & Computer Vision Pipeline (YOLO / COCO128)

Experimental evaluation of image quality perturbations—specifically Gaussian blur and sharpening filters—on Ultralytics YOLO object detection performance over the COCO128 dataset.

## Key Components
- **Dataset & Inference Pipeline**: Automated COCO128 setup and Ultralytics YOLO inference configuration.
- **Image Perturbation Suite**: Applies controlled blur and sharpening transformations via OpenCV (`cv2`) and NumPy.
- **Comparative Analysis**: Evaluates detection confidence, bounding-box consistency, and failure cases across clean, blurred, and sharpened inputs.

## Tech Stack
- Python, Ultralytics YOLO, OpenCV (`cv2`), PyYAML, NumPy, Matplotlib

## How to Run
Open [`yolo_object_detection_cv.ipynb`](./yolo_object_detection_cv.ipynb) in Jupyter or Google Colab and run cells sequentially.
