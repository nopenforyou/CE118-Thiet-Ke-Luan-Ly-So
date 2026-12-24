# CE118 — Digital Logic Design (Quartus II Schematic Portfolio)

Pure gate-level and hierarchical schematic designs built in **Altera Quartus II 13.0.1 SP1** targeting **Cyclone II (`EP2C35F672C6`)** for the **CE118 — Thiết Kế Luận Lý Số** course at UIT (VNU-HCM).

> **Design discipline:** Zero Verilog HDL and zero MegaFunctions (`lpm_*`). Every sequential system follows a strict **Controller – Datapath** decomposition, where every FSM controller is split into three explicit blocks: `next_state_logic`, `state_register`, and `output_logic`.

---

## Highlights: SRA Hardware Architecture Exploration (`Buoi8` → `Buoi10`)

The centerpiece of this repository implements the **Square-Root Approximation (SRA)** algorithm for two signed 8-bit integers `In1 (a)` and `In2 (b)`:

$$\text{Out} = \max\!\left(x,\; x - (x \gg 3) + (y \gg 1)\right), \quad x = \max(|a|, |b|),\; y = \min(|a|, |b|)$$

Across three consecutive labs, the same algorithm is systematically refactored through **register allocation**, **hardware sharing**, and **pipelining** to quantify area–speed–throughput trade-offs on Cyclone II using real compilation metrics and timing-simulation sweeps.

### 1. Register Allocation (`Buoi8`)

Comparing two register-binding strategies with 8 dedicated functional units (`ABS_a`, `ABS_b`, `MIN`, `MAX`, `Adder`, `Sub`, `SHR1`, `SHR3`) and 3 registers (`R1`, `R2`, `R3`):

| Architecture | Total LE | Flip-Flops | TimeQuest Fmax (Slow Model) | Timing Sim Min Period (ns) | Timing Sim Freq (MHz) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| [`SRA_Graph_Partitioning`](Buoi8/SRA_Graph_Partitioning) | **112** | **26** | **221.78 MHz** | 12 | 83.33 |
| [`SRA_Left_Edge`](Buoi8/SRA_Left_Edge) | 120 | 27 | 208.77 MHz | 12 | 83.33 |

![SRA Graph-Partitioning Datapath](assets/sra_gp_datapath.png)

### 2. Hardware Sharing (`Buoi9`)

Consolidating the 8 functional units into two multi-function units (`AU1`: ABS/MIN/ADD/SUB, `AU2`: ABS/MAX) plus shifters, comparing three sharing topologies:

| Architecture | Total LE | Flip-Flops | TimeQuest Fmax (Slow Model) | Timing Sim Min Period (ns) | Timing Sim Freq (MHz) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| [`Bai9_1 – Prioritized Partitioning`](Buoi9/Bai9_1_Prioritized_Partitioning) | **98** | 26 | 144.36 MHz | **9** | **111.11** |
| [`Bai9_2 – Connection Merging`](Buoi9/Bai9_2_Connection_Merging) | 141 | 26 | 130.75 MHz | 10 | 100.00 |
| [`Bai9_3 – Register Merging`](Buoi9/Bai9_3_Register_Merging) | 124 | 26 | **144.53 MHz** | 10 | 100.00 |

![Bai9_1 Prioritized Partitioning Datapath](assets/sra_b91_datapath.png)

### 3. Pipelining & Throughput (`Buoi10`)

Verified on four back-to-back signed input pairs `(3, 4)`, `(-40, 30)`, `(-128, 0)`, `(100, 100)` yielding expected outputs `5, 50, 128, 138`:

| Architecture | Total LE | Flip-Flops | TimeQuest Fmax (Slow Model) | Timing Sim Min Period (ns) | Timing Sim Freq (MHz) | Initiation Interval (Throughput) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| [`Functional Unit Pipeline`](Buoi10/functional_unit_pipeline) | **103** | 55 | 185.74 MHz | 10 (internal 9) | 100.00 (internal 111.11) | 14 cycles / result |
| [`Datapath Pipeline`](Buoi10/datapath_pipeline) | 121 | **44** | 132.91 MHz | **9** | **111.11** | **5 cycles / result** |
| [`Mix Pipeline`](Buoi10/mix_pipeline) | 130 | 97 | **193.24 MHz** | 10 | 100.00 | 7 cycles / result |

> **TimeQuest `Fmax` vs. Timing Simulation:** TimeQuest (`output_files/main.sta.rpt`, Cyclone II Slow Model) measures internal **register-to-register** critical path frequency, whereas Timing Simulation includes full pad/I/O (`t_co` + `t_su`) delays under worst-case external stimulus. Full raw and restricted `Fmax` results for all 21 projects are available in [`benchmarks/timequest_fmax.csv`](benchmarks/timequest_fmax.csv).

![Datapath Pipeline Schematic](assets/sra_b10_dp_pipeline.png)

![Datapath Pipeline 9ns Timing Simulation](assets/sra_b10_dp_timing9ns.png)

### Key Engineering Trade-offs & Observations

- **Hybrid Moore/Mealy control (`Buoi8`):** States `s1..s7` drive pure Moore outputs, while idle state `s0` adds a Mealy branch gated by `Start` inside `output_logic` to latch `In1` and `In2` immediately without an extra cycle of latency.
- **26 vs. 27 Flip-Flops (`Buoi8` & `Buoi9`):** Three 8-bit registers plus a 3-bit FSM state register theoretically require 27 FFs. Because the MSB of `R3` after the right shift `y >> 1` is always `0`, Quartus II optimizes away 1 FF in designs where `R3` holds the shifted value.
- **Combinational hazard on `Done` (`Buoi9` & `Buoi10`):** Multi-bit state transitions in the combinational `output_logic` produce narrow glitches on `Done` (visible at `120ns` and `360ns` in `Bai9_1` timing simulation). Registering the `Done` output eliminates this hazard in downstream synchronous consumers.
- **Internal `Fmax` vs. I/O-bound throughput (`Mix Pipeline` vs. `Datapath Pipeline`):** `Mix Pipeline` achieves the **highest internal TimeQuest `Fmax` (`193.24 MHz`)** because it inserts the most pipeline registers (97 FFs), shortening internal reg-to-reg logic depth. However, extra routing congestion and multi-stage handshaking push its passing I/O timing simulation period to `10ns` with a 7-cycle result interval. **`Datapath Pipeline`** therefore wins in end-to-end execution: **9ns (`111.11 MHz`)** and **1 result every 5 cycles** (2.8× higher throughput than Functional Unit Pipeline).

---

## Foundational Sequential & Memory Modules (`Buoi2` – `Buoi6`)

### FSM State Encoding Comparison (`Buoi2`)

| Method | Encoding (`s0 / s1 / s2`) | LE | Flip-Flops | Gate Cost (Slide Metric) |
| :--- | :---: | :---: | :---: | :---: |
| [`Encoding A (Minimum-bit-change)`](Buoi2/Encoding_A) | `00 / 01 / 10` | 3 | 2 | 66 |
| [`Encoding B (Prioritized adjacency)`](Buoi2/Encoding_B) | `01 / 00 / 10` | **3** | **2** | **64** |
| [`Encoding C (One-hot)`](Buoi2/Encoding_C) | `001 / 010 / 100` | 4 | 3 | 82 |

### Midterm Resource Summary (`Buoi2` – `Buoi6`)

Compiled on Cyclone II (`EP2C35F672C6`) using pure standard Quartus II primitives:

| Module | Total LE | Comb. Functions | Flip-Flops (Reg) | Pins | Restricted Fmax (TimeQuest) | Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `Buoi2` – Encoding A | 3 | 3 | 2 | 7 | 420.17 MHz | 3-block FSM |
| `Buoi2` – Encoding B | 3 | 3 | 2 | 7 | 420.17 MHz | Selected (lowest gate cost) |
| `Buoi2` – Encoding C | 4 | 4 | 3 | 8 | 420.17 MHz | One-hot encoding |
| `Buoi3` – 6.18 (D-FF) | 1 | 1 | 1 | 4 | 420.17 MHz | Parity toggle recognizer (`~5.8ns`) |
| `Buoi3` – 6.18 (JK-FF) | 1 | 1 | 1 | 4 | 420.17 MHz | Parity toggle recognizer (`~6ns`) |
| `Buoi3` – 6.18 (T-FF, `T=X`) | 1 | 1 | 1 | 4 | 420.17 MHz | Parity toggle recognizer (`~5.8ns`) |
| `Buoi3` – 6.19 (≥ 3 ones) | 3 | 3 | 2 | 4 | 420.17 MHz | Sequence recognizer (`~8ns`) |
| `Buoi4` – BCD Up/Down | 9 | 9 | 4 | 8 | 420.17 MHz | `control` + `datapath` (`~7ns`) |
| `Buoi5` – RAM 32×8 | 501 | 501 | 0 | 15 | N/A (`dlatch`) | 256 `dlatch` cells, bidirectional `IO[7..0]` |
| `Buoi5` – Push-down Stack 32×8 | 529 | 529 | 9 | 14 | 420.17 MHz | `Push_Pop`, `Enable`, `Empty/Full`, `IO[7..0]` |
| `Buoi5` – FIFO Queue 32×8 | 577 | 577 | 12 | 14 | 389.11 MHz | Circular buffer (`counter_6bit_rst` ×2) |
| `Buoi6` – Sum 1 to 8 | 21 | 21 | 11 | 10 | 420.17 MHz | 13 theoretical FFs optimized to 11 |
| `Buoi6` – Bit-1 Counter (8-bit) | 31 | 31 | 15 | 16 | 420.17 MHz | `SRwPL_8bit` + `Counter_4bit` + `Tri_4bit` |

> **Cyclone II `Restricted Fmax` cap & raw `Fmax`:** On `EP2C35F672C6`, minimum pulse-width constraints cap TimeQuest's `Restricted Fmax` at `420.17 MHz` for small designs (raw reg-to-reg values reach `1610.31 MHz` — see [`benchmarks/timequest_fmax.csv`](benchmarks/timequest_fmax.csv)).

> **Why RAM 32×8 reports 0 Flip-Flops:** Memory cells use level-sensitive `dlatch` elements with tri-state output buffers sharing the bidirectional `IO[7..0]` bus, so Quartus II accounts all 256 storage cells under combinational functions (`501 LE, 0 FF`).

![FIFO Queue 32x8 Datapath](assets/fifo_datapath.png)

![BCD Up/Down Counter 7ns Timing Simulation](assets/bcd_timing7ns.png)

---

## Repository Map

| Folder | Contents |
| :--- | :--- |
| [`Buoi2/`](Buoi2) | 3-state FSM designed and verified with `Encoding_A`, `Encoding_B`, and `Encoding_C` |
| [`Buoi3/`](Buoi3) | Sequential synthesis: Exercise `6.18` (D-FF / JK-FF / T-FF) and `6.19` (≥ 3 ones detector) |
| [`Buoi4/`](Buoi4) | Hierarchical 4-bit BCD Up/Down counter (`control`, `datapath`, `FAS_4bit`, `is_A_equal_to_B`) |
| [`Buoi5/`](Buoi5) | Pure-gate `ram_32_8`, Push-down Stack 32×8 (LIFO), and Circular FIFO Queue 32×8 |
| [`Buoi6/`](Buoi6) | Controller–Datapath exercises: Sum `1..8` and 8-bit `1`-bit counter |
| [`Buoi8/`](Buoi8) | SRA register allocation: `SRA_Graph_Partitioning` & `SRA_Left_Edge` |
| [`Buoi9/`](Buoi9) | SRA hardware sharing: `Prioritized_Partitioning`, `Connection_Merging`, `Register_Merging` |
| [`Buoi10/`](Buoi10) | SRA pipelining: `functional_unit_pipeline`, `datapath_pipeline`, `mix_pipeline` |

---

## How to Open & Simulate

1. Open the target subfolder's `main.qpf` in **Quartus II 13.0.1 SP1**.
2. Inspect the schematic hierarchy starting from `main.bdf` (`controller.bdf` / `datapath.bdf`).
3. To reproduce **functional** waveforms:
   ```text
   Processing → Start → Start Analysis & Synthesis
   quartus_map main --generate_functional_sim_netlist
   quartus_sim main --mode=functional --vector_source=Functional_20ns.vwf
   ```
4. To reproduce **timing** waveforms (always run the Fitter after any functional netlist generation so delay annotations are restored):
   ```text
   Processing → Start Compilation (or: quartus_fit main)
   quartus_sim main --mode=timing --vector_source=Timing_*.vwf
   ```

---

## Author

Built as part of **CE118 — Digital Logic Design**, University of Information Technology (UIT, VNU-HCM).
Next planned projects: Verilog pipelined **MIPS**, **LeNet-5** FPGA accelerator, and hardware-architecture research.
