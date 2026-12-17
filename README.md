# Lightweight Brain Tumor Classification Using Deep Learning

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white)
![Accuracy](https://img.shields.io/badge/Reported_Accuracy-95.56%25-brightgreen)
![Parameters](https://img.shields.io/badge/Parameters-0.88M-blue)

## Project Overview

This project investigates the development of a lightweight convolutional neural network (CNN) for brain tumor classification using Magnetic Resonance Imaging (MRI).

The primary objective is to achieve high classification accuracy while significantly reducing model complexity compared to conventional deep learning architectures, with potential applications in resource-constrained environments.

## Key Achievements

- **95.56% reported classification accuracy**
- **876,924 total model parameters**
- **96.32% fewer parameters than ResNet50**
- Custom CNN architecture trained from scratch
- Comparative evaluation against established transfer learning architectures

## Dataset

The dataset consists of 7,200 brain MRI images distributed across four categories:

- Glioma
- Meningioma
- Pituitary tumor
- No tumor

| Dataset Configuration | Value |
|---|---:|
| Training images | 5,600 |
| Evaluation images | 1,600 |
| Input dimensions | 224 × 224 × 3 |
| Batch size | 32 |
| Number of classes | 4 |

## Methodology

The experimental workflow consists of:

1. Exploratory data analysis
2. Image preprocessing and augmentation
3. Baseline CNN development
4. Residual attention-based CNN development
5. Iterative model optimization (V2 and V3)
6. Performance evaluation
7. Comparative analysis with transfer learning models

## Proposed Architecture

The final V3 architecture incorporates:

- Depthwise separable convolutions
- Residual connections
- Squeeze-and-Excitation (SE) attention
- Batch normalization
- Global average pooling
- Dropout regularization
- Softmax classification

Training incorporates AdamW optimization, adaptive learning rate scheduling, data augmentation, and early stopping.

## Experimental Results

| Model | Reported Accuracy | Total Parameters |
|---|---:|---:|
| **Proposed V3** | **95.56%** | **876,924** |
| ResNet50 | 91.69% | 23,851,012 |
| VGG16 | 90.44% | 14,781,380 |
| Xception | ~90.1% | 21,124,780 |

The proposed architecture achieved the highest reported accuracy among the evaluated models while maintaining substantially fewer parameters.

Compared to VGG16, the proposed model achieved a 5.12 percentage-point accuracy improvement with approximately 94.07% fewer parameters.

## Technologies

- Python
- TensorFlow and Keras
- NumPy and Pandas
- OpenCV
- Scikit-learn
- Matplotlib
- Google Colab

## Repository Contents

- `Lightweight_Brain_Tumor_Classification_using_DL.ipynb` — Experimental notebook containing preprocessing, model development, training, evaluation, and comparative analysis.
- `README.md` — Project documentation.

## Running the Project

1. Clone or download this repository.
2. Open the notebook in Google Colab.
3. Enable a GPU runtime.
4. Obtain the MRI dataset and configure the dataset paths.
5. Execute the relevant notebook cells.

The original experiments use Google Drive for dataset and model checkpoint storage. These paths require local configuration. Dataset files and trained model weights are not currently included.

## Limitations and Future Work

- The evaluation dataset was also used during model selection; independent test-set validation remains future work.
- External clinical dataset validation.
- Inference latency and computational cost benchmarking.
- Explainable AI integration using Grad-CAM.
- Model quantization and edge-device deployment.

## Conclusion

This project explores the effectiveness of combining efficient convolutional operations with residual learning and channel attention for medical image classification. The experimental results demonstrate a promising accuracy-to-parameter trade-off compared to conventional transfer learning architectures.


*Developed for academic and research purposes. This model is not intended for clinical diagnosis.*
