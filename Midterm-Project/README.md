# Midterm Project – Creating Images with Diffusion Models

## Project Information

- **Student:** Eva Abou Harb
- **Course:** ITAI 2376 – Deep Learning in Artificial Intelligence
- **Instructor:** Professor Anna Rachapudi
- **Institution:** Houston City College
- **Submission Date:** October 31, 2026
- **Grade:** 95/100
- **Project Type:** Individual Midterm Project

## Project Overview

This project explores generative artificial intelligence through the training and evaluation of a class-conditioned diffusion model using the Fashion-MNIST dataset.

The experiment investigates how diffusion models gradually add Gaussian noise to images and learn to reverse the process to generate new images conditioned on specific clothing categories.

The project includes model training, image generation, performance evaluation, visual analysis, and CLIP-based image-text similarity assessment.

## Project Objectives

- Understand forward and reverse diffusion processes.
- Explore U-Net architecture and skip connections.
- Understand timestep and class conditioning.
- Train and evaluate a diffusion model.
- Generate images across Fashion-MNIST categories.
- Analyze training and validation loss.
- Evaluate image-text alignment using CLIP.
- Identify model limitations and potential improvements.

## Technologies and Tools

| Technology | Purpose |
|---|---|
| Python | Experiment implementation |
| Google Colab | Cloud-based development environment |
| NVIDIA Tesla T4 | GPU-accelerated model training |
| Fashion-MNIST | Image dataset |
| U-Net | Noise prediction and image denoising |
| CLIP ViT-B/32 | Image-text similarity evaluation |
| Jupyter Notebook | Experiment execution and documentation |
| GitHub | Source reference and portfolio documentation |

## Experimental Configuration

| Parameter | Configuration |
|---|---|
| Dataset | Fashion-MNIST |
| Image Resolution | 28 x 28 pixels |
| Image Format | Grayscale |
| Training Samples | 48,000 |
| Validation Samples | 12,000 |
| Number of Classes | 10 |
| Diffusion Timesteps | 300 |
| Batch Size | 64 |
| Learning Rate | 0.001 |
| Training Epochs | 30 |
| Model Architecture | Time- and class-conditioned U-Net |
| Hardware | NVIDIA Tesla T4 GPU |

## Diffusion Process

### Forward Diffusion

Gaussian noise is gradually added to the original images across multiple timesteps until the clothing shapes become increasingly difficult to recognize.

### Reverse Diffusion

The trained model predicts and removes noise iteratively, allowing recognizable visual structures to emerge from initially random noise.

The experiment demonstrated the gradual reconstruction of clothing-like shapes, although some generated images remained blurry.

## Model Architecture

The U-Net architecture incorporates:

- Encoder and decoder components.
- Skip connections.
- Sinusoidal timestep embeddings.
- Class embeddings.
- Gaussian noise prediction.
- Iterative image denoising.

Timestep embeddings provide information about the current noise level, while class embeddings specify the intended Fashion-MNIST category.

## Training Results

| Evaluation Metric | Result |
|---|---|
| Final Training Loss | 0.0713 |
| Final Validation Loss | 0.0724 |
| Best Validation Loss | 0.0709 |
| Best Checkpoint | Epoch 25 |
| Total Training Epochs | 30 |

The training and validation losses decreased throughout the experiment, indicating improvement in noise prediction.

The similar final training and validation losses did not suggest severe overfitting. However, low noise-prediction loss alone does not guarantee realistic images or accurate class conditioning.

## Generated Image Evaluation

The trained model generated one displayed image for each of the ten Fashion-MNIST categories:

- T-shirt/top.
- Trouser.
- Pullover.
- Dress.
- Coat.
- Sandal.
- Shirt.
- Sneaker.
- Bag.
- Ankle boot.

Several generated images displayed recognizable clothing-like structures. However, some images were blurry or did not accurately match their intended categories.

For example, the generated trouser resembled a shoe, while the generated dress resembled a boot.

## CLIP Evaluation

Five generated sandal images were evaluated using CLIP ViT-B/32 against the following text prompt:

"a grayscale image of a sandal"

| Generated Sample | Cosine Similarity |
|---|---|
| Sample 1 | 0.2464 |
| Sample 2 | 0.2796 |
| Sample 3 | 0.3107 |
| Sample 4 | 0.2952 |
| Sample 5 | 0.2889 |
| **Mean Similarity** | **0.2842** |

These scores represent image-text similarity rather than classification accuracy or a probability of correctness.

The evaluation was limited to five sandal samples and therefore does not establish overall model performance across all ten categories.

## Visual Results

The technical report documents four experimental visualizations:

1. Reverse diffusion snapshots for the sandal class.
2. Training and validation loss curves across 30 epochs.
3. Generated images for all ten Fashion-MNIST categories.
4. Five generated sandal images with individual CLIP similarity scores.

These visualizations provide evidence of the executed experiment and its results.

## Limitations

- Blurry generated images.
- Imperfect class conditioning.
- Computational requirements.
- Slow iterative sampling.
- Limited CLIP evaluation sample size.
- No saved intermediate-epoch images for visual comparison.
- Difficulty preserving fine visual details.

## Potential Improvements

Future experiments could investigate:

- Increasing the number of training epochs.
- Increasing U-Net model capacity.
- Adjusting the diffusion noise schedule.
- Comparing validation loss, visual clarity, and class consistency.

These improvements are proposed future experiments and were not implemented in the submitted project.

## Real-World Applications

- Generative digital artwork.
- Fashion concept design.
- Synthetic image generation.
- Image enhancement.

## Project Deliverables

| Deliverable | Description | Access |
|---|---|---|
| Executed Jupyter Notebook | Model training, generated images, evaluation outputs, and analysis responses | [View Notebook](MD_Notebook_Eva_AbouHarb_ITAI.ipynb) |
| Technical Report (PDF) | Experimental configuration, results, visualizations, limitations, and analysis | [View Report](MD_Report_Eva_AbouHarb_ITAI.pdf) |
| Original Source Notebook | Reconstructed Fashion-MNIST diffusion notebook by Brandie Griffin | [View Original Source](https://github.com/brandiegriffin83/brandiegriffin83/blob/main/L09_Diffusion_student_notebook_ITAI_2376.ipynb) |

## My Contributions

My contributions to this project included:

- Executing the reconstructed diffusion notebook.
- Completing model training and evaluation.
- Analyzing forward and reverse diffusion.
- Interpreting training and validation loss.
- Evaluating generated image quality.
- Analyzing CLIP similarity results.
- Completing the Section 10 analysis questions.
- Preparing the technical report.
- Identifying limitations and potential improvements.

## Learning Reflection

This project strengthened my understanding of generative artificial intelligence and the mathematical and computational processes behind diffusion models.

Through practical experimentation, I explored how neural networks learn to predict noise and gradually reconstruct images from random noise.

The project also demonstrated that decreasing training loss does not necessarily guarantee high-quality generated images. Visual inspection, class consistency, and supplementary evaluation methods are important when assessing generative models.

This experience contributed to my understanding of deep learning architectures, experimental evaluation, and responsible interpretation of AI-generated results.

## Related Course Module

**Module 09 – Generative AI with Diffusion Models**

[View Module](../Module-09/README.md)

## Source Acknowledgment and Academic Integrity

The official starter notebook was unavailable to me before the submission deadline. Therefore, I used a publicly available unofficial reconstructed notebook as the starting point for this experiment.

**Original Source:** Brandie Griffin

**Source Notebook:** Fashion-MNIST Diffusion Student Notebook

[View Original Notebook on GitHub](https://github.com/brandiegriffin83/brandiegriffin83/blob/main/L09_Diffusion_student_notebook_ITAI_2376.ipynb)

**Source Access Date:** October 31, 2026

Most of the implementation code originated from the reconstructed notebook. My individual contributions focused on experiment execution, training, evaluation, analysis, and technical documentation.

The original source was acknowledged in my submitted technical report.

## Attribution

Course materials and project requirements were provided by Professor Anna Rachapudi at Houston City College.

External code, datasets, models, and educational resources are credited to their respective authors and organizations.

## Author

Eva Abou Harb – ITAI 2376, Fall 2026
