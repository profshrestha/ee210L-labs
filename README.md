# EE 210L: Digital Circuits and Logic Design Lab

Lab instructions and report templates for EE 210L.

Check Canvas for deliverables, deadlines, and grading rubric.

## Labs

All ten labs in the release plan are out and live on `main`, each with its lab page, report PDF
and report source. A released lab takes those three files to `main`, and its draft copy here is
deleted.

**This branch holds only unreleased material.** Keeping a second copy around is how an edit
ends up in the wrong file, and labs 8 to 10 had already drifted apart from their reviewed
copies before this was cleaned up.

### Drafted but not in the release plan

These are held in case the plan changes. Folder names carry the number each lab had when it was
drafted. Their report PDFs are rendered from HTML in [`report-src/`](report-src/), next to
`report.css`.

| Lab | Draft folder |
|-----|---|
| [Boolean Simplification and K-Maps](labs/lab-02-boolean-simplification-and-k-maps/README.md) | superseded by Lab 2 and Lab 4 on `main`, kept as an archive |
| [Combinational Logic in Verilog](labs/lab-08-combinational-logic-in-verilog/README.md) | `lab-08-...` |
| [Sequential Logic in Verilog](labs/lab-09-sequential-logic-in-verilog/README.md) | `lab-09-...` |
| [First FPGA Design](labs/lab-10-first-fpga-design/README.md) | `lab-10-...` |
| [Counters and Memory on the FPGA](labs/lab-11-counters-and-memory-on-fpga/README.md) | `lab-11-...`, removed from the plan on 2026-11-30 |

Lab 11 cannot come back on its own. As drafted it asks students to bring `counter4.v`, `shift4.v`
and a ring counter written in the old Lab 9, and it links to the old Lab 10 for constraints
files. Bringing it back means restoring the three labs above it, or rewriting it to reach the
board without them.

## Lab Equipment

Each station has a digital multimeter (DMM), DC power supply, oscilloscope, function generator, and a computer with a Verilog toolchain.

Of the archived drafts, the two Verilog labs are simulation only, and the first FPGA lab and Lab 11 use the **PYNQ-Z2** board (Xilinx Zynq XC7Z020, part `xc7z020clg400-1`) with Vivado.

## Parts Kit

| Part | Function |
|------|----------|
| 74LS00 | Quad 2-input NAND gate |
| 74LS02 | Quad 2-input NOR gate |
| 74LS04 | Hex inverter (NOT) |
| 74LS08 | Quad 2-input AND gate |
| 74LS32 | Quad 2-input OR gate |
| 74LS86 | Quad 2-input XOR gate |
| 74LS73 | Dual JK flip-flop |
| 74LS74 | Dual D flip-flop |
| 74LS85 | 4-bit magnitude comparator |
| 74LS90 | Decade counter |
| 74LS138 | 3-to-8 decoder |
| 74LS148 | 8-to-3 priority encoder |
| 74LS151 | 8:1 multiplexer |
| 74LS163 | Synchronous 4-bit counter |
| 74LS194 | Universal shift register |
| 74LS279 | Quad SR latch |
| 74LS283 | 4-bit full adder |

## Before Every Lab

1. Read the lab instructions and work through any pre-lab calculations **before** you arrive.
2. Download the lab report template from the lab folder.
3. Bring your parts kit.
