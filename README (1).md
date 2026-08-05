# How Well Do GANs Reproduce Curves, Scans, Flows, and Sketches?

One notebook covering Part 1 (a 2D GAN built from scratch) and Part 2: OCTMNIST
retinal scans, CICIDS 2017 network traffic, and QuickDraw birthday-cake sketches.

    notebooks/Srinitha_Generative_Modelling_Case_Study.ipynb
    outputs/   figures, metric JSON files, checkpoints

## Environment

    pip install -r requirements.txt

A CUDA GPU is needed for the full run. On Colab, choose a GPU runtime; the first
cell installs the packages Colab does not already ship (medmnist, torchmetrics,
torch-fidelity).

## Data

Everything downloads on the first run, nothing is uploaded by hand: OCTMNIST via
the medmnist package, the CICIDS 2017 Wednesday capture (about 225 MB) over HTTP,
and the QuickDraw birthday-cake bitmap file. Downloaded files are reused on later runs.

## Run

Open the notebook and run all cells top to bottom. Figures, metric JSON files and
checkpoints are written under outputs/. Set the epoch/sample values low (see the
configuration cell) for a quick smoke test, or leave them at the full-run values to
reproduce the report figures and numbers.

## Notes

The FID reported for OCTMNIST and QuickDraw is a true Inception-v3 FID (torchmetrics,
2048-d features). Medical outputs are non-diagnostic and the synthetic CICIDS rows are
a modelling demonstration, not validated network data.
