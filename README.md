# Brain Tumor Detection using Convolutional Neural Networks

This project develops a **Convolutional Neural Network (CNN)** for the automatic diagnosis of brain tumors from MRI images. The model is trained to identify four different categories: **pituitary, notumor, meningioma, and glioma**.

The goal is to provide an automated, image-based diagnostic tool to assist in the early detection and classification of these tumors, which is crucial for treatment and prognosis.

---

## Materials and Methods

### Dataset and Preprocessing
* The dataset consists of MRI images of brain tumors from the "Brain Tumor MRI Dataset".
* Images were resized to **320x320 pixels** and the data was split into training, validation, and testing sets.
* The labels were converted to a **one-hot encoded** format.

### Model Architecture and Training
* A custom CNN model was built using **TensorFlow** and **Keras**.
* The architecture includes a convolutional layer with 32 filters, a max-pooling layer, and two dense layers.
* **ReLU** activation was used in the hidden layers, and **Softmax** was used in the output layer.
* The model was trained for **200 epochs** with a **batch size of 100**.

### Evaluation
* The model achieved a final test accuracy of **~64%**.
* The training and validation accuracy and loss were monitored to evaluate model performance.

---

### Key Libraries Used
* **`OpenCV`**: For loading and preprocessing images.
* **`Numpy`**: For numerical operations.
* **`Matplotlib`** and **`Seaborn`**: For data visualization.
* **`TensorFlow`** and **`Keras`**: For building, training, and evaluating the CNN model.
