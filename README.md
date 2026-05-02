# Vhdl-mux-demux-design
This project focuses on the design and simulation of a 2:1 Multiplexer (MUX) and a 1:2 Demultiplexer (DEMUX) using VHDL. The main goal is to understand how digital systems select and route data efficiently using combinational logic circuits.
# Multiplexer and Demultiplexer Design using VHDL

## 📌 Overview
This project implements a 2:1 Multiplexer (MUX) and a 1:2 Demultiplexer (DEMUX) using VHDL. The designs are simulated using ModelSim to verify functionality.

## 🎯 Objective
- Design a 2:1 MUX using VHDL
- Design a 1:2 DEMUX using VHDL
- Simulate and verify outputs

## ⚙️ Tools Used
- VHDL
- ModelSim

## 📂 Project Structure
- mux/ → Contains MUX design and testbench
- demux/ → Contains DEMUX design and testbench
- docs/ → Project documentation
- images/ → Simulation outputs

## 🔧 MUX Logic
- Select line (S)
- Output = I0 when S=0
- Output = I1 when S=1

## 🔧 DEMUX Logic
- Input routed to one of two outputs based on select line

## ▶️ How to Run
1. Open ModelSim
2. Compile VHDL files
3. Run testbench
4. Observe waveform output

## 📊 Output
Simulation waveforms confirm correct switching and routing.

## 👨‍💻 Author
Akhilesh Patil
