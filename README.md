# Exact Tiling Probabilities for Arbitrary Cardinalities

The Python code computes the exact limiting probability that a uniformly chosen set of a given size in a growing integer interval tiles the integers by translation.

[Download the code and reference data (v1.0.0, ZIP)](https://github.com/yxxxx-r/integer-tiling-probabilities-general/releases/download/v1.0.0/paper2_tiling_code_20261205.zip)

## Quick start

Extract the ZIP file and open a terminal in the `paper2` folder. With Python 3.11 or later, run the following command for the six-point example.

```sh
python counting/generic_reference.py 6 --generic
```

The command prints `937/52514`, the exact limiting tiling probability for sets of size six. For instructions on reproducing the thirty-point example, running the verification scripts, and rebuilding all four figures, see `paper2/README.md` inside the archive.
