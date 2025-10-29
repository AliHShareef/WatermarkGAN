# WatermarkGAN
# GAN-Based Watermarking and Adversarial Robustness

This repository contains all resources, scripts, and checkpoints used in research on image watermarking using StyleGAN2-ADA and evaluating robustness against adversarial attacks and compression.

## Repository Structure

TRAINING/
│ logs/log.txt
│ config.json
│ seeds.txt
│ commands.sh
│ checkpoints/

EVALUATION/
│ fid_eval.py
│ ssim_eval.py
│ generated_samples/

ATTACKS/
│ jpeg_attack.py
│ fgsm_attack.py
│ pgd_attack.py

DATASET/
│ dataset_description.txt

## Requirements

- Python 3.8+
- PyTorch
- NumPy
- SciPy
- scikit-image
- Pillow

Install dependencies using:

```bash
pip install -r requirements.txt
