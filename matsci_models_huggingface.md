# Materials Science Models on HuggingFace for Intel GPU (Aurora)

## NLP / Literature Mining

| Model | HuggingFace ID | Description |
|-------|----------------|-------------|
| **MatSciBERT** | `m3rg-iitd/matscibert` | BERT pretrained on 1.2M materials science papers; NER, relation extraction |
| **MaterialsBERT** | `pranav-s/materialsbert` | BERT for solid-state materials literature |
| **SciBERT** | `allenai/scibert_scivocab_uncased` | General scientific text; good baseline |

These are the easiest to run on Intel GPU — standard BERT ops are fully
supported by Intel Extension for PyTorch (IPEX).

---

## Crystal Structure & Property Prediction

| Model | HuggingFace ID | Description |
|-------|----------------|-------------|
| **Graphormer** | `microsoft/graphormer-base-pcqm4mv2` | Graph Transformer for molecular/crystal properties |
| **CHGNet** | `Microsoft/chgnet-0.3.0` | Crystal Hamiltonian GNN; energy, forces, magnetic moments |
| **MACE-MP-0** | `mace-community/mace-mp-0` | Universal interatomic potential; 89 elements |
| **SevenNet** | `SevenNet/SevenNet-0_11July2024` | Universal ML force field trained on MPtrj |

---

## Universal Force Fields / Interatomic Potentials

| Model | HuggingFace ID | Description |
|-------|----------------|-------------|
| **MACE-OFF23** | `ACEsuit/mace-off23-small` | Organic molecules force field |
| **ORB-v2** | `orbital-materials/orb-v2` | Fast universal force field (GNN) |
| **UMA** | `facebook/uma-small` | Meta's Universal Materials Approximator |
| **EquiformerV2** | `fairchem/EquiformerV2-31M-S2EF-OC20-All+MD` | OC20 catalyst surface model |

---

## LLMs Fine-tuned for Chemistry / Materials

| Model | HuggingFace ID | Description |
|-------|----------------|-------------|
| **LlaSMol** | `ozyysm/LlaSMol` | Llama-2 fine-tuned on SMILES/molecular tasks |
| **ChemLLM** | `AI4Chem/ChemLLM-7B-Chat` | Materials & chemistry chat model |
| **Galactica-6.7B** | `facebook/galactica-6.7b` | Scientific reasoning incl. chemistry/materials |
| **MatText** | `GT4SD/mattext-regression` | Text-based crystal property prediction |

---

## Intel-specific / Aurora-ready

Intel's **matsciml** library targets Aurora directly and provides
SYCL-optimized wrappers for common GNN architectures:

```bash
pip install matsciml
# Architectures: MACE, SchNet, DimeNet++, Equiformer
```

Corresponding HuggingFace models:
- `Intel/matsciml-mace-oc22` — OC22 dataset, SYCL-optimized
- `Intel/matsciml-graphormer-oqmd` — OQMD crystal properties

---

## Recommended Test Order for Intel GPU (PVC)

### Setup

```bash
pip install intel-extension-for-pytorch transformers torch
```

### Priority order

| Priority | Model | Reason |
|----------|-------|--------|
| 1 | **MatSciBERT** | Pure BERT, works out-of-the-box with IPEX |
| 2 | **CHGNet** | Good GNN test, PyTorch Geometric backend |
| 3 | **MACE-MP-0** | Tests equivariant GNN on Intel GPU |
| 4 | **Galactica-6.7B** | LLM inference on PVC; tests large model throughput |
| 5 | **EquiformerV2** | Hardest; tests custom CUDA→SYCL op translation |

### SYCL/XPU backend pattern

```python
import torch
import intel_extension_for_pytorch as ipex
from transformers import AutoModel, AutoTokenizer

model = AutoModel.from_pretrained("m3rg-iitd/matscibert")
model = model.to("xpu")          # move to Intel GPU
model = ipex.optimize(model)     # IPEX graph optimization

tokenizer = AutoTokenizer.from_pretrained("m3rg-iitd/matscibert")
inputs = tokenizer("The band gap of ZnO is 3.37 eV.", return_tensors="pt")
inputs = {k: v.to("xpu") for k, v in inputs.items()}

with torch.no_grad():
    outputs = model(**inputs)
```

### GNN models (CHGNet, MACE)

```python
from chgnet.model import CHGNet
import torch

model = CHGNet.load()
model = model.to("xpu")

# Run inference on a crystal structure
from pymatgen.core import Structure
structure = Structure.from_file("POSCAR")
prediction = model.predict_structure(structure)
print(prediction)
```
