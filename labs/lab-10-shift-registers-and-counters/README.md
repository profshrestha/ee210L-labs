# Lab 10: Shift Registers and Counters

**[Download the Lab 10 Report (PDF)](EE210L-Lab10-Report.pdf)**

Check Canvas for deliverables, deadlines, and grading rubric.

## 1. Objectives

- Build a ripple counter from JK flip-flops and see why it is called "ripple".
- Use a 74LS163 synchronous counter and compare its behavior with the ripple counter.
- Use the synchronous clear to make a counter with a shortened modulus.
- Load, hold and shift data in a 74LS194 universal shift register.
- Build a ring counter and a Johnson counter.

## 2. Equipment and Parts

- Breadboard, jumper wires, DC power supply, DMM
- Function generator and oscilloscope
- ICs: 74LS73 (dual JK flip-flop), 74LS163 (synchronous 4-bit counter), 74LS194 (universal
  shift register), 74LS00 (NAND)

## 3. Background

### 3.1 Ripple vs Synchronous Counters

In a **ripple** (asynchronous) counter, each flip-flop is clocked by the output of the one
before it. Stage 1 toggles, which clocks stage 2, which clocks stage 3, and so on. The
count is correct once everything settles, but the stages do not change at the same instant.
The change ripples down the chain, one propagation delay per stage.

That has a real consequence. Between the clock edge and the moment the last stage settles,
the counter's outputs pass through **transient states that are not part of the count
sequence**. Going from 0111 to 1000, a ripple counter may momentarily show 0110, 0100, and
0000 before landing on 1000. Anything watching those outputs, a decoder for example,
will see brief false pulses called **decoding glitches**.

In a **synchronous** counter, every flip-flop is clocked from the same signal at the same
instant, and combinational logic decides what each one should do next. All bits change
together, so there are no transient states. This is why the 74LS163 exists and why real
designs almost never use ripple counters for anything that other logic watches.

### 3.2 74LS163 Pinout (Synchronous 4-Bit Counter)

```
                74LS163 (synchronous 4-bit binary counter)
                       ┌───────∪───────┐
              CLR̅   1 ─┤               ├─ 16  V_CC
              CLK   2 ─┤               ├─ 15  RCO
                A   3 ─┤               ├─ 14  QA
                B   4 ─┤               ├─ 13  QB
                C   5 ─┤               ├─ 12  QC
                D   6 ─┤               ├─ 11  QD
              ENP   7 ─┤               ├─ 10  ENT
              GND   8 ─┤               ├─  9  LOAD̅
                       └───────────────┘
```

- `QA` is the least significant output bit, `QD` the most significant.
- `A`–`D` are the parallel load data inputs.
- `CLR̅` (pin 1) and `LOAD̅` (pin 9) are both **synchronous**: they take effect on the next
  rising clock edge, not immediately. This is the key difference between the 74LS163 and the
  otherwise-identical 74LS161, whose clear is asynchronous.
- `ENP` and `ENT` must both be HIGH for the counter to count.
- `RCO` (ripple carry out) goes HIGH when the count reaches 1111 and `ENT` is HIGH. It is
  meant to drive the enable of the next counter in a cascade.

### 3.3 Shortening the Modulus

A 74LS163 naturally counts 0 to 15. To make it count a shorter sequence, detect the state
where you want it to restart and use that to assert `CLR̅` or `LOAD̅`.

For a mod-10 counter (0 through 9), decode state 9 (`1001`) with a NAND gate on `QD` and
`QA`, and feed the result into `CLR̅`. On the next rising edge, the synchronous clear takes
the counter to 0000 instead of 10. Because the clear is synchronous, the counter never
actually displays state 10, not even for a nanosecond. Doing this on a chip with an
asynchronous clear produces a brief glitch at state 10, which is a classic source of hard-
to-find bugs.

### 3.4 74LS194 Pinout (Universal Shift Register)

```
              74LS194 (4-bit bidirectional universal shift register)
                       ┌───────∪───────┐
              CLR̅   1 ─┤               ├─ 16  V_CC
           SR SER   2 ─┤               ├─ 15  QA
                A   3 ─┤               ├─ 14  QB
                B   4 ─┤               ├─ 13  QC
                C   5 ─┤               ├─ 12  QD
                D   6 ─┤               ├─ 11  CLK
           SL SER   7 ─┤               ├─ 10  S1
              GND   8 ─┤               ├─  9  S0
                       └───────────────┘
```

The two mode-select pins choose what happens on each rising clock edge:

| S1 | S0 | Mode |
|---|---|---|
| 0 | 0 | Hold: outputs do not change |
| 0 | 1 | Shift right: `QA → QB → QC → QD`, `SR SER` enters at `QA` |
| 1 | 0 | Shift left: `QD → QC → QB → QA`, `SL SER` enters at `QD` |
| 1 | 1 | Parallel load: `A B C D` are captured |

`CLR̅` (pin 1) is asynchronous and active low. Tie it HIGH except when clearing.

### 3.5 Ring and Johnson Counters

Feed a shift register's output back to its own serial input and it counts by circulating a
pattern rather than by binary arithmetic.

- **Ring counter**: `QD` back to `SR SER`. Load a single 1 and it walks around the four
  positions: `1000 → 0100 → 0010 → 0001 → 1000`. Four states, and each state is already
  decoded on its own output line, which is why ring counters are used to sequence machinery
  without any decoding logic.
- **Johnson counter**: `Q̅D` back to `SR SER` instead. The inverted feedback gives eight
  states from four flip-flops: `0000 → 1000 → 1100 → 1110 → 1111 → 0111 → 0011 → 0001 →
  0000`. Twice the states of a ring counter, and only two-input gates are needed to decode
  any one of them.

Because the 74LS194 has no `Q̅` outputs, take `QD` through an inverter for the Johnson
counter, or use a NAND gate wired as an inverter from the 74LS00.

## 4. Lab Work

This lab has no pre-lab. Where a part asks for a prediction, write it in the report before you
power on.

### 4.1 Ripple Counter

1. In the report, write the count `2Q 1Q` you expect after each of four clock edges, starting
   from `00`.
2. With the power off, wire both JK flip-flops of the 74LS73 in toggle mode (`J = K = 1`,
   `CLR̅` HIGH). Remember: **V_CC on pin 4, GND on pin 11.** Clock the first stage from the
   function generator at 10 kHz, and wire `1Q` (pin 12) into `2CLK` (pin 5).
3. Power on. Put scope channel 1 on the clock and channel 2 on `1Q`, and record the frequency
   of each. Move channel 2 to `2Q` (pin 9) and record that frequency.
4. **Read the count.** Put channel 1 on `1Q` and channel 2 on `2Q`. Starting where both are
   LOW, read `2Q 1Q` after each of the next four changes of `1Q`, and compare the result with
   your prediction.
5. **Find the ripple.** Trigger on the falling edge of `1Q` and expand the timebase until you
   can see that `2Q` changes *after* `1Q`, not with it. Measure the delay and capture the
   waveform.
6. Note in your report how large that delay would grow in an 8-bit ripple counter.

### 4.2 Synchronous Counter

1. Power off. Place the 74LS163 (**pin 16 to +5 V, pin 8 to GND**). Tie `ENP` (pin 7),
   `ENT` (pin 10), `CLR̅` (pin 1) and `LOAD̅` (pin 9) to +5 V so the counter simply counts.
2. In the report, write the state at which you expect `RCO` (pin 15) to go HIGH.
3. Clock it from the function generator at about 2 Hz. Power on and record `QD QC QB QA` and
   `RCO` for eight consecutive counts that include the wrap from 1111 to 0000.
4. Raise the clock to 10 kHz. Put channel 1 on the clock and channel 2 on `QA`, then move
   channel 2 to `QD`. Record the frequency at each output.

### 4.3 Mod-10 Counter

1. In the report, work out which two outputs to NAND together to detect state 9 (`1001`) for
   the mod-10 circuit of §3.3, and explain why the other two outputs do not need to be
   included.
2. Power off. Wire that NAND gate on the 74LS00 and feed its output to `CLR̅` (pin 1) in place
   of the +5 V tie.
3. Power on with the slow clock. Record six consecutive counts that include the return to 0,
   and confirm the counter goes `... 8 → 9 → 0` and never displays 10.

### 4.4 Universal Shift Register

1. Power off. Place the 74LS194 (**pin 16 to +5 V, pin 8 to GND**). Tie `CLR̅` (pin 1) HIGH.
2. Clock it from the function generator at about 2 Hz. Wire `S0` (pin 9) and `S1` (pin 10)
   to the rails so you can select modes by hand, and power on.
3. **Parallel load.** Set `S1 S0 = 11`, put `1011` on `A B C D`, and let one clock edge
   pass. Record the outputs.
4. **Hold.** Set `S1 S0 = 00` and let several clock edges pass. Record the outputs and
   confirm nothing changed.
5. **Shift right.** Set `S1 S0 = 01` with `SR SER` (pin 2) tied LOW. Record the outputs
   after each of four clock edges.

### 4.5 Ring Counter

1. In the report, write the pattern you expect after each clock edge.
2. Power off. Wire `QD` (pin 12) back to `SR SER` (pin 2), in place of the connection to GND.
3. Power on. Load `1000` using parallel load mode, then switch to shift right.
4. Record the outputs for four clock edges and confirm the pattern is back at `1000`.

### 4.6 Johnson Counter

1. In the report, write the pattern you expect after each clock edge.
2. Power off. Take `QD` (pin 12) through an inverter, using a spare NAND gate on the 74LS00
   with both inputs tied together, and feed the inverted signal to `SR SER` (pin 2).
3. Power on. Clear the register with `CLR̅`, then shift right.
4. Record the outputs for eight clock edges and confirm the pattern is back at `0000`.
5. Compare the number of states, and the decoding logic each state needs, when four
   flip-flops form a ring counter, a Johnson counter and a binary counter.

### 4.7 Shut Down

Turn off the supply and the function generator, disconnect the leads, and return the ICs to
your kit.

## 5. Report

Fill in the report and hand it in at the end of the lab. Include your oscilloscope capture
for §4.1.
