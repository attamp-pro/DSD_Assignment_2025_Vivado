# Digital System Design — Verilog and Vivado

A collection of combinational logic circuits and corresponding Verilog testbenches developed for a Digital System Design course using Xilinx Vivado 2025.1.

## Circuit implementations

| Module source | Testbench |
| --- | --- |
| `basic_gates.v` | `basic_gates_tb.v` |
| `bool_expr.v` | `bool_expr_tb.v` |
| `muxes.v` | `mux_tb.v` |
| `priority_encoder4.v` | `priority_encoder4_tb.v` |
| `decoder2to4.v` | `decoder2to4_tb.v` |

## Structure

```text
dsd_assignment.srcs/
├── sources_1/new/    # Verilog design modules
└── sim_1/new/        # Simulation testbenches
```

## Simulation in Vivado

1. Create a Vivado RTL project using a device appropriate to your coursework.
2. Add the Verilog files from `sources_1/new/` as design sources.
3. Add the corresponding files from `sim_1/new/` as simulation sources.
4. Select a testbench as the simulation top.
5. Run Behavioral Simulation using XSIM and compare the signal waveforms with the expected truth table.

The repository contains HDL source files and testbenches, rather than a complete Vivado installation or device-specific bitstream.

## Tools and concepts

Verilog HDL, Vivado 2025.1, XSIM, combinational circuits, Boolean expressions, signal-level simulation and testbenches.

Developed for undergraduate Digital System Design coursework.
