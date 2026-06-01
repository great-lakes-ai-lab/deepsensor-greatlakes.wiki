# Installation

## Overview

This project uses Python, xarray, PyTorch, and DeepSensor for Great Lakes environmental modeling and observing system design.

Most workflows were developed on:

- macOS (Apple Silicon)
- Linux
- Google Colab
- Google Cloud Platform (GCP)

GPU acceleration is recommended for training models.

---

# 1. Clone the Repository

```bash
git clone https://github.com/great-lakes-ai-lab/deepsensor-greatlakes.git
cd deepsensor-greatlakes
```

---

# 2. Create Environment

Using mamba/conda:

```bash
mamba env create -f environment.yml
mamba activate deepsensor-greatlakes
```

Or using pip and a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
```

---

# 3. Install DeepSensor

```bash
pip install deepsensor
```

Or install the repository in editable mode:

```bash
pip install -e .
```

---

# 4. Verify Installation

Run a quick smoke test:

```python
import deepsensor
import torch
import xarray as xr

print(torch.__version__)
```

---

# 5. Optional GPU Support

GPU acceleration is recommended for training larger models.

## Apple (M-series Macs)

Apple's M4 and M5 GPUS with MPS (Metal Performance Shaders) don't natively support `float64` datatype. Running the deepsensor framework (and likely any torch/tensorflow) processes with `float64` will result in: 
`TypeError: Cannot convert a MPS Tensor to float64 dtype as the MPS framework doesn't support float64. Please use float32 instead.`

Setting the default torch to use `float32` and casting tasked data to `float32` the error still raises from the [neuralprocesses](https://github.com/wesselb/neuralprocesses) that `deepsensor` runs, since the code promotes everything to `float64`. To fix locally there is a simple  change in the (model/loglik.py)[https://github.com/wesselb/neuralprocesses/blob/main/neuralprocesses/model/loglik.py] file. The change is a one-liner on line 49:

```diff
- 49 float64 = B.promote_dtypes(float, np.float64)
+ 49 float64 = B.promote_dtypes(float, np.float32)
```

Note that this will doesn't change the float64 object in the namespace, but simply changes what `B.promote_dtypes` promotes to. It is possible that this type of error may arise on other deepsensor functions that call neuralproceses and likely a similar type fix would be needed. 


You can track the issue at neuralproceses [here](https://github.com/wesselb/neuralprocesses/issues/28)

Update 2026-06-01: Following the above tracker the issue can also be fixed in /deepsensor/model/convnp.py source code:
```diff
+ 33 import torch
  919 context_data, xt, yt, model_kwargs = convert_task_to_nps_args(task)
+ 920 model_kwargs.update({'dtype_lik': torch.float32})
``` 
instead of touching the neuralprocesses source code. Not sure which is better but both will allow MPS. 

## NVIDIA CUDA

Install a CUDA-enabled version of PyTorch following the official PyTorch installation instructions.

## Google Colab / GCP

Many workflows can also be run in:

- Google Colab
- Vertex AI Workbench
- Other cloud notebook environments

---

# 6. Data Access

Most experiments expect locally available Zarr datasets.

Datasets are not stored directly in this repository.

Expected data locations and formats may include:

- Zarr stores
- NetCDF files
- Processed training datasets
- Auxiliary masks and metadata

Example local structure:

```text
/data
    /glsea
    /ice
    /bathymetry
    /processed
```

---

# 7. Known Issues

## Cartopy SSL / Certificate Issues

Some environments may encounter SSL certificate issues when downloading Natural Earth shapefiles.

A common workaround is:

```python
import certifi
import os

os.environ['SSL_CERT_FILE'] = certifi.where()
os.environ['REQUESTS_CA_BUNDLE'] = certifi.where()
```

## Apple Silicon Notes

Some geospatial Python packages may require additional setup on Apple Silicon systems.

Using mamba/miniforge is generally recommended.

## Xarray / Dask Chunking

Large datasets may require careful chunking strategies to avoid excessive memory usage.

## Zarr Locking

Concurrent writes to Zarr stores may require synchronization or careful workflow management.

---

# 8. Additional Resources

- DeepSensor documentation
- PyTorch documentation
- xarray documentation
- Zarr documentation
- Project wiki home page

