# AI vs Real Image Classification using Custom CNN



A Deep Learning project that classifies images into two categories: AI-Generated Images and Real Images, using a Convolutional Neural Network (CNN) built with TensorFlow and Keras.



The project covers the complete image-classification workflow, including dataset exploration, preprocessing, CNN model development, training, evaluation, visualizations, and predictions.



##### Project Overview



AI-generated images are becoming increasingly realistic. This project explores how a custom CNN can learn visual patterns and distinguish between AI-generated and real images.



Main objective: Build and evaluate a binary image-classification model using deep learning.



###### Tech Stack



\- Python

\- TensorFlow

\- Keras

\- NumPy

\- Pandas

\- Matplotlib

\- Seaborn

\- Scikit-learn

\- Google Colab



###### Dataset



The project uses the AI-Generated Image Detection dataset from Hugging Face.



Dataset source:

https://huggingface.co/datasets/yonsei-dli/CAS3120-2026-Project1\_AI-Generated-Image-Detection



The dataset contains two image classes:



\- Real images

\- AI-generated images



The dataset is divided into training, validation, and testing sets.



Note: The dataset is not included in this repository. Download it from the original source and follow its license and usage conditions.



###### Project Workflow



1\. Dataset loading and exploration

2\. Image visualization and class distribution analysis

3\. Image validation and duplicate checking

4\. Image resizing and preprocessing

5\. Data augmentation

6\. Custom CNN architecture development

7\. Model training and validation

8\. Early stopping and learning-rate reduction

9\. Model evaluation on test data

10\. Confusion matrix and ROC curve analysis

11\. Prediction visualization

12\. Grad-CAM visualization for model interpretability



###### CNN Architecture



The model uses a custom Convolutional Neural Network built with TensorFlow/Keras.



###### Main components:



\- Convolutional layers

\- Batch Normalization

\- ReLU activation

\- Max Pooling

\- Global Average Pooling

\- Dense layer

\- Dropout

\- Sigmoid output layer



The final output represents the probability of an image belonging to the positive class.



###### Model Evaluation



The model is evaluated using:



\- Accuracy

\- Precision

\- Recall

\- F1-score

\- ROC-AUC

\- Confusion Matrix

\- ROC Curve



##### Results



Update this section with your actual test results after training.



Metric| Result

Accuracy| Add result

Precision| Add result

Recall| Add result

F1-score| Add result

ROC-AUC| Add result



###### Project Structure



AI-vs-Real-Image-Classification-CNN/

│

├── AI\_vs\_Real\_CNN.ipynb

├── README.md

├── requirements.txt

├── .gitignore

│

├── models/

│   └── best\_model.keras

│

└── outputs/

&#x20;   ├── dataset\_summary.csv

&#x20;   ├── class\_distribution.png

&#x20;   ├── sample\_images.png

&#x20;   ├── training\_history.png

&#x20;   ├── confusion\_matrix.png

&#x20;   ├── roc\_curve.png

&#x20;   ├── gradcam.png

&#x20;   └── prediction\_gallery.png



The exact output files may vary depending on the final notebook execution.



How to Run



1\. Clone the repository



git clone https://github.com/mhdminhajn-max/AI-vs-Real-Image-Classification-CNN.git



2\. Navigate to the project



cd AI-vs-Real-Image-Classification-CNN



3\. Install dependencies



pip install -r requirements.txt



4\. Download the dataset



Download the dataset from the Hugging Face source and arrange its folders according to the notebook's expected train, validation, and test structure.



5\. Run the notebook



Open "AI\_vs\_Real\_CNN.ipynb" in Google Colab or Jupyter Notebook and execute the cells.



Model Interpretability



Grad-CAM is used to visualize image regions that influence the CNN's predictions. This provides a visual insight into the model's decision-making process.



Key Learning Outcomes



\- Understanding CNN architecture and image classification

\- Image preprocessing and augmentation

\- Deep learning model training and optimization

\- Model evaluation using classification metrics

\- Visual interpretation using Grad-CAM

\- Building an end-to-end deep learning project



Limitations



\- Model performance depends on the dataset and image distribution.

\- The model may not generalize to every type of AI-generated image.

\- Predictions should not be treated as definitive proof that an image is real or AI-generated.



Future Improvements



\- Experiment with deeper CNN architectures.

\- Compare the custom CNN with transfer-learning models.

\- Improve generalization using larger and more diverse datasets.

\- Deploy the trained model through a Streamlit application.



Author



Muhammed Minhaj N.



\- GitHub: https://github.com/mhdminhajn-max

\- LinkedIn: https://www.linkedin.com/in/muhammed-minhaj-n-645414323



\---



Developed as a Deep Learning portfolio project to explore image classification using Convolutional Neural Networks.

