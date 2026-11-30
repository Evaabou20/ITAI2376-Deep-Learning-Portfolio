# Module 09 – Generative AI with Diffusion Models

## Overview

This module explores diffusion models and their role in generative artificial intelligence, focusing on how neural networks learn to generate realistic content through progressive noise addition and removal.

## Key Topics

- Diffusion models.
- Forward and reverse diffusion processes.
- Denoising Diffusion Probabilistic Models (DDPMs).
- Denoising Diffusion Implicit Models (DDIMs).
- Conditional and unconditional generation.
- Classifier-free guidance.
- Image-to-image generation.
- Image segmentation.
- Video generation.
- Ethical considerations in generative AI.

## Diffusion Model Architecture

Diffusion models learn to generate data by reversing a gradual noise addition process.

| Process | Description |
|---|---|
| Forward Diffusion | Gradually adds noise to the original data |
| Reverse Diffusion | Learns to remove noise and reconstruct meaningful data |
| Denoising Network | Predicts noise or related quantities during the reverse process |
| Sampling | Generates new content through iterative denoising |

## Generative Model Comparison

| Architecture | Generation Approach |
|---|---|
| Autoencoders | Encode and reconstruct data |
| Variational Autoencoders | Sample from a probabilistic latent space |
| GANs | Use adversarial training between two networks |
| Diffusion Models | Generate samples through progressive denoising |

## Generation Techniques

| Technique | Purpose |
|---|---|
| Unconditional Generation | Generates content without specific conditioning |
| Conditional Generation | Generates content based on prompts or other inputs |
| Image-to-Image | Transforms existing images |
| Classifier-Free Guidance | Improves alignment with conditioning information |
| Video Generation | Generates visual sequences with temporal relationships |

## Real-World Applications

- Text-to-image generation.
- Image restoration and editing.
- Image segmentation.
- Video generation.
- Synthetic training data.
- Creative design.
- Medical imaging research.

## Research and Supporting Resources

| Resource | Relevance |
|---|---|
| [Denoising Diffusion Probabilistic Models](https://arxiv.org/abs/2006.11239) | Introduces the DDPM framework |
| [Denoising Diffusion Implicit Models](https://arxiv.org/abs/2010.02502) | Explores alternative and potentially faster sampling methods |
| [Diffusion Models for Imaging and Vision](https://arxiv.org/abs/2403.18103) | Provides a tutorial on diffusion models and computer vision applications |
| [Classifier-Free Diffusion Guidance](https://arxiv.org/abs/2207.12598) | Explores methods for guiding conditional generation |

## Ethical Considerations

Diffusion models provide valuable opportunities for creative, scientific, and educational applications. However, they also introduce ethical concerns involving:

- Deepfakes and misinformation.
- Unauthorized use of personal likenesses.
- Privacy and consent.
- Copyright and intellectual property.
- Bias in generated content.

Responsible generative AI development requires transparency, appropriate safeguards, and respect for individual rights.

## Learning Reflection

This module highlights how diffusion models provide an alternative approach to generative artificial intelligence through progressive denoising.

Understanding the differences between VAEs, GANs, and diffusion models provides a broader perspective on generative architectures and their applications.

The module also emphasizes the importance of balancing technological innovation with ethical responsibility, particularly when generating realistic images and videos.

## Assignment Status

No standalone graded assignment was listed for this module.

## Attribution

Course materials were provided by Professor Anna Rachapudi at Houston City College. External research papers and educational resources are credited to their respective authors.

## Author

Eva Abou Harb – ITAI 2376, Fall 2026
