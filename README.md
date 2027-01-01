# Logism-TPU-Accelerator

**A 4 × 4 TPU-inspired matrix-multiplication accelerator built and simulated in Logisim Evolution.**

Logism-TPU explores how a matrix multiply can be organized as a weight-stationary systolic array. Sixteen processing elements perform signed multiply-accumulate operations while input buffers, output buffers, schedulers, and a controller coordinate data movement and completion. The project brings together digital logic, arithmetic, state, and cycle-by-cycle hardware design in an inspectable circuit.

Matrix multiplication is a core operation in neural networks: inference uses it to combine activations with learned weights. This project implements that **matrix-math building block**; it does not yet implement a complete neural network or a Google TPU.


![Full TPU_MAIN circuit in Logisim Evolution](docs/images/TPU-Subcircuit.webp)

*Full `TPU_MAIN` layout. Red output probes indicate an invalid read in the captured simulation state; the errors stem from undefined states when opening the circuit file, and are cleared after a reset or run of the simulation.* [View the full Logisim window](docs/images/Logism-TPU.webp).

## At a glance

| Feature | Implementation |
|---|---|
| Operation | `C = A × B`, with three 4 × 4 matrices |
| Compute array | 4 × 4 weight-stationary systolic array; 16 processing elements |
| Input and weight format | Signed 8-bit two's-complement integers (`−128` to `127`) |
| Product and partial sum | Signed 16-bit product, sign-extended into a 32-bit sum |
| Input storage | Four banks of four 8-bit values |
| Weight storage | One 8-bit register per processing element |
| Output storage | Four banks of four 32-bit values |
| Operation time | 12 enabled rising edges: one input-read priming edge and 11 compute/drain edges |
| Simulation | Logisim Evolution **4.1.0** |

## Architecture

```mermaid
flowchart LR
    A["Four input RAM banks"] --> MXU["4 × 4 systolic array"]
    W["16 PE weight registers"] --> MXU
    MXU --> C["Four output RAM banks"]
    CTRL["Controller and schedulers"] --> A
    CTRL --> MXU
    CTRL --> C
```

Each PE holds one weight and computes a registered partial sum. Activations enter from the left and advance across a row; partial sums and their valid signals advance downward. The input scheduler staggers reads so the right activation meets each partial sum. Four output counters select where valid results are stored, and the controller raises `DONE` after the final write.

The circuit combines custom logic and built-in Logisim components. For example, the 32-bit adder is assembled from one-bit full adders, while the signed multiplier, registers, and RAMs use Logisim arithmetic and memory components.

![Close-up of the 4 × 4 processing-element array](docs/images/MXU.png)

*The 16 processing elements and their horizontal activation and vertical partial-sum connections.*

See **[Architecture](docs/architecture.md)** for the PE, buffer layout, data mapping, and signal flow.

## Getting started

### Requirements

- Logisim Evolution **4.1.0**, the version used for this circuit and its validation.
- The circuit file: [`circuits/TPU.circ`](circuits/TPU.circ).

Open `circuits/TPU.circ` in Logisim Evolution and select **`TPU_MAIN`**. Use the Poke tool to change its input pins. Set `CLK = 0` before loading. `CLK` is a **manual input pin**: a clock pulse means setting it to `1`, then returning it to `0`. Reads and writes described below occur on rising edges. Allow the simulator to settle between changes.

The 8-bit data pins display binary by default. Enter the appropriate eight-bit pattern—for example, decimal `16` is `00010000`; decimal `−1` is `11111111`.

> The circuit file does not provide a host communication protocol or dedicated top-level result output pins. In the current interface, results are observed through the four 32-bit output-RAM probes in `TPU_MAIN`, and completion is shown by the `DONE` LED.

### Run a 4 × 4 operation

1. **Prepare weights.** With `run_request = 0`, use `reset_weights` to clear the PE weights if needed. For each weight, set `weight_row`, `weight_col`, and `weight_data`; assert `weight_write` for a rising clock edge, then deassert it.
2. **Load inputs.** Set `load_mode = 1`. For each input, set `input_bank`, `input_address`, and `input_data`, assert `input_write`, and apply a rising edge. Set `input_write = 0` and `load_mode = 0` when finished.
3. **Initialize the run.** Keep `run_request = 0`, `weight_write = 0`, `reset_weights = 0`, and `output_read_mode = 0`. Pulse `reset_pipeline`, then release it. This resets the computation pipeline and scheduling counters without erasing the loaded input RAMs or weights.
4. **Compute.** Set `run_request = 1` and apply **12 enabled rising edges**. The first primes the synchronous input RAMs; the other 11 advance and drain the array through the final output write. The `DONE` LED should turn on after the twelfth edge.
5. **Read results.** Set `run_request = 0` and `output_read_mode = 1`. Set the four `output_read_address` pins to the desired row address and apply a rising edge. The four RAM probes display that row's four 32-bit results. Repeat for the other addresses.

For a complete worked example, including matrix values and expected outputs, see **[Testing](docs/testing.md)**. The exact cycle schedule is in **[Timing and operation](docs/timing.md)**.

### Where matrix entries go

For `C[i,j] = Σ A[i,k] × B[k,j]`:

| Value | Location |
|---|---|
| `A[i,k]` | Input bank `k`, address `i` |
| `B[k,j]` | Weight register in PE `P[k,j]` |
| `C[i,j]` | Output buffer `j`, address `i` |

Each bank's 2-bit address selects one of four entries, `00` through `11`. For example, input bank `2` contains the four values from column `2` of `A`. The four output read addresses can select different rows independently.

## I/O reference

These are the **top-level input pins in `TPU_MAIN`**. One-bit control inputs use `1` for asserted and `0` for inactive. Keep data, addresses, and controls stable before a rising edge.

### Control and clock

| Pin | Width | Purpose and usage |
|---|---:|---|
| `CLK` | 1 | Manual shared clock. A `0 → 1` transition clocks the registers and synchronous memories; return it to `0` before the next rising edge. |
| `run_request` | 1 | `1` requests computation; `0` pauses it. The controller stops advancing after `DONE`. Keep it `0` while preparing a new run. |
| `reset_pipeline` | 1 | Clears the PE pipeline, valid state, scheduler counters, controller count, and `DONE`. It does not clear the loaded weights or RAM contents. Pulse it before a new run. |
| `reset_weights` | 1 | Clears the PE weight registers and affects part of the valid pipeline. Use it while stopped; it does **not** restart an interrupted operation. |
| `load_mode` | 1 | `1` selects the shared input-load address and enables the input-write path; `0` selects the input scheduler's compute addresses. Use `0` for a run. |
| `output_read_mode` | 1 | `1` selects manual output-read addresses, disables output writes, and pauses scheduling; `0` selects automatic result-write addresses. |

### Input matrix loading

| Pin | Width | Purpose and usage |
|---|---:|---|
| `input_bank` | 2 | Selects input bank `0`–`3`, corresponding to column `k` of `A`. |
| `input_address` | 2 | Selects address `0`–`3`, corresponding to row `i` of `A`. |
| `input_data` | 8 | Value written to the selected bank and address as an 8-bit two's-complement pattern. |
| `input_write` | 1 | With `load_mode = 1`, writes the selected `input_data` on a rising edge. Set to `0` after loading. |

### Weight loading

| Pin | Width | Purpose and usage |
|---|---:|---|
| `weight_row` | 2 | Selects PE row `k` in the weight-stationary array. |
| `weight_col` | 2 | Selects PE column `j`. |
| `weight_data` | 8 | Signed 8-bit two's-complement weight to load into PE `P[k,j]`. |
| `weight_write` | 1 | Loads the selected PE's weight on a rising edge. Set to `0` after loading. This input is not automatically blocked during computation. |

### Output readback

| Pin or indicator | Width | Purpose and usage |
|---|---:|---|
| `output_read_address0`–`output_read_address3` | 2 each | In read mode, independently select an address in the corresponding output bank. Clock once after selecting an address to update the synchronous output. |
| Output RAM probes | 32 each | Display the selected values from output buffers `0`–`3`; interpret the bit patterns as signed 32-bit two's-complement results. These are visual probes, not exported data ports. |
| `DONE` LED | 1 | Lights after the final output write. Remains asserted until `reset_pipeline`. |

A 1-bit Logisim Clock component can provide the same clock signal if it is used as the **only driver** of `CLK`—for example, by driving `TPU_MAIN` as a subcircuit, or by replacing the manual clock input in a separate circuit copy. Do not connect it directly to the output of the existing manual input pin. The schedules still count rising edges.

For negative input or weight values, enter the corresponding 8-bit pattern: for example, `−1 = 0xFF` and `−128 = 0x80`. A negative 32-bit output can likewise be displayed in hexadecimal; `−1` is `0xFFFFFFFF`.

### Operating boundaries

- Hold inputs and weights unchanged during an operation. `weight_write` and `reset_weights` are not protected against being asserted mid-run. A weight reset during a run can corrupt the result while `DONE` still asserts. Stop, reload as needed, pulse `reset_pipeline`, and start again.
- `run_request = 0` pauses scheduling; `output_read_mode = 1` also pauses it and allows synchronous output reads. Changing input or weight data while paused can invalidate the in-flight operation.
- `reset_pipeline` leaves output RAM contents intact. After a reset or an incomplete run, a location may contain an older result; use completed-run status before treating it as new.
- Set `run_request = 0` before resetting for a new operation. If it is still high when reset is released, a new run can begin immediately.
- The prototype processes one fixed 4 × 4 matrix pair per operation. Larger matrices, tiling, activation functions, and requantization are not implemented.

## Validation

The circuit was checked in Logisim Evolution 4.1.0 against software matrix multiplication. Sampled checks include an identity case, mixed-sign non-identity cases, and **12 seeded random signed matrix pairs** covering 192 output comparisons. The review also exercised pause/resume, synchronous readback, repeated runs, controller completion, and the weight-reset limitation described above.

These checks provide evidence for the simulated implementation; they are not exhaustive verification or FPGA performance measurements. The standalone harness used in the review is not included in this repository package. See **[Testing and validation](docs/testing.md)** for the worked cases and a repeatable manual test.

## Documentation

- **[Architecture](docs/architecture.md)** — processing elements, dataflow, buffers, and matrix mapping.
- **[Timing and operation](docs/timing.md)** — priming, systolic scheduling, valid signals, output writes, and control behavior.
- **[Testing and validation](docs/testing.md)** — tests performed, reference matrices, and a manual reproduction procedure.

## Repository contents

- `README.md` — project overview and I/O reference.
- `circuits/TPU.circ` — reviewed Logisim circuit.
- `docs/architecture.md` — architecture and data mapping.
- `docs/timing.md` — cycle schedule and operating sequence.
- `docs/testing.md` — test evidence and reproduction steps.

The `circuits/TPU.circ` file in this package is a copy of the reviewed Logisim circuit. The supplied circuit screenshots are in `docs/images/`.

## Next steps

- Expand verification with additional matrices and control-sequence tests.
- Add controller interlocks or abort handling for weight changes during an operation.
- Explore activation, requantization, and tiling for larger workloads.
- Translate the architecture to SystemVerilog and validate it on an FPGA.
- Integrate the accelerator into a neural-network digit-recognition system.
