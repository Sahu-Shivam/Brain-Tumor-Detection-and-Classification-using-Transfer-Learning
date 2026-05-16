# Brain-Tumor-Detection-and-Classification-using-Transfer-Learning

## Project Overview
This repository contains the workflow and codebase for detecting and classifying brain tumors from medical images. It utilizes the YOLO (You Only Look Once) object detection framework running on the Darknet architecture.

## Repository Contents

### 1. `Brain_Tumor_Detection_&_Classification.ipynb`
This is the main Jupyter Notebook, designed to be executed in a Google Colab environment. Its primary functions include:
* **Environment Setup**: Clones the popular [AlexeyAB/darknet](https://github.com/AlexeyAB/darknet) repository.
* **Compilation**: Configures the Makefile and compiles Darknet with GPU, OpenCV, and cuDNN support enabled for accelerated training and inference.
* **Data Integration**: Mounts Google Drive to securely access datasets and save model weights/backups.
* **Execution**: Unzips the dataset and prepares the file paths to run YOLO training and detection commands.

### 2. `Train Test Split Code.ipynb`
A data preparation utility notebook used before the model training phase. Its features include:
* **Data Splitting**: Randomly divides a master dataset of images and their corresponding YOLO format annotation files (`.txt`) into `train` and `test` directories based on a defined probability ratio (e.g., 80% train / 20% test).
* **Structure Preservation**: Automatically maintains the underlying class directory structure in the destination folders to ensure the data remains organized for the YOLO framework.

## Prerequisites & Setup
* **Google Colab**: It is highly recommended to run the main notebook in Google Colab with an active **GPU runtime** (e.g., T4). 
* **Google Drive**: You will need adequate storage space in your Google Drive to host the zipped dataset and to store the model weights generated during training.

## Usage Instructions

### Step 1: Prepare the Dataset
1. Gather your images and annotate the tumor bounding boxes in YOLO format (this generates a `.txt` file for every image).
2. Use `Train Test Split Code.ipynb` to split your annotated dataset into dedicated `train` and `test` folders.
3. Archive the split dataset into a zip file (e.g., `dataset.zip`) and upload it to your Google Drive.

### Step 2: Train and Evaluate the Model
1. Open `Brain_Tumor_Detection_&_Classification.ipynb` in Google Colab.
2. Change the Runtime Type to **GPU**.
3. Execute the cells to clone Darknet, modify the `Makefile`, and run `!make` to compile the framework.
4. Run the drive mounting cells and provide authorization.
5. Unzip your dataset from Google Drive into the Darknet `/data` folder.
6. Run the YOLO Darknet commands for training or detection as required.

## Acknowledgements
* [AlexeyAB/darknet](https://github.com/AlexeyAB/darknet) for the optimized YOLO implementation.
