# Deep Learning Lab

<div align="center">

**A practical collection of deep-learning notebooks covering neural networks, CNNs, RNNs, and real-world classification projects.**

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-orange?logo=tensorflow&logoColor=white)](https://www.tensorflow.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![License](https://img.shields.io/badge/License-Open%20Source-success)](#license)

</div>

## Overview

This repository is a hands-on notebook series for learning and experimenting with deep-learning concepts. It progresses from foundational ideas such as perceptrons and activation functions to convolutional networks, recurrent networks, data augmentation, and transfer learning.

The examples use TensorFlow and Keras, with supporting libraries including NumPy, pandas, Matplotlib, scikit-learn, OpenCV, and MLxtend.

## What's Inside

| Area | Notebook | Description |
|---|---|---|
| Neural network fundamentals | [`Perceptron_For_Binary_Classification.ipynb`](Perceptron_For_Binary_Classification.ipynb) | Binary classification using a perceptron and visualization of decision behavior. |
| Perceptron limitations | [`Problem_with_perceptron.ipynb`](Problem_with_perceptron.ipynb) | Demonstrates why a single perceptron cannot solve every classification problem. |
| Activation functions | [`Activation_Functions_(sigmoid,tanh,relu).ipynb`](Activation_Functions_(sigmoid,tanh,relu).ipynb) | Visual comparison of sigmoid, tanh, and ReLU activations. |
| Optimization | [`Batch_vs_stochastic_GD.ipynb`](Batch_vs_stochastic_GD.ipynb) | Compares batch and stochastic gradient descent with TensorFlow/Keras. |
| Multiclass classification | [`MNIST_Multi_class_Classfication.ipynb`](MNIST_Multi_class_Classfication.ipynb) | Builds a neural network for multiclass digit recognition on MNIST. |
| Convolutional networks | [`CNN_for_MNIST_data.ipynb`](CNN_for_MNIST_data.ipynb) | Applies a convolutional neural network to handwritten-digit classification. |
| Image preprocessing | [`Data_Augmentation.ipynb`](Data_Augmentation.ipynb) | Explores image augmentation techniques with Keras and OpenCV. |
| Image classification | [`Cat_vs_Dog_Classification.ipynb`](Cat_vs_Dog_Classification.ipynb) | Uses deep learning to classify cat and dog images. |
| Transfer learning | [`ResNet.ipynb`](ResNet.ipynb) | Demonstrates image classification with the ResNet50 architecture. |
| Text tokenization | [`2.Copy_of_integer_encoding_simplernn.ipynb`](2.Copy_of_integer_encoding_simplernn.ipynb) | Introduces integer encoding and Keras tokenization. |
| Sentiment analysis | [`3.sentiment_analysis_simplernn.ipynb`](3.sentiment_analysis_simplernn.ipynb) | Builds a simple RNN for text sentiment classification. |
| RNN internals | [`1.Weights_and_biases_in_RNN.ipynb`](1.Weights_and_biases_in_RNN.ipynb) | Explores RNN weight and bias shapes and values. |
| Sequence modeling | [`lstm_project.ipynb`](lstm_project.ipynb) | Applies LSTM networks to sequence-based text modeling. |

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Suhani-prog-alt/Deep-Learning-.git
cd Deep-Learning-
```

### 2. Create a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows, activate the environment with:

```bash
.venv\Scripts\activate
```

### 3. Install Jupyter and core dependencies

```bash
python -m pip install --upgrade pip
python -m pip install jupyterlab tensorflow numpy pandas matplotlib scikit-learn seaborn opencv-python mlxtend
```

### 4. Launch Jupyter

```bash
jupyter lab
```

Open any notebook and run the cells in order. GPU execution is optional; CPU execution is sufficient for the introductory examples.

## Dataset Setup

Some notebooks use built-in datasets such as MNIST and IMDB. The cat-versus-dog notebook uses Kaggle data, so it requires a Kaggle account and API token:

1. Create an API token from your Kaggle account settings.
2. Download `kaggle.json`.
3. Upload the file when running in Google Colab or place it in the location expected by your Kaggle setup.
4. Follow the dataset download and extraction cells in `Cat_vs_Dog_Classification.ipynb`.

> Dataset availability and Kaggle API behavior can change. Refer to the instructions inside the relevant notebook if setup differs.

## Project Structure

```text
Deep-Learning-/
├── 1.Weights_and_biases_in_RNN.ipynb
├── 2.Copy_of_integer_encoding_simplernn.ipynb
├── 3.sentiment_analysis_simplernn.ipynb
├── Activation_Functions_(sigmoid,tanh,relu).ipynb
├── Batch_vs_stochastic_GD.ipynb
├── CNN_for_MNIST_data.ipynb
├── Cat_vs_Dog_Classification.ipynb
├── Data_Augmentation.ipynb
├── MNIST_Multi_class_Classfication.ipynb
├── Perceptron_For_Binary_Classification.ipynb
├── Problem_with_perceptron.ipynb
├── ResNet.ipynb
├── lstm_project.ipynb
└── Deep_Learning_Lab_File.pdf
```

The PDF is a compiled lab report or reference for the experiments in this collection.

## Recommended Learning Path

1. Understand perceptrons and their limitations.
2. Visualize activation functions.
3. Compare gradient-descent strategies.
4. Train a dense network on MNIST.
5. Introduce convolutional layers and image augmentation.
6. Move into RNN, LSTM, and sentiment-analysis concepts.
7. Experiment with a pretrained ResNet model.

## Contributing

Contributions are welcome. You can improve a notebook, add explanations, fix dependencies or typos, or contribute a new practical deep-learning example.

1. Fork the repository.
2. Create a focused branch.
3. Make and test your changes.
4. Open a pull request with a clear summary.

## License

No license has been added to this repository. By default, that means the source is not explicitly available for reuse. Consider adding a license if you intend to allow open-source use, modification, or distribution.

---

<div align="center">

Built for learning, experimentation, and deeper understanding of deep learning.

</div>
