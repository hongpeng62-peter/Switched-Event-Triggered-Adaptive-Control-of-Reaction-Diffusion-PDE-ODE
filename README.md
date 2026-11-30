# Switched Event-Triggered Adaptive Control of Reaction–Diffusion PDE–ODE Systems

Simulation code for switched event-triggered adaptive boundary control of a coupled reaction–diffusion PDE–ODE system, including DeepONet training, closed-loop simulations, and kernel computation-time comparisons.

## Files

| File | Description |
| --- | --- |
| `adaptive_neural_ETC.ipynb` | Main notebook for training, simulations, plotting, and timing |
| `x.dat` | Training input profiles; shape `(N, 51)` |
| `y.dat` | Corresponding finite-difference kernels, flattened row by row; shape `(N, 2601)` |

`N` is the number of samples. Corresponding rows of `x.dat` and `y.dat` must match. These dimensions correspond to the default spatial step `dx=0.02`. Keep both data files in the same directory as the notebook.

## Requirements

- Python 3.10 and CUDA-enabled PyTorch with an NVIDIA GPU.
- DeepXDE with the PyTorch backend, NumPy, SciPy, Matplotlib, and scikit-learn.
- Jupyter Notebook or VS Code with Jupyter support.

Install a compatible CUDA-enabled [PyTorch](https://pytorch.org/get-started/locally/) release, then install the remaining dependencies and select the backend:

```bash
python -m pip install "numpy<2" scipy matplotlib scikit-learn deepxde notebook ipykernel
python -m deepxde.backend.set_default_backend pytorch
```

## Run

1. Download `x.dat` and `y.dat` from the repository's releases/tag/v1.0, and place them in the same directory as the notebook.
2. Open the notebook and select the configured Python environment. Use the notebook directory as the working directory.
3. Run the cells from top to bottom. With the supplied data files, leave the optional data-generation cell commented out.
4. The notebook trains the DeepONet, runs the simulations, and saves PDF figures in the working directory. The final cell reports kernel computation times and speedup ratios.

The default figure settings require LaTeX. If unavailable, set `plt.rcParams["text.usetex"] = False` after the plotting-configuration cell.

The simulations retain full kernel histories and require substantial RAM and computation time. Benchmark timings depend on hardware and exclude model construction and CPU/GPU data transfers.
