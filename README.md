# Learning Latent Audio Representations for English–Bangla Music Segment Clustering with a Variational Autoencoder

## Overview

This project focuses on learning meaningful latent representations from audio signals using a **Variational Autoencoder (VAE)** and applying **unsupervised clustering** to group music segments from **English and Bangla songs**. The goal is to explore how deep generative models can capture underlying audio characteristics across different languages and musical styles.

The learned latent space is later used for clustering music segments, enabling analysis of similarities and structural patterns in cross-lingual music data.

---

## Objectives

* Learn compact latent representations of music segments using a VAE
* Perform unsupervised clustering on latent embeddings
* Analyze clustering behavior for English and Bangla music
* Visualize and evaluate latent space representations

---

## Project Structure

```text
project/
│── data/
│   └── audio/                 # Raw or preprocessed audio files
│
│── src/
│   ├── dataset.py             # Audio loading and preprocessing
│   ├── vae.py                 # Variational Autoencoder model
│   ├── clustering.py          # Clustering on latent representations
│   └── evaluation.py          # Evaluation and analysis scripts
│
│── results/
│   ├── latent_visualization/  # Plots and embeddings
│   └── metrics/               # Clustering metrics and outputs
│
│── requirements.txt
│── README.md
```

---

## Technologies Used

* **Python**
* **PyTorch**
* NumPy
* Scikit-learn
* Librosa
* Matplotlib

---

## Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/Saadfidato/project.git
cd project
pip install -r requirements.txt
```

---

## Usage

1. Prepare audio data inside the `data/audio/` directory.
2. Train the Variational Autoencoder:

```bash
python src/vae.py
```

3. Perform clustering on latent representations:

```bash
python src/clustering.py
```

4. Evaluate and visualize results:

```bash
python src/evaluation.py
```

---

## Methodology

* Audio segments are preprocessed and converted into numerical representations.
* A **Variational Autoencoder** is trained to learn a low-dimensional latent space.
* Latent embeddings are extracted and clustered using unsupervised techniques such as K-means.
* Clustering performance is analyzed using standard metrics and visualizations.

---

## Results

The model demonstrates meaningful separation of music segments in the latent space, highlighting similarities across genres and language-specific characteristics. Detailed results and visualizations are available in the `results/` directory.

---

## Academic Context

This project was developed as part of an academic coursework/research initiative and is intended for educational and experimental purposes.

---

## Contributors

Md. Saad Bin Kamal

---

## License

This project is intended for academic use only.
