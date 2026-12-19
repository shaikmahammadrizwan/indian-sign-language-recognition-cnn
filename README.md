# Indian Sign Language Recognition Using CNN

## Project Overview

This project implements a deep learning-based Indian Sign Language (ISL) alphabet recognition system using a Convolutional Neural Network (CNN). The system classifies static hand gesture images into 24 alphabet categories.

The project aims to explore the application of artificial intelligence and computer vision in reducing communication barriers between the hearing-impaired community and individuals unfamiliar with sign language.

## Project Objectives

- Perform exploratory data analysis and image visualization.
- Preprocess and normalize sign language images.
- Identify and remove duplicate images to prevent exact duplicate data leakage.
- Develop and train a CNN-based image classification model.
- Evaluate model performance using classification metrics.
- Test the trained model on externally sourced images.
- Save and verify the trained model for future applications.

## Dataset Link : https://drive.google.com/file/d/115xDUKVYBhP9xFK8qaDJlTTkPAG8d8yF/view?usp=sharing

## Dataset Description

The dataset consists of Indian Sign Language alphabet images representing 24 classes, excluding J and Z.

| Dataset Information | Value |
|---|---:|
| Original images | 4,972 |
| Duplicate images removed | 1 |
| Cleaned dataset | 4,971 |
| Number of classes | 24 |
| Training images | 3,480 |
| Validation images | 745 |
| Testing images | 746 |
| Image dimensions | 64 × 64 × 3 |

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- JupyterLab

## Project Workflow

1. Dataset collection and exploration
2. Exploratory data analysis
3. Image preprocessing and normalization
4. Training, validation and testing split
5. Duplicate detection and data integrity verification
6. CNN model development
7. Model training and optimization
8. Performance evaluation
9. External image prediction
10. Model saving and verification

## CNN Model Architecture

The developed CNN consists of:

- Three convolutional layers with 32, 64 and 128 filters
- Three max-pooling layers
- Flatten layer
- Fully connected dense layer with 128 neurons
- Dropout layer
- Softmax output layer with 24 classes

Total trainable parameters: 1,145,048

## Model Performance

The following results were recorded during the documented model training run.

| Dataset | Accuracy | Loss |
|---|---:|---:|
| Training (selected epoch) | 93.99% | 0.1635 |
| Validation | 99.60% | 0.0295 |
| Testing | 99.87% | 0.0152 |

- Best model epoch: 16
- Total completed epochs: 23
- Training time: approximately 1.85 minutes
- Correct test predictions: 745 out of 746
- Incorrect test predictions: 1

## External Image Evaluation

The trained model was evaluated using three externally sourced images.

| Expected Label | Predicted Label | Confidence | Result |
|---|---|---:|---|
| A | E | 70.11% | Incorrect |
| C | C | 99.99% | Correct |
| L | L | 59.72% | Correct |

External image label agreement: 66.67%.

This small exploratory experiment highlights the challenges associated with variations in backgrounds, lighting, hand orientation and image styles. It is not a comprehensive measure of real-world performance.

## Key Findings

- The CNN achieved high classification accuracy on the held-out dataset.
- Exact duplicate image leakage was eliminated across dataset splits.
- Early stopping and learning rate reduction were used during training.
- The saved model was successfully reloaded and verified.
- External image testing revealed limitations in generalization.

## Project Limitations

- The model supports only 24 static alphabet classes.
- Dynamic gestures and continuous sign language are not supported.
- Predictions may be affected by unfamiliar backgrounds, lighting conditions and hand orientations.
- Near-duplicate images and signer-independent generalization require further investigation.
- External testing was limited to three images.

## Future Enhancements

- Expand the dataset with diverse real-world images.
- Improve generalization through data augmentation.
- Explore transfer learning architectures.
- Implement hand detection and segmentation.
- Develop real-time webcam-based sign language recognition.
- Extend recognition to dynamic gestures, words and sentences.
- Deploy the model through a user-friendly application.

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open the Jupyter notebook using JupyterLab or Jupyter Notebook.
4. Update the dataset path according to your local environment.
5. Run the notebook cells sequentially.
6. Review the model evaluation and prediction results.

## Conclusion

This project demonstrates the potential of convolutional neural networks for static Indian Sign Language alphabet recognition. Although the model achieved 99.87% accuracy on the held-out dataset, further development and independent real-world evaluation are necessary before practical deployment.

## Author

**Shaik Mohammad Rizwan**

Project ID: PRAICP-1000

Domain: Artificial Intelligence, Deep Learning and Computer Vision
