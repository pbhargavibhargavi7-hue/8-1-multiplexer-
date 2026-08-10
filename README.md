8:1 Multiplexer using Verilog HDL

📌 Introduction

An 8:1 Multiplexer (MUX) is a digital circuit that selects one of eight input signals and sends the selected input to a single output.

It has:

- 8 Data Inputs: "I0" to "I7"
- 3 Select Inputs: "S2", "S1", "S0"
- 1 Output: "Y"

🔹 Block Diagram

                    ┌──────────────┐
I0 ────────────────►│              │
I1 ────────────────►│              │
I2 ────────────────►│              │
I3 ────────────────►│    8:1 MUX   ├────► Y
I4 ────────────────►│              │
I5 ────────────────►│              │
I6 ────────────────►│              │
I7 ────────────────►│              │
                    │              │
S2 ────────────────►│              │
S1 ────────────────►│   Select     │
S0 ────────────────►│              │
                    └──────────────┘

🔹 Selection Table

S2| S1| S0| Selected Input| Output Y
0| 0| 0| I0| I0
0| 0| 1| I1| I1
0| 1| 0| I2| I2
0| 1| 1| I3| I3
1| 0| 0| I4| I4
1| 0| 1| I5| I5
1| 1| 0| I6| I6
1| 1| 1| I7| I7

🔹 Boolean Expression

The output can be represented as:

Y = (~S2 & ~S1 & ~S0 & I0)
  | (~S2 & ~S1 &  S0 & I1)
  | (~S2 &  S1 & ~S0 & I2)
  | (~S2 &  S1 &  S0 & I3)
  | ( S2 & ~S1 & ~S0 & I4)
  | ( S2 & ~S1 &  S0 & I5)
  | ( S2 &  S1 & ~S0 & I6)
  | ( S2 &  S1 &  S0 & I7)

🛠️ Tools Used

- Verilog HDL
- Icarus Verilog
- GTKWave
- GitHub

📂 Project Files

"mux_8to1.v"

Contains the Verilog design code for the 8:1 Multiplexer.

"mux_8to1_tb.v"

Contains the testbench used to verify the MUX.

"simulation/simulation_output.txt"

Contains the expected simulation results.

▶️ How to Run the Simulation

Compile the Verilog files:

iverilog -o mux_sim mux_8to1.v mux_8to1_tb.v

Run the simulation:

vvp mux_sim

The testbench generates a waveform file:

mux_8to1.vcd

Open the waveform using GTKWave:

gtkwave mux_8to1.vcd

🧪 Verification

The testbench checks all 8 possible combinations of the three select lines.

S2 S1 S0 = 000 → Y = I0
S2 S1 S0 = 001 → Y = I1
S2 S1 S0 = 010 → Y = I2
S2 S1 S0 = 011 → Y = I3
S2 S1 S0 = 100 → Y = I4
S2 S1 S0 = 101 → Y = I5
S2 S1 S0 = 110 → Y = I6
S2 S1 S0 = 111 → Y = I7

🎯 Conclusion

The 8:1 Multiplexer was successfully designed using Verilog HDL. The testbench verifies all possible select-line combinations and confirms that the correct input is transferred to the output.

This project demonstrates the basic concepts of multiplexing, digital logic, Verilog HDL, testbench design, and simulation.
