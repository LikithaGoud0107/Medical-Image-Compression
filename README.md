# Federated Learning-Based Medical Image Compression

> **Project status:** Academic prototype. The supplied implementation processes 2D chest X-ray images; it does not implement volumetric 3D image processing in the reviewed main pipeline.

## Overview

This repository contains an academic prototype combining image compression experiments, a convolutional autoencoder, and a small Django-based federated-weight exchange service. The main script (`medicalimagecompression.py`) applies an SVD-based OMLSVD step to image data, trains or loads a 2D convolutional autoencoder, exchanges model weights with the local Django service, and calculates reconstruction metrics including PSNR and SSIM.

## Repository contents

- `medicalimagecompression.py` — main image compression workflow.
- `MedicalImageCompression.ipynb` — notebook version of the workflow.
- `FederatedServer.py` — server-side weight aggregation class.
- `Federated/`, `FederatedApp/` — Django project and API endpoints.
- `train.py` — separate autoencoder training script.
- `test.py`, `test1.py` — additional compression/decomposition experiments.
- `testImages/` — small set of test images.
- `model/decoder_weights.hdf5` — supplied decoder weights.

## Important limitations

- Although the academic project title refers to **3D** medical image compression, the supplied main implementation uses 2D images and Keras `Conv2D` layers. Do not interpret this repository as a validated 3D-volume compression implementation.
- The federated server is a simple local Django prototype. Its presence alone does not establish production-grade privacy, security, or federated-learning guarantees.
- The supplied dependency versions are legacy and have not yet been verified through a fresh installation.
- This is an educational/research prototype, not a clinical medical device.

## Dataset

The supplied project folder contained a local set of 568 chest X-ray image files. Those files are intentionally **not included** in this Git repository pending confirmation of the dataset's redistribution terms. The project folder points to the [PAX-Ray Kaggle dataset](https://www.kaggle.com/datasets/constantinseibold/anatomy-in-chest-x-rays-pax-ray). Download the data from its source only after reviewing and accepting the dataset's current terms. Arrange the files in a folder named `Dataset/` at the repository root, using the filenames expected by the code.

## Setup (legacy environment)

The recorded execution used a Conda environment named `RTP` and Python 3.7. The exact environment export was not included, so a clean installation is not yet guaranteed.

1. Install Anaconda or Miniconda.
2. Create/activate a Python 3.7 environment (if the required legacy packages are available for your platform):

   ```bash
   conda create -n RTP python=3.7
   conda activate RTP
   ```

3. Install dependencies from `requirements.txt`. If dependency resolution fails, stop and record the exact error rather than randomly upgrading packages.
4. Ensure the dataset is available in `Dataset/`.
5. Ensure the `model/` directory exists.

## Run

Open two Anaconda Prompt windows, activate the same environment in both, and change directory to the repository root.

**Terminal 1 — start the Django federated server:**

```bash
python manage.py runserver
```

**Terminal 2 — run the main workflow:**

```bash
python medicalimagecompression.py
```

The server exposes the `/update` and `/weight` endpoints used by the main script. The root URL `/` is not configured, so visiting `http://127.0.0.1:8000/` may show a 404 even when those API endpoints are available.

To open the notebook instead, run `jupyter notebook` and open `MedicalImageCompression.ipynb`.

## Security note

The hard-coded Django secret from the supplied project has been removed from this prepared copy. For local development, Django reads `DJANGO_SECRET_KEY` from the environment and has a clearly marked development-only fallback. Do not deploy this configuration publicly.

## Attribution and contribution

Before publishing, add the original dataset citation/attribution and confirm that you have permission to redistribute all included materials. Describe your personal contribution accurately; do not claim work you did not perform.
