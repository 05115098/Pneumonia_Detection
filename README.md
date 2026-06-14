\# Lightweight and Explainable Deep Learning for Pediatric Pneumonia Detection



\[!\[Python 3.10](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)

\[!\[PyTorch 2.8](https://img.shields.io/badge/PyTorch-2.8-red.svg)](https://pytorch.org/)

\[!\[License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)



A lightweight, interpretable deep learning framework for automated pneumonia detection from chest X-rays using ResNet-18 with transfer learning and external validation.



\---



\## 📖 Overview



This project develops a lightweight and explainable deep learning framework for automated pneumonia detection from chest X-ray images (CXR). The model is based on a \*\*ResNet-18\*\* architecture optimized through a two-stage transfer learning protocol and class-weighted sampling. It achieves \*\*94.23% accuracy (AUC 0.9715)\*\* on the internal test set and demonstrates strong generalization on an independent external validation set (\*\*AUC 0.919\*\* on RSNA).



\### ✨ Key Highlights

\* \*\*Lightweight Architecture\*\*: Only 11.3M parameters, 43.2 MB model file

\* \*\*Efficient Inference\*\*: 8.3 ms/image on CPU (throughput: 120.5 fps)

\* \*\*Cross-Domain Generalization\*\*: Trained on pediatric data, validated on adult data

\* \*\*Explainability\*\*: Grad‑CAM visualizations analyzing both correct predictions and failure cases

\* \*\*Comprehensive Experiments\*\*: Ablation studies, baseline comparisons, statistical testing



\---



\## 📂 Project Structure



```text

Pneumonia\_Detection/

├── data/

│   └── raw/

│       ├── chest\_xray/          # ChestX-ray2017 dataset

│       └── rsna/                # RSNA Pneumonia Detection Challenge dataset

├── models/                      # Trained model weights

├── notebooks/                   # Jupyter Notebooks (11 main workflow files)

│   ├── 00\_data\_preprocessing.ipynb

│   ├── 01\_train\_resnet18.ipynb

│   └── ... (02–10)

├── experiments/                 # All experimental outputs (reports, confusion matrices, ROC curves)

├── reports/                     # Paper figures and supplementary materials

│   ├── figures/                 # Core paper figures (Fig 1–14)

│   └── supplementary/           # Supplementary material images

├── archive/                     # Archived files (early explorations, deprecated versions)

├── requirements.txt

├── .gitignore

└── README.md

```



\## 🔧 Environment Setup

\### Requirements

Python: 3.10+



GPU: NVIDIA CUDA 12.6 (recommended; CPU-only mode also supported)



OS: Windows / Linux / macOS



\### Installation



```bash

\# 1. Create a virtual environment (optional but recommended)

conda create -n pneumonia\_env python=3.10

conda activate pneumonia\_env



\# 2. Install PyTorch with CUDA 12.6

pip install torch==2.8.0+cu126 torchvision==0.23.0+cu126 -f https://download.pytorch.org/whl/torch\_stable.html



\# 3. Install other dependencies

pip install -r requirements.txt

```



For CPU-only systems, replace step 2 with:

```bash
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
```



\## 🚀 Quick Start

\### 1. Download Datasets

Place the datasets into the correct directories after downloading:



ChestX-ray2017 (\~1.2 GB): Kaggle Link → Put all images in data/raw/chest\_xray/



RSNA Pneumonia Detection Challenge (\~5 GB): Kaggle Link → Put the dataset in data/raw/rsna/



Note: You may need to accept competition rules on Kaggle before downloading.



\### 2. Run the Notebooks

Launch Jupyter Lab and execute the notebooks in numerical order:



```bash

cd notebooks

jupyter lab

```



| Notebook | Purpose |

| :--- | :--- |

| `00\_data\_preprocessing.ipynb` | Data integrity check \& visualization |

| `01\_train\_resnet18.ipynb` | Train the main ResNet-18 model |

| `02\_resnet50\_baseline.ipynb` | Baseline: ResNet-50 |

| `03\_densenet121\_baseline.ipynb` | Baseline: DenseNet-121 |

| `04\_efficientnet\_b0\_baseline.ipynb` | Baseline: EfficientNet-B0 |

| `05\_external\_validation\_rsna.ipynb` | External validation on RSNA dataset |

| `06a–06d\_ablation\_studies.ipynb` | Ablation experiments |

| `07\_gradcam\_chestxray.ipynb` | Explainability analysis (Grad‑CAM) |

| `08\_model\_comparison\_plots.ipynb` | Generate main paper figures |

| `09\_statistical\_analysis\_delong.ipynb` | Statistical analysis |

| `10\_dataset\_figures.ipynb` | Dataset distribution figures |



\### 3. View Results

All training logs, model weights, evaluation metrics, and figures are automatically saved to experiments/ and reports/.



\## 📊 Key Results



\### Internal Test Set (ChestX-ray2017)

| Metric | Value |

| :--- | :---: |

| Accuracy | 94.23% |

| AUC | 0.9715 |

| Pneumonia Recall | 0.96 |

| Normal Recall | 0.91 |



\### External Validation Set (RSNA)

| Metric | Value |

| :--- | :---: |

| Accuracy | 82.0% |

| AUC | 0.919 |

| Pneumonia Recall | 0.91 |

| Normal Recall | 0.72 |



\### Model Comparison

| Model | Accuracy | Parameters | CPU Latency |

| :--- | :---: | :---: | :---: |

| \*\*ResNet-18 (Ours)\*\* | \*\*94.23%\*\* | 11.3M | 8.3 ms |

| ResNet-50 | 92.47% | 24.0M | 20.5 ms |

| DenseNet-121 | 90.87% | 7.2M | 29.0 ms |

| EfficientNet-B0 | 87.34% | 4.3M | 12.6 ms |



\## 📥 Model Weights \& Reproducibility

Trained model weights are available in the models/ directory.



To exactly reproduce the results:



* Random seed: 42 (set in all notebooks)



* Hardware: Single NVIDIA GPU with CUDA 12.6, 16 GB memory



* Training script: 01\_train\_resnet18.ipynb with default hyperparameters



\## 📝 Citation

If this project is helpful to your work, please cite our paper. Manuscript in preparation; citation information will be updated upon publication.



\## 📧 Contact

Author: Yueyang Yi

Email:Email：yizhiyang0511@gmail.com



GitHub:  \[05115098](https://github.com/05115098)



\## 📄 License

This project is open-sourced under the MIT License.

