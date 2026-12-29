# 3D Equivariant Molecular Learning

How much of a molecular property can we predict from elemental composition alone? What do connectivity, spatial geometry and rotation-equivariant representations add?

[01 · Exploring QM9](notebooks/01_qm9_exploration.ipynb) examines PyG graph tensors, bond orders, distances, angles, and the 19 molecular targets. It compares Matplotlib with interactive XYZ and MOL renderings. Subsequent studies will consider one target at a time before benchmarking models.

## Run locally on Apple Silicon

From the repository root, with native Conda installed, run

```bash
conda create -n qm9-eda python=3.12 pip -y
conda activate qm9-eda
python -m pip install -r requirements.txt
python -m ipykernel install --user --name qm9-eda --display-name "Python (QM9 EDA)"
python -m jupyterlab notebooks/01_qm9_exploration.ipynb
```

Select **Python (QM9 EDA)** and run the cells in order. CPU is sufficient. The first load requires internet and caches [PyG QM9](https://pytorch-geometric.readthedocs.io/en/2.7.0/generated/torch_geometric.datasets.QM9.html) under `~/Library/Caches/molecular-learning/QM9`. Later runs reuse that cache. Use the environment above without RDKit for the preprocessed dataset. Interactive views require WebGL and may need network access.

The [QM9 dataset](https://doi.org/10.1038/sdata.2014.22) provides one equilibrium geometry per entry. Comparing isomers can reveal limitations of composition alone, but cannot isolate the effect of geometry when connectivity changes too.
