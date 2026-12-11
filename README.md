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
```

## Upload this project to GitHub

1. Sign in at [GitHub](https://github.com/).
2. Select **New repository**.
3. Enter a repository name, for example `vlsi-design-task-1`.
4. Choose **Public** or **Private**, then select **Create repository**.
5. Extract this ZIP file on your computer.
6. Open a terminal inside the extracted project folder and run:

```bash
git init
git add .
git commit -m "Add Task 1 Verilog digital circuit designs"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/vlsi-design-task-1.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username and use the repository URL shown by GitHub.

## Evidence and documentation

Place your EDA Playground screenshots and waveform screenshots in `docs/screenshots/`. Add a short note for each screenshot explaining which design and simulation it demonstrates. Add generated `.vcd` waveform files to `simulation/` if you want to preserve them in the repository.

## Notes

- The testbenches apply the input combinations and print the observed outputs.
- The 4-bit Ripple Carry Adder testbench checks all 512 combinations of its two 4-bit operands and carry input.
- These are clean, standalone repository versions of the circuits represented in the supplied EDA Playground screenshots. Review the code and run the simulations before submitting.
