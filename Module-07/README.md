# Module 07 – Variational Autoencoders (VAEs)

## Overview

This module explores autoencoders and variational autoencoders (VAEs), focusing on data representation, dimensionality reduction, reconstruction, and generative deep learning.

## Key Topics

- Autoencoder architecture.
- Encoder and decoder networks.
- Latent space representations.
- Variational Autoencoders (VAEs).
- Probabilistic latent representations.
- Reconstruction loss.
- Kullback-Leibler (KL) divergence.
- Reparameterization trick.
- Transposed convolutions.
- Generative modeling.

## Autoencoders vs. Variational Autoencoders

| Feature | Autoencoder | Variational Autoencoder |
|---|---|---|
| Latent Representation | Deterministic | Probabilistic |
| Main Objective | Data reconstruction | Reconstruction and generative modeling |
| Latent Space | Encoded feature vectors | Learned probability distributions |
| Data Generation | Not explicitly optimized for generation | Supports sampling and generation |
| Loss Function | Reconstruction loss | Reconstruction loss and KL divergence |

## VAE Architecture

A variational autoencoder consists of three main components:

1. Encoder – Maps input data to parameters of a latent probability distribution.
2. Latent Space – Provides a probabilistic representation from which samples can be drawn.
3. Decoder – Reconstructs data from sampled latent representations.

The reparameterization trick allows the model to learn through backpropagation while incorporating probabilistic sampling.

## Real-World Applications

- Image generation.
- Anomaly detection.
- Data compression.
- Image reconstruction.
- Synthetic data generation.
- Representation learning.

## Supporting Learning Material

- Understanding Variational Autoencoders (VAEs) and Transposed Convolutions – Course Jupyter Notebook.

## Research and Supporting Resources

| Resource | Relevance |
|---|---|
| [Auto-Encoding Variational Bayes](https://arxiv.org/abs/1312.6114) | Foundational research introducing variational autoencoders |
| [TensorFlow – Convolutional Variational Autoencoder](https://www.tensorflow.org/tutorials/generative/cvae) | Practical introduction to convolutional VAEs |
| [Deep Learning Book](https://www.deeplearningbook.org/) | Theoretical foundations of deep learning and autoencoders |

## Learning Reflection

This module highlights the differences between traditional autoencoders and variational autoencoders, particularly their approaches to learning latent representations.

Understanding probabilistic latent spaces provides a foundation for exploring generative artificial intelligence and more advanced generative architectures.

The concepts introduced in this module also establish connections to generative adversarial networks and diffusion models.

## Assignment Status

No standalone graded assignment was listed for this module.

## Attribution

Course materials were provided by Professor Anna Rachapudi at Houston City College. External research and educational resources are credited to their respective authors.

## Author

Eva Abou Harb – ITAI 2376, Fall 2026
