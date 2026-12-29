# 3D Equivariant Molecular Learning

How much of a molecular property can we predict from elemental composition alone? What do connectivity, spatial geometry and rotation-equivariant representations add?

## Environment and Installation

The exploratory analysis was developed and successfully executed
on an Apple Silicon M3 MacBook Pro using CPU-based computation.

### Tested environment

- Python 3.12.8
- PyTorch 2.14.0
- PyTorch Geometric 2.8.0.post1
- NumPy 1.26.4
- pandas 3.0.6
- Matplotlib 3.11.2
- SciPy 1.17.1
- py3Dmol 3.0.0
- JupyterLab 4.7.0

### Installation

Create and activate a Conda environment:

```bash
conda create -n gdl python=3.12.8 -y
conda activate gdl
```

Install the project dependencies:

```bash
python -m pip install -r requirements.txt
```

Register the Jupyter kernel:

```bash
python -m ipykernel install --user --name gdl --display-name "Python (gdl)"
```

Launch JupyterLab from the repository root:

```bash
jupyter lab
```

### Dataset

The QM9 dataset is automatically downloaded and processed by
PyTorch Geometric upon first execution.

The dataset is cached locally at:

```text
~/Library/Caches/molecular-learning/QM9/
```

Subsequent executions reuse the cached dataset.

The dataset is excluded from version control.

### Visualization

The notebooks use Matplotlib for static visualizations and
py3Dmol for interactive molecular visualization.

Interactive visualizations may require local notebook execution
and a WebGL-compatible browser.