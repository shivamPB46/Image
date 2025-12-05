🤖 Basic MNIST GAN: Handwritten Digit Generator
A simple implementation of a Generative Adversarial Network (GAN) using TensorFlow 2 and Keras to generate synthetic images of handwritten digits based on the famous MNIST dataset.

This project demonstrates the core principle of GANs: training a Generator model to create realistic-looking images while simultaneously training a Discriminator model to distinguish between real and fake images.

![licensed-image](https://github.com/user-attachments/assets/c6f40388-f1c4-4c82-81c2-c5e8b0cc1ba0)


✨ Key Features
Framework: Built with TensorFlow and the Keras API.

Dataset: Uses the built-in MNIST dataset for simplicity and accessibility.

Architecture: Implements a fully connected (Dense) network structure for both the Generator and Discriminator.

Training Dynamics: Features separate training steps for the Discriminator (on real and fake data) and the Generator (tricking the Discriminator).

Progress Visualization: Generates and plots a grid of synthetic images every 1000 epochs to track the learning progress.

⚙️ Prerequisites
To run this code successfully, you need the following libraries installed:

Bash

pip install tensorflow keras numpy matplotlib
(Note: TensorFlow will automatically install Keras.)

💻 How to Run
Save the provided code as a Python file (e.g., mnist_gan.py).

Open your terminal or command prompt.

Run the script:

Bash

python mnist_gan.py
The training process will start, and loss/accuracy metrics will be printed to the console. Every 1000 epochs, a new Matplotlib window will pop up showing the current state of the generated digits.

Component,Type,Key Layers
Generator,Sequential,"Dense (256, 512, 1024), LeakyReLU, BatchNormalization, Tanh (Output)"
Discriminator,Sequential,"Flatten (Input), Dense (512, 256), LeakyReLU, Sigmoid (Output)"
GAN Model,Sequential,Generator stacked on top of Discriminator (Discriminator weights are frozen during GAN training)
