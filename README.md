# RISC-V Toolchain & Web Simulator

An assembler, disassembler, interactive debugger and microarchitecture simulator for RISC-V, written in C++17 with no third-party dependencies. The same C++ core compiles to WebAssembly and drives a browser-based simulator.

**At a glance:** 138 automated checks (assembler, disassembler, simulator, instruction semantics, cache and pipeline-hazard tests) run in CI on every push; one C++17 engine serves the command-line debugger and the WebAssembly build behind the live demo.

**[Try the simulator in your browser](https://rmuk655.github.io/RISC-V-Toolchain-Web-Simulator/)**: the C++ engine compiled to WebAssembly, no install needed. It is rebuilt and redeployed from `main` by GitHub Actions, and a Node smoke test runs a program through the same bindings on every build.

## Screenshots

The browser simulator after running a program that computes 10! with `mul` and round-trips the result through memory (`x11` and `x13` hold `0x00375F00` = 3,628,800):

![Web simulator: assembly, machine code, registers and execution trace](docs/images/web-simulator.png)

Real output from the simulator (`examples/loop.s` doubles a register five times):

![Interactive debugger: load, set a breakpoint, run, inspect registers, step](docs/images/debugger-session.svg)

| Cache simulation | Pipeline hazard analysis |
|---|---|
| ![Cache hit and miss statistics](docs/images/cache-simulation.svg) | ![Static pipeline hazard analysis](docs/images/pipeline-hazards.svg) |

## Architecture

```mermaid
flowchart LR
  S["assembly .s"] --> P[Parser + LabelSet] --> A[Assembler] --> B["machine code .b"]
  B --> D[Disassembler] --> S
  S --> SIM[Simulator]
  B --> SIM
  SIM --> MEM[Memory]
  SIM --> C[Cache model]
  SIM --> H[Hazard detector]
  SIM --> DBG[Interactive debugger]
  SIM --> W["WebAssembly bindings"] --> UI["Browser UI"]
  C --> V["Streamlit cache visualizer"]
```

## What it does

| Component | Description |
|---|---|
| **Assembler** | Assembly text to machine code. R, I, S, B, U and J formats, labels, and the RV64IM mode (`-mode RV64IM`). |
| **Disassembler** | Machine code back to assembly. A full assemble, disassemble cycle returns the original instruction. |
| **Simulator** | Executes a loaded program with registers and byte-addressable memory. |
| **Interactive debugger** | `step`, `run`, up to 5 breakpoints, register and memory dumps, call-stack view (shadow call stack). |
| **Cache simulator** | Configurable size, block size, associativity, FIFO/LRU/RANDOM replacement and write-back/write-through. Per-access hit/miss log and statistics. |
| **Pipeline hazard detector** | Data (RAW/WAR/WAW), control and structural hazards, stall counts, with forwarding on or off. |
| **Web simulator** | The same engine compiled with Emscripten, with an HTML/JS front end. |
| **Cache visualizer** | A Streamlit app comparing hit rates across cache configurations. |

## Setup

Ubuntu/WSL (needs sudo for apt): `bash setup.sh` installs build tools, make, nodejs and Python, creates `.venv`, installs `requirements.txt` (visualizer only) and runs `make build`. The web build (`make websim`) needs Emscripten; `setup.sh` installs it from the official emsdk repo (https://github.com/emscripten-core/emsdk) into `./emsdk`. Then `source emsdk/emsdk_env.sh && make websim`. Run the tests with `make test`. The suite runs 138 checks: 10 unit, 4 integration, 24 assembler, 24 disassembler, 24 simulator, 21 semantics, 14 cache and 17 pipeline-hazard tests. All pass, and CI runs them on every push.

## Quick start

Requires `g++` with C++17 and `make`.

```bash
git clone https://github.com/Rmuk655/RISC-V-Toolchain-Web-Simulator.git
cd RISC-V-Toolchain-Web-Simulator

make build          # builds riscv_sim.exe
make assemble       # assembles Test/complexMul.s
make deassemble     # disassembles Test/complexMul.b
make simulate       # starts the interactive simulator
```

Direct usage:

```text
./riscv_sim.exe -mode RV64IM -a <file.s>     assemble to machine code
./riscv_sim.exe -mode RV64IM -d <file.b>     disassemble
./riscv_sim.exe -mode RV64IM -s              interactive simulator
./riscv_sim.exe -mode RV64IM -t              run all tests
```

On Windows use `mingw32-make` in place of `make`.

## Interactive simulator commands

| Command | Effect |
|---|---|
| `load <file>` | Load an assembly file (resets memory and registers) |
| `show-code` | Show loaded instructions with line numbers |
| `run` / `step` | Run to completion or breakpoint / execute one instruction |
| `regs` | Print all registers in hex |
| `mem <addr> <count>` | Print `<count>` memory values from `<addr>` |
| `show-stack` | Print the call stack |
| `break <line>` / `del break <line>` | Set / remove a breakpoint |
| `cache_sim enable <config>` | Enable cache simulation with a config file |
| `cache_sim disable \| status \| invalidate \| stats \| caches` | Control and inspect the cache |
| `cache_sim dump <file>` | Dump valid cache entries |
| `pipeline enable \| disable \| status` | Control pipeline simulation |
| `pipeline analyze \| hazards \| stalls` | Static analysis, detected hazards, stall statistics |
| `pipeline forwarding <enable\|disable>` | Toggle data forwarding |
| `pipeline dump <file>` / `pipeline clear` | Export analysis / reset |
| `help` / `exit` | Help / quit |

## Cache simulation

A cache configuration file has five lines:

```text
SIZE_OF_CACHE        (number)
BLOCK_SIZE           (number)
ASSOCIATIVITY        (number)
REPLACEMENT_POLICY   (FIFO | LRU | RANDOM)
WRITEBACK_POLICY     (WB | WT)
```

With simulation enabled, a `<program>.log` file records every access:

```text
R: Address: 0x1000000, Set: 0x0, Tag: 0x8000, Clean, Miss, Replacing block in set using INVALID_BLOCK
W: Address: 0x1000000, Set: 0x0, Tag: 0x8000, Dirty, Hit, WB
```

Run several configurations, then compare them with the visualizer:

```bash
pip install -r requirements.txt    # streamlit, pandas, matplotlib (visualizer only)
streamlit run CachesimulatorGUI.py
```

It reports the average hit rate per configuration and can filter by write policy.

## Web simulator

```bash
make websim         # needs the Emscripten toolchain (em++); produces riscv_web.js + riscv_web.wasm
make serve          # serves http://localhost:8000/index.html
```

## Tests

```bash
make test
```

The suite covers:

1. Unit tests and an assemble, disassemble round trip on standard instructions.
2. The assembler on every `.s` file under `Test/`, compared with `.expect` files.
3. The disassembler on `.b` files.
4. The interactive simulator on `.s` programs (24 programs).
5. The cache simulator (14 configurations) and pipeline hazard detection (17 cases).

The suite is platform independent: path separators in the expected output are normalized, and `RANDOM` cache replacement uses a built-in seeded generator, so results are reproducible on Windows, Linux and macOS.

## Reproduce the results

Linux, WSL or macOS with `g++` (C++17) and `make`. From a fresh clone:

```bash
git clone https://github.com/Rmuk655/RISC-V-Toolchain-Web-Simulator.git && cd RISC-V-Toolchain-Web-Simulator
make build
make test > run-tests.txt 2>&1; echo "exit $?"
grep -E "Summary|run: [0-9]+" run-tests.txt
```

`make test` runs `./riscv_sim.exe -mode RV64IM -t` (`TestRunner::runAllTests`) and exits non-zero if any group fails. The cache tests write `test.log` in the working directory, so keep the captured output under a different name.

| Number | Where it comes from | Output line | Committed evidence |
|---|---|---|---|
| 10 unit | `TestRunner::unitTests` | `Unit Test Summary: 10/10 passed.` | `TestRunner.cpp` |
| 4 integration | `TestRunner::integrationTests` | `Integration Test Summary: 4/4 passed.` | `TestRunner.cpp` |
| 24 assembler, 24 disassembler, 24 simulator | every program under `Test/` | `Assembler / Deassembler / Simulator Tests run: 24, passed: 24` | `.s`, `.b` and `.expect` files under `Test/` |
| 21 semantics (18 RV64IM + 3 RV32IM) | `Test/Semantics`, `Test/Semantics32` | `Semantics tests run: 18, passed: 18` and `3, passed: 3` | expected register values next to each program |
| 14 cache | `Test/CacheSimulator/*` | `Cache tests run: 14, passed: 14` | config and expected log per case |
| 17 pipeline hazard | `Test/PipelineHazards/*` | `Hazard tests run: 17, passed: 17` | expected hazard report per case |
| 138 in total, on every push | `.github/workflows/ci.yml` runs `make build` and `make test` on `ubuntu-latest` | | Actions tab of the repository |

## Repository layout

| Path | Contents |
|---|---|
| `Assembler.*`, `DeAssembler.*`, `Parser.*`, `LabelSet.*` | Assembly parsing, encoding and decoding |
| `Instruction*.*` , `BitUtils.h` | Instruction set definition and bit helpers |
| `Simulator.*`, `InteractiveSimulator.*`, `Memory.*`, `BreakPointInfo.*`, `ShadowCallStack.*`, `CallFrame.h` | Execution engine, debugger, memory |
| `Cache*.*`, `AddressDecoder.h`, `CachesimulatorGUI.py` | Cache model and visualizer |
| `HazardDetector.*`, `PipelineSimulator.h` | Pipeline hazard analysis |
| `Wasm_bindings.cpp`, `index.html`, `scriptNew.js`, `stylesNew.css`, `serve_wasm.py` | WebAssembly bindings and the browser front end deployed to GitHub Pages |
| `TestRunner.*`, `Test/` | Test harness, inputs and expected outputs |
| `tests/wasm_smoke.mjs` | Node smoke test of the WebAssembly bindings, run by the Pages workflow |
| `Makefile` | `build`, `test`, `assemble`, `deassemble`, `simulate`, `websim`, `serve`, `clean` |

## Supported instructions

R-type: `add sub and or xor sll srl sra`. I-type: `addi andi ori xori slli srli srai` plus loads (`lb lh lw lbu lhu`). S-type: `sb sh sw`. B-type: `beq bne blt bge bltu bgeu`. U/J-type: `lui jal jalr`. Labels are supported, and RV64IM mode adds the M extension (see `Test/ExtensionTests.s` and `Test/Mul64Extn.s`).

## Known limitations and future work

- `ecall`/`ebreak`, pseudo-instructions and assembler directives (`.section`, `.global`, `.data`, `.text`) are not fully supported yet.
- Stack and recursion management is manual: the program lays out its own memory and stack.
- Syntax-error reporting is basic.
- Web UI: breakpoints, memory and cache panels, side-by-side assembly and machine code, inline editing and a hex/decimal register toggle are planned.
- In the interactive simulator, the line number shown with labels is the last executed line.
