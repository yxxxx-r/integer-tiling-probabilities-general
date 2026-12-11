# Exact Tiling Probabilities for Arbitrary Cardinalities

This repository contains the Python code and reference data for *Exact Tiling Probabilities for Arbitrary Cardinalities*. The paper determines the limiting probability that a uniformly chosen set of a fixed size in a growing integer interval tiles the integers by translation.

## Downloads

- [v1.0.1 — code and data for the 11 December 2026 manuscript (ZIP)](https://github.com/yxxxx-r/integer-tiling-probabilities-general/releases/download/v1.0.1/paper2_tiling_code_20261211.zip)
- [v1.0.0 — code and data for the 5 December 2026 manuscript (ZIP)](https://github.com/yxxxx-r/integer-tiling-probabilities-general/releases/download/v1.0.0/paper2_tiling_code_20261205.zip)

Both releases contain the same programs and numerical data. Each archive records the checksums of its corresponding manuscript.

## Quick start

Extract the ZIP file and open a terminal in the `paper2` folder. With Python 3.11 or later, run the six-point example.

```sh
python counting/generic_reference.py 6 --generic
```

The command prints `937/52514`, the exact limiting tiling probability for sets of size six. See `paper2/README.md` inside the archive for instructions on reproducing the thirty-point example, running the verification checks, and rebuilding all four figures.
