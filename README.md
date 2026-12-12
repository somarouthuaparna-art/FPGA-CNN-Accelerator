# FPGA-Based CNN Accelerator for Image Classification

An FPGA-based neural network accelerator developed using Verilog HDL and implemented on the Xilinx Zynq-7000 platform.

## Project Overview

This project explores hardware acceleration of neural network inference for handwritten digit classification using the MNIST dataset.

The design uses Verilog HDL for hardware implementation and integrates with the Zynq-7000 platform through the Vivado development environment.

## Hardware Platform

| Component | Specification |
|---|---|
| Development Board | ZedBoard |
| FPGA Device | Xilinx Zynq-7000 |
| FPGA Part | xc7z020clg484-1 |
| Development Tool | Xilinx Vivado 2018.2 |
| Hardware Description Language | Verilog HDL |
| Dataset | MNIST |

## Repository Contents

| File / Directory | Description |
|---|---|
| `mnist_nn.v` | Verilog implementation for calculating scores for 10 output classes |
| `testbench/` | Testbench files |
| `README.md` | Project documentation |

*Additional Vivado project files, model parameters, software components, and implementation documentation will be organized as the repository is expanded.*

## Design Overview

The current Verilog source processes input pixel data using stored weights and biases to calculate scores for 10 output classes.

The project targets FPGA-based neural network inference on the Zynq-7000 platform.

## Tools and Technologies

- Verilog HDL
- Xilinx Vivado 2018.2
- Zynq-7000 SoC
- FPGA-based hardware acceleration
- MNIST handwritten digit dataset

## Project Status

The repository currently contains selected Verilog source code and testbench files. The complete Vivado project structure and supporting documentation are being organized.

## Author

**Aparna Somarouthu**

B.Tech Electronics and Communication Engineering  
Honours in VLSI | Expected Graduation: 2027

[LinkedIn](https://linkedin.com/in/aparnasomarouthu-b91351409)
