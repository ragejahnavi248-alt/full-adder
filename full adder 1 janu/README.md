# 1-Bit Full Adder using Verilog

## Overview
A Full Adder is a combinational logic circuit that adds three binary inputs:
- A
- B
- Carry Input (Cin)

It produces:
- Sum
- Carry Output (Cout)

## Truth Table

| A | B | Cin | Sum | Cout |
|---|---|-----|-----|------|
|0|0|0|0|0|
|0|0|1|1|0|
|0|1|0|1|0|
|0|1|1|0|1|
|1|0|0|1|0|
|1|0|1|0|1|
|1|1|0|0|1|
|1|1|1|1|1|

## Logic Equations

Sum = A ^ B ^ Cin

Carry = (A & B) | (B & Cin) | (A & Cin)

## Files

- full_adder.v → Verilog design
- full_adder_tb.v → Testbench
- simulation_results.png → Simulation waveform

## Software Used

- ModelSim / Vivado / Icarus Verilog
- GTKWave (optional)

## Expected Output

The simulation verifies all 8 input combinations and confirms the correct Sum and Carry outputs.