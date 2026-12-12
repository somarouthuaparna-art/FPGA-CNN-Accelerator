
# Model Parameters

This directory contains the trained model parameters used by the Verilog inference module.

- `weights.mem` — Weight values for the 10 output classes.
- `bias.mem` — Bias values for the 10 output classes.

These files are loaded by `mnist_nn.v` using Verilog `$readmemh`.
