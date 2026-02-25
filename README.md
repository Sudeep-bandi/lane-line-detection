# Road Lane Detection using CNN

This project focuses on detecting road lane markings using image processing techniques and a Convolutional Neural Network (CNN). The goal of the project is to identify lane lines from road images under different lighting and environmental conditions.

## Project Overview

Lane detection is an important component in driver assistance systems and autonomous driving research. In this project, I worked on building a lane detection pipeline that includes dataset preparation, image preprocessing, model training, and testing.

The main focus was on improving the preprocessing steps to handle variations in lighting and background noise before feeding the images into the model.

## Technologies Used

- Python  
- OpenCV  
- NumPy  
- Matplotlib  
- TensorFlow / Keras  
- Jupyter Notebook  

## Workflow

1. Load and analyze road images  
2. Apply preprocessing techniques such as grayscale conversion, noise reduction, and edge detection  
3. Prepare the dataset for training  
4. Train the CNN model  
5. Test and evaluate the model on sample images  

## Challenges Faced

One of the main challenges was inconsistent lighting conditions and noise in the dataset. Initially, the model performance was unstable. Instead of changing the model architecture immediately, I improved the preprocessing pipeline by applying normalization and better data handling techniques. This helped improve the model’s consistency.

## Results

The model is able to detect lane markings on test images under normal road conditions. Performance improves when the dataset is properly preprocessed and structured.

## Future Improvements

- Improve performance under low-light and night conditions  
- Use a larger and more diverse dataset  
- Extend the model for real-time video lane detection  

## Author

Sudeep Bandi  
GitHub: https://github.com/Sudeep-bandi
