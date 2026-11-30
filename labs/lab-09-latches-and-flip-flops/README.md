# Lab 9: Latches and Flip-Flops

**[Download the Lab 9 Report (PDF)](EE210L-Lab9-Report.pdf)**

Check Canvas for deliverables, deadlines, and grading rubric.

## 1. Objectives

- Operate an SR latch, one of the four in a 74LS279, and find its forbidden state.
- Distinguish level-sensitive latches from edge-triggered flip-flops.
- Operate a 74LS74 D flip-flop and a 74LS73 JK flip-flop.
- Build a toggle flip-flop and observe frequency division.

## 2. Equipment and Parts

- Breadboard, jumper wires, DC power supply, DMM
- Function generator and oscilloscope
- ICs: 74LS279 (quad SR latch), 74LS74 (dual D flip-flop), 74LS73 (dual JK flip-flop)

## 3. Background

### 3.1 Storage from Feedback

Everything so far has been combinational: the output depended only on the present inputs.
Feed a gate's output back to its own input and the circuit gains **memory**: the output now
depends on what happened before.

Cross-couple two NAND gates and you get an SR latch:

```
        S̅ ──┐
            ├─NAND──┬── Q
        ┌───┘       │
        │   ┌───────┘
        │   │
        └───┼───────┐
            │       │
        R̅ ──┴─NAND──┴── Q̅
```

With `S̅` and `R̅` both HIGH the latch holds whatever it was last set to. Pulling `S̅` LOW
sets `Q = 1`; pulling `R̅` LOW resets `Q = 0`.

### 3.2 The Forbidden State

Pull `S̅` and `R̅` LOW at the same time and both outputs go HIGH, so `Q` and `Q̅` are equal,
which contradicts what those labels mean. Worse, when you release both inputs together the
latch settles into whichever state wins a race between the two gates. Which one wins
depends on manufacturing tolerances and temperature, so the result is genuinely
unpredictable. That is why this input combination is called **forbidden**, and why every
practical flip-flop design makes it impossible to reach.

### 3.3 Level-Sensitive vs Edge-Triggered

A **latch** is transparent: while its enable is asserted, the output follows the input
continuously. Whatever noise appears on `D` during that window lands in the latch.

A **flip-flop** samples its input only at a clock **edge**, an instant rather than a
window. Everything in a synchronous digital system is built from edge-triggered flip-flops
for exactly this reason: it confines the moment when data can change to a single, known
point in time.

The 74LS74 is positive-edge-triggered: it captures `D` on the rising edge of the clock and
ignores it the rest of the time.

### 3.4 Setup and Hold Time

Data cannot arrive at the same instant as the clock edge. It has to be stable for a
**setup time** before the edge and a **hold time** after it. Violate either and the
flip-flop can enter a **metastable** state, sitting at an invalid voltage between 0 and 1
for an unpredictable time before falling to one side. Timing analysis in real design is
mostly about proving setup and hold are never violated.

### 3.5 74LS74 Pinout (Dual D Flip-Flop)

```
                    74LS74 (dual D flip-flop)
                       ┌───────∪───────┐
             1CLR̅   1 ─┤               ├─ 14  V_CC
               1D   2 ─┤               ├─ 13  2CLR̅
             1CLK   3 ─┤               ├─ 12  2D
             1PRE̅   4 ─┤               ├─ 11  2CLK
               1Q   5 ─┤               ├─ 10  2PRE̅
               1Q̅   6 ─┤               ├─  9  2Q
              GND   7 ─┤               ├─  8  2Q̅
                       └───────────────┘
```

`PRE̅` (preset) and `CLR̅` (clear) are **active-low, asynchronous**: they force the output
immediately, ignoring the clock. **Tie both to +5 V** whenever you are not deliberately
using them, or the flip-flop will not respond to its clock at all.

### 3.6 74LS73 Pinout (Dual JK Flip-Flop)

```
                    74LS73 (dual JK flip-flop)
                       ┌───────∪───────┐
             1CLK   1 ─┤               ├─ 14  1J
             1CLR̅   2 ─┤               ├─ 13  1Q̅
               1K   3 ─┤               ├─ 12  1Q
             V_CC   4 ─┤               ├─ 11  GND
             2CLK   5 ─┤               ├─ 10  2K
             2CLR̅   6 ─┤               ├─  9  2Q
               2J   7 ─┤               ├─  8  2Q̅
                       └───────────────┘
```

> **Warning.** The 74LS73 does **not** use the usual power pins. **V_CC is pin 4 and GND is
> pin 11.** Wiring it like a normal 14-pin chip will destroy it. Check this twice before
> you apply power.

The JK flip-flop removes the forbidden state: where SR would be illegal, `J = K = 1`
toggles the output instead. Its behavior:

| J | K | Q after clock edge |
|---|---|---|
| 0 | 0 | hold |
| 0 | 1 | 0 (reset) |
| 1 | 0 | 1 (set) |
| 1 | 1 | toggle |

### 3.7 74LS279 Pinout (Quad SR Latch)

```
                     74LS279 (quad S̅R̅ latch)
                      ┌───────∪───────┐
              1R̅   1 ─┤               ├─ 16  V_CC
             1S̅1   2 ─┤               ├─ 15  4S̅
             1S̅2   3 ─┤               ├─ 14  4R̅
              1Q   4 ─┤               ├─ 13  4Q
              2R̅   5 ─┤               ├─ 12  3S̅2
              2S̅   6 ─┤               ├─ 11  3S̅1
              2Q   7 ─┤               ├─ 10  3R̅
             GND   8 ─┤               ├─  9  3Q
                      └───────────────┘
```

Each latch is the cross-coupled NAND pair of §3.1, with only `Q` brought out to a pin.
Latches 1 and 3 have two set inputs that are internally ANDed; tie the unused one HIGH.
16-pin package: **pin 16 = V_CC, pin 8 = GND**.

## 4. Lab Work

This lab has no pre-lab. Where a part asks for a prediction, write it in the report before you
power on.

### 4.1 SR Latch

1. In the report, write the `Q` and `Q̅` you expect for each row of the latch table, including
   the row with both inputs LOW. §3.1 and §3.2 have what you need.
2. With the power off, place the 74LS279 (**pin 16 to +5 V, pin 8 to GND**). Use latch 2,
   which has a single set input: `2R̅` (pin 5), `2S̅` (pin 6), `2Q` (pin 7). Wire `2S̅` and
   `2R̅` to the rails.
3. Power on with both inputs HIGH. Work down the latch table, setting `2S̅` and `2R̅` as each
   row shows, and record the voltage at `2Q` and its logic level.
4. **Release test.** The last row leaves both inputs LOW, the forbidden state. Join `2S̅` and
   `2R̅` to a single wire so that they change together, and move that wire from GND to +5 V,
   which releases both at once. Record where the latch lands. Return the wire to GND and
   repeat, five releases in all.

### 4.2 D Flip-Flop

1. In the report, write the `Q` you expect after a rising clock edge with `D = 1` and with
   `D = 0`.
2. Power off. Place the 74LS74 (**pin 14 to +5 V, pin 7 to GND**). **Tie `1PRE̅` (pin 4) and
   `1CLR̅` (pin 1) to +5 V.**
3. Drive `1CLK` (pin 3) from the function generator: 1 kHz square wave, 0 V to 5 V. Verify
   the levels on the scope **before** connecting it to the chip.
4. Wire `1D` (pin 2) to the rails and power on. Put `D` HIGH, let a few clock edges pass, and
   record `Q` and `Q̅`. Put `D` LOW and record them again.
5. **Transparency check.** Disconnect the generator and hold `CLK` at a fixed HIGH level,
   then change `D` several times. Record whether `Q` follows `D`. Repeat with `CLK` held LOW.
6. **Asynchronous clear.** Reconnect the clock, put `D` HIGH, and hold `1CLR̅` LOW. Record
   `Q`, and whether the running clock changes it while `1CLR̅` is LOW. Return `1CLR̅` to
   +5 V.

### 4.3 JK Flip-Flop

1. In the report, write the behavior you expect for each `J`, `K` combination, and explain
   why `J = K = 1` is well defined while `S̅ = R̅ = 0` on the latch of §4.1 is not.
2. Power off. Place the 74LS73. **V_CC goes on pin 4 and GND on pin 11.** Check it twice.
   Tie `1CLR̅` (pin 2) to +5 V.
3. Drive `1CLK` (pin 1) from the function generator at 1 kHz. Wire `1J` (pin 14) and `1K`
   (pin 3) to the rails.
4. Power on and test all four `J`/`K` combinations. For each, record `1Q` (pin 12) and
   compare it with your prediction. For `J = K = 1`, use the scope rather than the DMM,
   because the output is a square wave, not a static level.

### 4.4 Frequency Division

1. In the report, write the frequency you expect at `1Q` with `J = K = 1`, and at `2Q` once
   the second stage of step 3 is added.
2. Put scope channel 1 on the clock and channel 2 on `1Q`. Measure both frequencies and
   capture the two traces together.
3. Feed `1Q` into the clock input of the second flip-flop on the same chip (`2CLK`, pin 5),
   with `2J` and `2K` tied HIGH and `2CLR̅` (pin 6) to +5 V. Measure the frequency at `2Q`
   (pin 9).
4. Note in your report what a chain of toggle flip-flops is actually counting.

### 4.5 Shut Down

Turn off the supply and the function generator, disconnect the leads, and return the ICs to
your kit.

## 5. Report

Fill in the report and hand it in at the end of the lab. Include your oscilloscope capture
for §4.4.
