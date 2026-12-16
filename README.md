# PineIR: 3D molecular structures from an infrared spectrum alone

[![arXiv](https://img.shields.io/badge/arXiv-2611.34334-b31b1b.svg)](https://arxiv.org/abs/2611.34334)
&nbsp;Paper: <https://arxiv.org/abs/2611.34334>

![PineIR builds a molecule atom by atom from its IR spectrum](docs/PineIR-animated_abstract.gif)

PineIR generates candidate 3D structures of a molecule from its IR spectrum, with no other input. It builds the molecule atom by atom. Each atom carries its own contribution to the spectrum (its atom-resolved spectrum, pIR), which is subtracted from the input before the next atom is generated. The model has two stages:

1. **An atom autoencoder** maps each atom of a molecule to a 16-dimensional latent,  from which a decoder rebuilds the structure and a second decoder the atom's pIR.
2. **An autoregressive generator** picks the element of the next atom and samples its latent with a diffusion head, conditioned on the input spectrum and on what is left of it after the atoms so far.

Both stages are trained on **PineIRDB**: harmonic IR spectra of 4.6 million structures of 3.1 million molecules (PCQM4Mv2 and GEOM-QM9), conformer ensembles included, computed with the machine-learned potential SO3LR.

This repository holds the code, data and trained models to reproduce the paper's
results with PineIR, and to train the models again.

## Install

Python 3.11 or 3.12 and [uv](https://docs.astral.sh/uv/):

```bash
git clone <this repository> PineIR && cd PineIR
uv sync
```

## Run

```bash
uv run python scripts/download.py   # test sets + trained models from Alexandria
GPUS=4 scripts/reproduce_tables.sh runs   # the paper's tables
```

To generate structures for your own spectrum, download the training data, train the
models again or find the expected results, see **[HOWTO.md](HOWTO.md)**.

## Citation

```bibtex
@misc{benedini2026pineir,
  title  = {PineIR: 3D molecular structures from an infrared spectrum alone},
  author = {Benedini, Giulio and De Breuck, Pierre-Paul and Marques, Miguel A. L. and Botti, Silvana},
  year   = {2026},
  eprint = {2611.34334},
  archivePrefix = {arXiv},
  doi    = {10.48550/arXiv.2611.34334},
}
```

## License

The code and the trained checkpoints are released under the MIT license ([LICENSE](LICENSE)). The valency table in `src/pineir/eval/graph_validity/` is third-party code under its own MIT license ([THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)). The datasets are released under CC BY 4.0, compatible with the licenses of their sources ([data/README.md](data/README.md#licenses)).
