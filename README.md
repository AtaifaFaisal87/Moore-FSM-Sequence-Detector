<p align="center">
  <img src="assets/banner.png" alt="Moore FSM Dual Sequence Detector — Binary Pattern Recognition Through Sequential Logic Design" width="100%">
</p>

<p align="center">
  A Moore finite state machine that recognises the serial binary patterns <b><code>101</code></b> and <b><code>110</code></b>,<br>
  designed with JK flip-flops and implemented on a digital logic trainer board.
</p>

<table align="center">
  <tr><td><b>Course</b></td><td>Digital Logic Design (CS-220)</td></tr>
  <tr><td><b>Department</b></td><td>Computer and Information Systems Engineering</td></tr>
  <tr><td><b>University</b></td><td>NED University of Engineering and Technology, Karachi, Pakistan</td></tr>
  <tr><td><b>Term</b></td><td>SE Batch 2025 · Fall Semester 2026</td></tr>
  <tr><td><b>Project type</b></td><td>Complex Engineering Activity — sequential circuit design and hardware implementation</td></tr>
</table>

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Core Functionality](#2-core-functionality)
3. [Moore FSM Architecture](#3-moore-fsm-architecture)
4. [State Assignment](#4-state-assignment)
5. [State Transition Table](#5-state-transition-table)
6. [State Diagram](#6-state-diagram)
7. [JK Flip-Flop Excitation Table](#7-jk-flip-flop-excitation-table)
8. [Boolean Logic and Final Equations](#8-boolean-logic-and-final-equations)
9. [Hardware Components](#9-hardware-components)
10. [Circuit Design and Implementation](#10-circuit-design-and-implementation)
11. [System Workflow](#11-system-workflow)
12. [Simulation and Verification](#12-simulation-and-verification)
13. [Hardware Testing and Results](#13-hardware-testing-and-results)
14. [Project Gallery](#14-project-gallery)
15. [Repository Structure](#15-repository-structure)
16. [Project Status](#16-project-status)
17. [Future Expansions](#17-future-expansions)
18. [Team Members](#18-team-members)
19. [Academic Acknowledgement](#19-academic-acknowledgement)
20. [Conclusion](#20-conclusion)

---

## 1. Project Overview

The circuit receives a **serial binary input** $x$ one bit per clock pulse and detects two sequences, **`101`** and **`110`**. The output $Y$ becomes $1$ when either sequence is detected and stays $0$ otherwise. Because the design is a **Moore machine**, the output depends on the present state rather than directly on the input.

**Objectives**

- Design a Moore FSM that detects both `101` and `110` on a single serial input.
- Support detection of overlapping occurrences of the sequences.
- Encode the six states with three state variables $Q_2, Q_1, Q_0$ using the assignment specified for the project.
- Derive and simplify the JK flip-flop input equations, treating the unused codes `110` and `111` as don't-cares.
- Build the circuit from 7473 JK flip-flops and basic logic gates, and verify it on a trainer board.

**Project snapshot**

| | |
|---|---|
| Machine type | Moore FSM |
| Detected patterns | `101`, `110` |
| States | 6 valid states, A–F |
| State variables | 3 ($Q_2, Q_1, Q_0$) |
| Memory elements | 7473 JK flip-flops, negative-edge triggered |
| Reset | Active-LOW asynchronous clear → state A |
| Clock | Continuous TTL clock available on the trainer board |
| Output indication | LED for $Y$; optional seven-segment display of the current state |

---

## 2. Core Functionality

| Feature | Description |
|---|---|
| Dual sequence detection | Detects both `101` and `110` |
| Moore architecture | Output $Y$ is a function of the present state only |
| Serial binary input | Accepts the input one bit at a time |
| Overlapping detection | Overlapping occurrences of the sequences are supported |
| Six-state FSM | Six valid states labelled A, B, C, D, E, F |
| Three-bit state encoding | State held in $Q_2, Q_1, Q_0$ |
| JK flip-flop implementation | 7473 JK flip-flops store the state |
| Negative-edge operation | State changes on the falling edge of the clock |
| Asynchronous reset | Active-LOW clear returns the FSM to state A |
| Binary detection output | $Y = 1$ for either sequence, otherwise $Y = 0$ |

**Optional feature — state display.** An additional seven-segment display shows the numerical value of the current FSM state. The state value is converted to BCD before display; the three-bit state encoding itself is not BCD. This makes the internal operation of the FSM easy to follow during testing.

---

## 3. Moore FSM Architecture

<p align="center">
  <img src="assets/fsm-architecture.png" alt="Moore FSM architecture: serial input, next-state logic, JK flip-flop state register, Moore output and state display" width="92%">
  <br><sub>Generated illustration of the architecture described in the report.</sub>
</p>

In a Moore machine the output is attached to the **state**, not to the transition. Each clock cycle:

1. The serial input $x$ and the present state $Q_2Q_1Q_0$ feed the combinational next-state logic, which produces $J_2, K_2, J_1, K_1, J_0, K_0$.
2. On the falling clock edge the three JK flip-flops load the next state.
3. The output $Y$ follows the new state: it is $1$ in states **E** and **F** and $0$ in states A, B, C and D.

**How the two patterns are recognised.** The paths below follow the state diagram and state table of the report.

| Sequence | Path through the FSM | Final state | $Y$ |
|---|---|---|---|
| `101` | A —1→ B —0→ C —1→ **F** | F (`100`) | 1 |
| `110` | A —1→ B —1→ D —0→ **E** | E (`101`) | 1 |

Reading the states as "what the last bits looked like" (an explanatory reading, not a statement from the report): B has just seen `1`, C has seen `10`, D has seen `11`, E has completed `110`, and F has completed `101`. The transitions out of E and F reuse the trailing bits, which is what allows overlapping detection — for example `10101` reaches F twice, and `1101` passes through E and then F.

---

## 4. State Assignment

Exact encodings from the report (Table 1). The unused codes `110` and `111` are treated as don't-care conditions.

| State | $Q_2$ | $Q_1$ | $Q_0$ | Decimal value | $Y$ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **A** | 0 | 0 | 0 | 0 | 0 |
| **B** | 0 | 0 | 1 | 1 | 0 |
| **C** | 0 | 1 | 1 | 3 | 0 |
| **D** | 0 | 1 | 0 | 2 | 0 |
| **E** | 1 | 0 | 1 | 5 | 1 |
| **F** | 1 | 0 | 0 | 4 | 1 |

---

## 5. State Transition Table

Next state for each present state and input, following the report's state table (Table 2) and state diagram (Figure 1).

| Present state | Encoding $Q_2Q_1Q_0$ | Next state, $x=0$ | Next state, $x=1$ | $Y$ |
|:---:|:---:|:---:|:---:|:---:|
| A | `000` | A (`000`) | B (`001`) | 0 |
| B | `001` | C (`011`) | D (`010`) | 0 |
| C | `011` | A (`000`) | F (`100`) | 0 |
| D | `010` | E (`101`) | D (`010`) | 0 |
| E | `101` | A (`000`) | F (`100`) | 1 |
| F | `100` | C (`011`) | D (`010`) | 1 |

---

## 6. State Diagram

<p align="center">
  <img src="assets/state-diagram.png" alt="State transition diagram of the Moore FSM with states A to F" width="92%">
</p>

The same machine as a Mermaid diagram (states show the output $Y$ and the encoding):

```mermaid
stateDiagram-v2
    direction LR
    [*] --> A : CLR low
    A : A / Y=0 / 000
    B : B / Y=0 / 001
    C : C / Y=0 / 011
    D : D / Y=0 / 010
    E : E / Y=1 / 101
    F : F / Y=1 / 100
    A --> A : 0
    A --> B : 1
    B --> C : 0
    B --> D : 1
    C --> A : 0
    C --> F : 1
    D --> E : 0
    D --> D : 1
    E --> A : 0
    E --> F : 1
    F --> C : 0
    F --> D : 1
    classDef out fill:#0E3A4A,stroke:#22D3EE,color:#ffffff
    class E,F out
```

> **Note on the source figure.** Figure 1 in the project report shows an additional arc from D to C labelled `0`, alongside the arc from D to E labelled `0`. The state table (Table 2) and Equations (1)–(6) give D —0→ E only, so this diagram follows the table and equations.

---

## 7. JK Flip-Flop Excitation Table

For a JK flip-flop, the required $J$ and $K$ inputs for each transition $Q \rightarrow Q^+$ are:

| $Q$ | $Q^+$ | $J$ | $K$ |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | X |
| 0 | 1 | 1 | X |
| 1 | 0 | X | 1 |
| 1 | 1 | X | 0 |

Applying this to every row of the state table gives the report's Table 2. X denotes a don't-care value; rows 6, 7, 14 and 15 are the unused codes `110` and `111`.

| S.No. | $x$ | $Q_2$ | $Q_1$ | $Q_0$ | $Q_2^+$ | $Q_1^+$ | $Q_0^+$ | $Y$ | $J_2$ | $K_2$ | $J_1$ | $K_1$ | $J_0$ | $K_0$ |
|:---:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | X | 0 | X | 0 | X |
| 1 | 0 | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 0 | X | 1 | X | X | 0 |
| 2 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | X | X | 1 | 1 | X |
| 3 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | X | X | 1 | X | 1 |
| 4 | 0 | 1 | 0 | 0 | 0 | 1 | 1 | 1 | X | 1 | 1 | X | 1 | X |
| 5 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 1 | X | 1 | 0 | X | X | 1 |
| 6 | 0 | 1 | 1 | 0 | X | X | X | X | X | X | X | X | X | X |
| 7 | 0 | 1 | 1 | 1 | X | X | X | X | X | X | X | X | X | X |
| 8 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | X | 0 | X | 1 | X |
| 9 | 1 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | X | 1 | X | X | 1 |
| 10 | 1 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | X | X | 0 | 0 | X |
| 11 | 1 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 1 | X | X | 1 | X | 1 |
| 12 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 1 | X | 1 | 1 | X | 0 | X |
| 13 | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 1 | X | 0 | 0 | X | X | 1 |
| 14 | 1 | 1 | 1 | 0 | X | X | X | X | X | X | X | X | X | X |
| 15 | 1 | 1 | 1 | 1 | X | X | X | X | X | X | X | X | X | X |

---

## 8. Boolean Logic and Final Equations

The report gives the simplified JK input equations below (Table 3). Notation: $'$ is NOT, $+$ is OR, adjacent variables are AND, and $\odot$ is XNOR.

$$
\begin{aligned}
J_2 &= Q_1\,(Q_0 \odot x) && (1)\\
K_2 &= x' + Q_0' && (2)\\
J_1 &= Q_0 Q_2' + Q_0' Q_2 && (3)\\
K_1 &= x' + Q_0 && (4)\\
J_0 &= x'(Q_1 + Q_2) + x\,Q_1' Q_2' && (5)\\
K_0 &= x + Q_1 + Q_2 && (6)
\end{aligned}
$$

**Simplification basis.** The don't-care entries (X) of Table 2 and the unused codes `110` and `111` are what allow the J and K expressions to simplify to the forms above. The project report documents the excitation table and the simplified results; it does not include the Karnaugh-map working, so the maps are not reproduced here.

**Consistency check.** While preparing this README, every specified (non-X) $J$/$K$ entry of Table 2 was checked against Equations (1)–(6), and the next states they produce match Table 2 for all twelve valid state/input combinations.

**Output.** The report does not list a separate output equation. Table 2 shows $Y = 1$ only in states E (`101`) and F (`100`), the two states with $Q_2 = 1$.

---

## 9. Hardware Components

IC types are as labelled in the report's simulation circuit (Figure 2).

| Component | Quantity | Role |
|---|:---:|---|
| 7473 dual JK flip-flop | 2 ICs | Store state variables $Q_2, Q_1, Q_0$; negative-edge triggered with active-LOW clear |
| 7404 hex inverter | 1 | Inversion |
| 7408 quad AND gate | 2 | AND terms of the JK equations |
| 7432 quad OR gate | 2 | OR terms of the JK equations |
| 7486 quad XOR gate | 1 | XOR-type logic |
| Input switch | — | Serial input $x$, applied externally |
| TTL clock | — | Continuous clock from the trainer board |
| LED | — | Indicates the output $Y$ |
| Seven-segment display (optional) | — | Shows the current state value, converted to BCD |
| Digital logic trainer | 1 | Breadboard, power, clock and display (an IDL-800A Digital Lab is visible in the photographs) |

<p align="center">
  <img src="assets/circuit-overview.png" alt="IC inventory of the circuit" width="92%">
  <br><sub>Generated illustration — IC inventory read from Figure 2 of the report; not a wiring diagram.</sub>
</p>

---

## 10. Circuit Design and Implementation

The sequential circuit is built from 7473 JK flip-flops that store $Q_2$, $Q_1$ and $Q_0$. Combinational gates implement the JK input equations of Section 8. The serial input $x$ is applied externally, the flip-flops are negative-edge triggered, and the active-LOW asynchronous clear resets the circuit to state A. The output $Y$ is indicated by an LED.

<p align="center">
  <img src="assets/circuit-diagram.jpg" alt="Simulation circuit diagram of the dual binary sequence detector" width="100%">
  <br><sub>Simulation circuit diagram of the Dual Binary Sequence Detector (Figure 2 of the project report).</sub>
</p>

The terminals labelled in the diagram are `clk`, `Q0`, `Q1`, `Q2` and `Y`. One 7473 carries the $J_0$/$J_1$ flip-flops and the second carries $J_2$.

---

## 11. System Workflow

<p align="center">
  <img src="assets/workflow.png" alt="Design workflow from specification to hardware test" width="100%">
</p>

**Operation on the trainer board**

1. Pull the active-LOW clear low to reset the FSM to state A, then release it.
2. Apply the serial input $x$ one bit at a time while the TTL clock runs.
3. The state changes on each falling clock edge.
4. Observe $Y$ on the LED and the current state value on the seven-segment display.

---

## 12. Simulation and Verification

The report documents the **simulation circuit** (Figure 2), built from the same ICs and equations used on the trainer board. Design consistency is supported by the report's three linked artefacts: the state diagram (Figure 1), the state and excitation table (Table 2), and the simplified equations (Table 3).

The report does not include simulation waveforms or logs, so none are shown here.

---

## 13. Hardware Testing and Results

The report shows the trainer board after each of the two target sequences.

| Test input | Expected final state (from Table 1 and Table 2) | Seven-segment display in the photograph |
|:---:|:---:|:---:|
| `101` | F (`100`, decimal 4), $Y = 1$ | 4 |
| `110` | E (`101`, decimal 5), $Y = 1$ | 5 |

The displayed values agree with the state assignment. Photographs are in the [gallery](#14-project-gallery).

---

## 14. Project Gallery

**Hardware photographs** (Figures 3 and 4 of the project report)

<table>
  <tr>
    <td align="center"><img src="assets/hardware/output-101.jpg" alt="Trainer board output after sequence 101" width="360"><br><sub>Trainer-board output for sequence <code>101</code></sub></td>
    <td align="center"><img src="assets/hardware/output-110.jpg" alt="Trainer board output after sequence 110" width="360"><br><sub>Trainer-board output for sequence <code>110</code></sub></td>
  </tr>
</table>

**Design figures**

| Figure | Source |
|---|---|
| [State diagram](assets/state-diagram.png) | Generated illustration of the report's state machine |
| [Architecture](assets/fsm-architecture.png) | Generated illustration |
| [Workflow](assets/workflow.png) | Generated illustration |
| [Circuit overview](assets/circuit-overview.png) | Generated illustration |
| [Simulation circuit](assets/circuit-diagram.jpg) | Report, Figure 2 |

> The generated illustrations are diagrams, not photographs of the physical build. Only the two images in `assets/hardware/` are real photographs.

---

## 15. Repository Structure

```text
Moore-FSM-Sequence-Detector/
├── assets/
│   ├── banner.png / banner.svg
│   ├── state-diagram.png / .svg
│   ├── fsm-architecture.png / .svg
│   ├── workflow.png / .svg
│   ├── circuit-overview.png / .svg
│   ├── circuit-diagram.jpg          # simulation circuit (report, Figure 2)
│   └── hardware/
│       ├── output-101.jpg           # trainer board, sequence 101
│       └── output-110.jpg           # trainer board, sequence 110
├── documentation/
│   └── project-report.docx
└── README.md
```

---

## 16. Project Status

| Stage | Status | Evidence |
|---|:---:|---|
| FSM design | Complete | State diagram (Figure 1), six Moore states |
| State assignment | Complete | Table 1 |
| State table and excitation table | Complete | Table 2 |
| Boolean simplification | Complete | Equations (1)–(6), Table 3 |
| Circuit design | Complete | Simulation circuit, Figure 2 |
| Hardware implementation | Complete | Trainer-board photographs, Figures 3–4 |
| Testing and verification | Complete for `101` and `110` | Figures 3–4 |
| Optional state display | Implemented | Seven-segment display visible in Figures 3–4 |
| Documentation | Complete | `documentation/project-report.docx` |

---

## 17. Future Expansions

Proposed in the report:

- **Reconfigurable FSM** — select different detection sequences through external inputs without rewiring.
- **FPGA-based implementation** — support larger state machines and more detection requirements.
- **Detection statistics** — counters recording how often each sequence is detected.
- **Adjustable clock control** — variable clock for slower, step-by-step observation of transitions.
- **Expanded state monitoring** — extend the seven-segment display system to more FSM states.

---

## 18. Team Members

| Name | Role |
|---|---|
| Ataifa Faisal | Member |
| Yazdaan Ali Mirza | Member |
| Abdur Rehman | Group Leader |

---

## 19. Academic Acknowledgement

This project was completed as a Complex Engineering Activity for **Digital Logic Design (CS-220)** in the Department of Computer and Information Systems Engineering, **NED University of Engineering and Technology**, Karachi, during the Fall 2026 semester (SE Batch 2025).

---

## 20. Conclusion

The project takes a two-pattern detection problem from specification to a working circuit: a six-state Moore FSM, a three-bit state assignment, JK excitation values with don't-cares for the unused codes, six simplified J/K equations, and a gate-level circuit built on a trainer board. The trainer-board results for `101` and `110` agree with the designed state assignment, and the report records clear directions for extension, from a reconfigurable detector to an FPGA version.
