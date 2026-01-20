# 🧬 SculptDrug: A Spatial Condition-Aware Bayesian Flow Model for Structure-based Drug Design

**SculptDrug** is a novel **spatial condition-aware generative model** designed for **structure-based drug design (SBDD)**. It leverages a **Bayesian Flow Network (BFN)** to integrate hierarchical structural information and spatial protein constraints, enabling the generation of high-affinity, geometry-consistent ligands.

---

## 🖼️ Framework Overview

![Model Framework](pic/framework_overall.png)

---
## Code Availability

The implementation is under active reorganization.  
We plan to release the full codebase shortly to support reproducibility and future research. For evaluation, we provide generated results in the meantime.

## 🚀 Getting Started

### 🔨 Clone the Repository

```bash
git clone https://github.com/decisionintelligence/SculptDrug.git
cd SculptDrug
```

### Environment Setup

The following are the **key dependencies** required to run SculptDrug.

| Library             | Version       |
|---------------------|---------------|
| Python              | 3.9.17        |
| PyTorch             | 2.1.0+cu118   |
| PyTorch Geometric   | 2.3.1         |
| RDKit               | 2023.9.5      |
| PyTorch Lightning   | 2.3.0         |

---

## 📁 Dataset

### 1. CrossDocked Dataset

Download the processed CrossDocked dataset and split files from [Google Drive](https://drive.google.com/drive/folders/1j21cc7-97TedKh_El5E34yI8o5ckI7eK), originally provided by [TargetDiff](https://github.com/guanjq/targetdiff).

Place the following files under the `data/` directory:

- `crossdocked_v1.1_rmsd1.0_pocket10_processed_final.lmdb`
- `crossdocked_pocket10_pose_split.pt`

### 2. Protein Surface Extraction

To extract protein surface accessibility points:

```bash
conda create -n pymesh python=3.9.10
conda activate pymesh
conda install -c conda-forge/label/cf202003 pymesh2

# Run surface extraction
python ./profiles_extract/surface_extract_fast.py /path/to/crossdocked_v1.1_rmsd1.0_pocket10
```

> The fully preprocessed dataset will be released after the camera-ready version of the paper. For now, we provide a test subset for reproducibility.

---

## 🏋️‍♂️ Training

To train SculptDrug from scratch:

```bash
python ./train_bfn.py --config_file configs/default.yaml --exp_name train_model --revision 0 --devices 0
```

---
## 🧪 Generation

To generate ligands using a trained model checkpoint:

```bash
python train_bfn.py --test_only --num_samples 100 --sample_steps 100 --ckpt_path ./checkpoints/checkpoint.ckpt
```

Output will be saved to:

```
./outputs/generated.pt
```

Visualize the generated ligands:

![Generation Result](pic/generation_result.png)

---

## 📊 Evaluation

To evaluate the generated ligands, run:

```bash
bash script/test_baseline.sh --generated_file outputs/generated.pt --exhaustiveness 16
```

The evaluation log will be saved to:

```
outputs/log.txt
```

---

## Acknowledgements

This project builds upon ideas and code from:

- [TargetDiff](https://github.com/guanjq/targetdiff)
- [MolCRAFT](https://github.com/AlgoMole/MolCRAFT)
- [CBGBench](https://github.com/EDAPINENUT/CBGBench)

We thank the original authors for their excellent contributions.  
The code and datasets are released under MIT, CC BY-NC-SA 4.0, and GPL-3.0 licenses where applicable.
