# Materials Science Models on Kaggle for Intel GPU (Aurora)

## Competitions with Trained Models / Notebooks

| Competition | Kaggle Slug | Task | Models Used |
|-------------|-------------|------|-------------|
| **NOMAD 2018: Transparent Conductors** | `nomad2018-predict-transparent-conductors` | Predict formation energy & bandgap from crystal geometry | SchNet, CGCNN, LightGBM on fingerprints |
| **Predicting Molecular Properties** | `champs-scalar-coupling` | NMR scalar coupling constants from SMILES | MPNN, SchNet, AttentiveFP |
| **Leash Bio – BELKA** | `leash-BELKA` | Small molecule binding prediction | GNN, Transformer on SMILES |
| **NeurIPS 2022 Open Catalyst** | `open-catalyst-2022` | Adsorption energy on catalyst surfaces | GemNet-OC, DimeNet++, EquiformerV2 |

---

## Kaggle Datasets Worth Pulling

| Dataset | Kaggle ID | Content |
|---------|-----------|---------|
| **Materials Project** | `devanshi12/materials-project-dataset` | 140K+ crystal structures, band gaps, formation energies |
| **JARVIS-DFT** | `arjunasthana/jarvis-dft` | DFT properties of 40K materials |
| **QM9** | `zaharch/quantum-machine-9-qm9` | 134K small organic molecules, 19 quantum properties |
| **OQMD** | `thedevastator/open-quantum-materials-database` | 1M+ crystal structures |
| **MatBench** | `ml4science/matbench` | Standardized materials property benchmarks |

---

## Top Notebook Models to Extract and Test on Intel GPU

### 1. CGCNN (Crystal Graph CNN)
Most-forked approach in NOMAD 2018 notebooks:
```bash
kaggle kernels pull tmhrth/cgcnn-starter
```
- Pure PyTorch, straightforward IPEX port
- Predicts formation energy from crystal graph

### 2. SchNet
Common in molecular property notebooks:
```bash
kaggle kernels pull steliosbl/schnet-champs-2019
```
- Continuous-filter CNN for molecules
- Available via `torch_geometric.nn.SchNet`

### 3. MEGNet-style GNN
Materials graph network notebooks:
- Node/edge message passing on crystal graphs
- Works with PyTorch Geometric

### 4. Fingerprint + Gradient Boosting (baseline)
Fast baseline from most competitions:
- Morgan/ECFP fingerprints → XGBoost/LightGBM
- No GPU needed but good correctness check

---

## Kaggle Models Hub (models.kaggle.com)

The Kaggle Models hub is sparse for materials science. Notable entries:

| Model | Kaggle Path | Notes |
|-------|-------------|-------|
| **CGCNN** | `kaggle/cgcnn` (community) | Crystal property prediction |
| **ChemBERTa** | `kaggle/chemberta` | RoBERTa on SMILES strings |
| **AttentiveFP** | via BELKA notebooks | Molecular fingerprint attention |

---

## Running on Intel GPU (Aurora / IPEX)

```python
import torch
import intel_extension_for_pytorch as ipex
from torch_geometric.nn import SchNet

model = SchNet(hidden_channels=128, num_filters=128, num_interactions=6)
model = model.to("xpu")
model = ipex.optimize(model)

# QM9 batch from DataLoader
batch = batch.to("xpu")
out = model(batch.z, batch.pos, batch.batch)
```

For Kaggle notebooks that use CUDA, replace:
```python
# Before
device = "cuda"
torch.cuda.is_available()

# After
device = "xpu"
torch.xpu.is_available()
```

---

## Recommended Test Order

| Priority | Model | Dataset | Why |
|----------|-------|---------|-----|
| 1 | **CGCNN** | Materials Project / NOMAD | Simple GNN, easy IPEX port |
| 2 | **SchNet** | QM9 / CHAMPS | Standard `torch_geometric` op |
| 3 | **ChemBERTa** | BELKA / SMILES | BERT on chemistry text |
| 4 | **MEGNet** | JARVIS-DFT | Tests edge-featured GNN |
| 5 | **GemNet-OC** | Open Catalyst | Most demanding; equivariant GNN |

---

## Notes

- Kaggle's materials science ecosystem lags HuggingFace. For the most
  complete model + weights, pair Kaggle datasets (NOMAD, QM9, JARVIS)
  with HuggingFace models (MACE-MP-0, CHGNet) for testing on Aurora.
- See also: `matsci_models_huggingface.md` for HuggingFace counterparts.
