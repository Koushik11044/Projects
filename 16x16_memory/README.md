# 256-Bit (16×16) CMOS SRAM IC (TSMC 0.18 µm)

Full-custom transistor-level schematic, physical layout, and LTspice verification of a **256-bit (16×16) synchronous 6T SRAM** in **TSMC 0.18 µm CMOS (`1.8 V`)**, designed in **Electric VLSI** and simulated in **LTspice**.

---

## Architecture

- **Memory Array:** `16 × 16` 6T SRAM bitcells (`L = 0.18 µm`, Pull-Down `0.72 µm`, Access `0.45 µm`, Pull-Up `0.36 µm` $\rightarrow$ `CR = 1.6`, `PR = 0.8`)
- **Serial Addressing:** 8-bit SIPO shift register (`ADDR_IN` streams `C0–C3` + `R0–R3` over 8 clock cycles)
- **Decoders:** Hierarchical `2:4` pre-decoders and `4:16` row/column decoders
- **Datapath & Periphery:** Bitline precharge, transmission-gate column mux, write driver, cross-coupled differential sense amplifier, synchronous control logic, and I/O pad/package model (`500 fF` off-chip loads)

---

## Key Results

| Metric | Measured Result | Notes |
| :--- | :--- | :--- |
| **Physical Verification** | **0 DRC Errors, 100% NCC (LVS) Match** | Verified across all cells in Electric VLSI |
| **Max Clock Frequency ($F_{\max}$)** | **500 MHz** (`Tclk = 2.0 ns`) | Full-swing write & read verification |
| **Read / Write Bit Time** (`100 MHz`) | **1.59 ns** Read / **1.56–1.65 ns** Write | `50% VDD` (`0.9 V`) crossing |
| **Average Power** (`100 MHz`) | **0.28 mW** Write / **1.06 mW** Read | Over active `10 ns` cycle (`1.8 V`) |
| **Noise Margins** | **595.7 mV** Hold / **284.0 mV** Read / **0.779 V** Write (`V_BL_flip`) | DC butterfly & bitline sweeps |
| **Read Disturb (`V_Q` max)** | **0.146 V** (full chip) / **0.219 V** (cell) | Well below cell trip point |
| **Sense Amp Sensitivity** | **≤ 100 mV** worst-case differential | Verified across both input polarities |

---

## Repository Contents

- `memory_16x16.jelib` — Complete Electric VLSI library (`{sch}`, `{lay}`, `{ic}`)
- `16x16_pkg.spi` / `16x16.spi` — Packaged & core full-chip SPICE decks
- `SRAM.spi`, `sense_amplifier.spi`, `4_16_HP.spi`, `8bit_SIPO.spi` — Block-level SPICE decks
- `tsmc018.lib` — TSMC 180nm BSIM3v3 SPICE models

---

## How to Run

1. **Schematic & Layout:** Open `memory_16x16.jelib` in **Electric VLSI** (`mocmos` technology, $\lambda = 0.09\,\mu\text{m}$).
2. **Simulation:** Open `16x16_pkg.spi` (or `16x16.spi`) in **LTspice** (with `tsmc018.lib` in the same directory) and run `.tran` to reproduce read/write waveforms and `.meas` logs (`Ctrl + L`).
