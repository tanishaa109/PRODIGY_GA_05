# 🎨 Neural Style Transfer using TensorFlow

> Applying the artistic style of **Starry Night** to the **Taj Mahal** using Deep Learning and the VGG19 Convolutional Neural Network.

![Output](images/stylized_output.jpg)

---

## 📌 Project Overview

Neural Style Transfer (NST) is a Generative AI technique that combines the content of one image with the artistic style of another image to create a unique visual representation.

In this project, the architectural structure of the **Taj Mahal** is preserved while transferring the artistic patterns, textures, and color composition of **Vincent van Gogh's Starry Night** painting. The implementation uses a pre-trained **VGG19** model for feature extraction and optimization.

---

## 🚀 Features

* Transfer artistic styles to any image
* Uses a pre-trained VGG19 model
* Preserves content while applying artistic patterns
* Generates visually appealing stylized images
* Implemented using TensorFlow and Python
* Demonstrates a practical Generative AI application

---

## 🖼️ Input Images

### Content Image

* Taj Mahal

### Style Image

* Starry Night Painting

### Generated Output

* Stylized Taj Mahal with Starry Night artistic effects

---

## 🧠 Working Principle

Neural Style Transfer works by separating and recombining:

### Content Representation

Captures the structure and layout of the content image.

### Style Representation

Captures textures, colors, brush strokes, and artistic patterns from the style image using Gram Matrices.

### Optimization Process

The generated image is iteratively optimized to:

* Preserve content information
* Learn artistic style patterns
* Minimize content and style loss
* Produce a visually blended result

---

## ⚙️ Technologies Used

* Python
* TensorFlow
* NumPy
* Matplotlib
* Pillow (PIL)
* VGG19 (Pre-trained CNN)

---

## 📂 Project Structure

```text
PRODIGY_GA_05
│
├── Neural_Style_Transfer.ipynb
├── README.md
├── requirements.txt
│
├── images
│   ├── TajMahal.jpg
│   ├── StarryNight.jpg
│   └── stylized_output.jpg
```

---

## 📦 Installation

Install dependencies:

```bash
pip install -r requirements.txt
```

### requirements.txt

```text
tensorflow
numpy
matplotlib
Pillow
```

---

## ▶️ Running the Project

Open the notebook in Jupyter Notebook or Google Colab and execute all cells sequentially.

```bash
jupyter notebook Neural_Style_Transfer.ipynb
```

---

## 🔧 Challenges Faced & Solutions

During implementation, a few environment and execution issues were encountered and resolved:

### 1. Tensor Type Conversion Error

Error:

```text
Cannot convert 255.0 to EagerTensor of dtype uint8
```

Cause:
The uploaded images were loaded as `uint8` tensors while the model expected `float32`.

Solution:

```python
content_image = tf.image.convert_image_dtype(
    content_image,
    tf.float32
)

style_image = tf.image.convert_image_dtype(
    style_image,
    tf.float32
)
```

---

### 2. VS Code Import Warnings

Warnings such as:

```text
Import "google.colab" could not be resolved
Import "tensorflow.keras.applications" could not be resolved
```

Cause:
The notebook was developed and tested primarily in Google Colab. VS Code may show Pylance warnings when certain Colab-specific modules are unavailable locally.

Solution:
The notebook executes correctly in Google Colab. These warnings do not affect the functionality of the project.

---

### 3. Google Colab Specific Functions

The following import works only inside Google Colab:

```python
from google.colab import files
```

For local execution, this section can be skipped or wrapped in a try-except block.

---

### 4. GPU Acceleration

Neural Style Transfer can be slow on CPUs.

Recommended:

1. Runtime → Change Runtime Type
2. Hardware Accelerator → GPU

Verify GPU:

```python
print(tf.config.list_physical_devices('GPU'))
```

---

## 📊 Results

The model successfully transferred the artistic characteristics of Starry Night onto the Taj Mahal image while preserving the monument's structure and visual identity.

The generated output demonstrates the effectiveness of Deep Learning-based style transfer techniques and highlights a practical application of Generative AI.

---

## 🎯 Learning Outcomes

Through this project, I gained hands-on experience in:

* Generative AI Concepts
* Neural Style Transfer
* Transfer Learning
* Convolutional Neural Networks (CNNs)
* VGG19 Architecture
* TensorFlow Image Processing
* Gram Matrix Computation
* Feature Extraction Techniques
* Optimization using Gradient Descent

---

## 📜 Internship Task

This project was completed as part of the **Prodigy InfoTech Generative AI Internship (Task-05)**.

### Task Objective

Apply the artistic style of one image to the content of another image using Neural Style Transfer.

---

## 🔮 Future Improvements

* Support multiple artistic styles
* Real-time style transfer
* Streamlit-based web interface
* User-uploaded content and style images
* Higher-resolution image generation
* Faster inference using optimized architectures

---

## ☁️ Google Colab Recommendation

This project was developed and tested using **Google Colab**.

If the notebook does not render properly on GitHub or if you encounter local environment issues, follow these steps:

1. Download the `.ipynb` notebook file from this repository.
2. Open **Google Colab**.
3. Upload the notebook.
4. Run all cells sequentially.
5. Upload the required content and style images when prompted.

Google Colab automatically handles most dependencies and provides GPU support, making execution faster and more reliable.

> **Note:** Some imports such as `google.colab` are specifically designed for Google Colab and may show warnings in local IDEs like VS Code. These warnings do not affect the functionality of the notebook when executed in Colab.


## 👩‍💻 Author

**Tanisha Sharma**

B.Tech Computer Science Engineering (Artificial Intelligence)

Passionate about Artificial Intelligence, Machine Learning, Deep Learning, Computer Vision, and Generative AI.

