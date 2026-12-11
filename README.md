# VLSI Design – Task 1: Verilog Digital Circuits

This repository contains Verilog RTL examples and testbenches for basic combinational circuits prepared as part of **Task 1 – Digital Electronics Fundamentals and Verilog HDL Programming**.

## Implemented circuits

- Half Adder
- Full Adder
- 2:1 Multiplexer
- 4:1 Multiplexer
- 4-bit Ripple Carry Adder (built from four Full Adder instances)

## Repository structure

```text
vlsi-task1-github/
├── src/
│   ├── half_adder.v
│   ├── full_adder.v
│   ├── mux_2to1.v
│   ├── mux_4to1.v
│   └── ripple_carry_adder_4bit.v
├── testbench/
│   ├── tb_half_adder.v
│   ├── tb_full_adder.v
│   ├── tb_mux_2to1.v
│   ├── tb_mux_4to1.v
│   └── tb_ripple_carry_adder_4bit.v
├── simulation/
└── docs/
    └── screenshots/
```

## Tools

- Verilog HDL
- Icarus Verilog
- GTKWave

## Run a simulation

Run these commands from the repository's root folder. Example for the Half Adder:

```bash
iverilog -g2012 -o simulation/half_adder.out src/half_adder.v testbench/tb_half_adder.v
vvp simulation/half_adder.out
gtkwave simulation/half_adder.vcd
```

For the Full Adder:

```bash
iverilog -g2012 -o simulation/full_adder.out src/full_adder.v testbench/tb_full_adder.v
vvp simulation/full_adder.out
gtkwave simulation/full_adder.vcd
```

For the 2:1 Multiplexer:

```bash
iverilog -g2012 -o simulation/mux_2to1.out src/mux_2to1.v testbench/tb_mux_2to1.v
vvp simulation/mux_2to1.out
gtkwave simulation/mux_2to1.vcd
```

For the 4:1 Multiplexer:

```bash
iverilog -g2012 -o simulation/mux_4to1.out src/mux_4to1.v testbench/tb_mux_4to1.v
vvp simulation/mux_4to1.out
gtkwave simulation/mux_4to1.vcd
```

For the 4-bit Ripple Carry Adder (include the Full Adder source file):

```bash
iverilog -g2012 -o simulation/ripple_adder.out src/full_adder.v src/ripple_carry_adder_4bit.v testbench/tb_ripple_carry_adder_4bit.v
vvp simulation/ripple_adder.out
gtkwave simulation/ripple_carry_adder_4bit.vcd
