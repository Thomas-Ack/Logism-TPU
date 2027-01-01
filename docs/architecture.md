# Architecture

This document describes the Logisim Evolution circuit in [`circuits/TPU.circ`](../circuits/TPU.circ), with `TPU_MAIN` as the top-level simulation. It is a fixed-size, weight-stationary matrix-multiplication prototype: it computes **C = A × B** for 4 × 4 matrices of signed 8-bit integers and stores signed 32-bit results. It is a simulation model, not an implementation of a commercial TPU.

[Back to README](../README.md) · [Timing and operation](timing.md) · [Testing](testing.md)

## Dataflow at a glance

```mermaid
flowchart TD
    In["Input loading pins"] --> IB["Four input RAM banks"]
    W["Weight loading pins"] --> PE["4 × 4 processing-element array"]
    IB --> PE
    PE --> OB["Four output RAM banks"]
    Control["Controller and schedulers"] --> IB
    Control --> PE
    Control --> OB
    OB --> Read["Manual address selection and probes"]
```

The arrows show the major data and control relationships, not every physical wire. The `Controller`, `Input_Scheduler`, and `Output_Scheduler` are separate subcircuits in `TPU_MAIN`. The `MXU_w_Buffers` circuit is a separate copy, not a live instance embedded in `TPU_MAIN`; edits to one do not automatically update the other.

<details>
<summary>View the separate MXU with buffers</summary>

![Separate manually controlled MXU with input and output buffers](images/MXU_w_Buffers.webp)

*The separate `MXU_w_Buffers` circuit uses manual control inputs. It is not the integrated `TPU_MAIN` instance.*

</details>

## Matrix mapping

Let the PE at array row `k` and column `j` be `Pkj`. Indices `i`, `j`, and `k` are zero-based and range from 0 to 3:

```text
C[i,j] = Σ A[i,k] × B[k,j]   for k = 0..3
```

- **Weights:** `B[k,j]` is loaded into the weight register of `Pkj` and remains there during computation. The `weight_row` and `weight_col` inputs select a PE; `weight_write` loads `weight_data` into that PE on a rising clock edge.
- **Activations:** input bank `k`, address `i`, stores `A[i,k]`. Each RAM feeds the first PE in its array row. Values enter from the left and are registered as they move to the right.
- **Partial sums:** the top PE in each column receives a 32-bit zero. Partial sums pass downward through registered PE outputs.
- **Results:** output bank `j`, address `i`, stores `C[i,j]`. The four output banks are selected for reading using their individual address pins.

For example, loading a matrix by input rows into successive banks would transpose the intended mapping. To enter `A`, load each bank with one **column**:

| Address / input row | Input bank 0 | Input bank 1 | Input bank 2 | Input bank 3 |
|---|---|---|---|---|
| `00` / 0 | `A[0,0]` | `A[0,1]` | `A[0,2]` | `A[0,3]` |
| `01` / 1 | `A[1,0]` | `A[1,1]` | `A[1,2]` | `A[1,3]` |
| `10` / 2 | `A[2,0]` | `A[2,1]` | `A[2,2]` | `A[2,3]` |
| `11` / 3 | `A[3,0]` | `A[3,1]` | `A[3,2]` | `A[3,3]` |

## Processing element

The 4 × 4 array contains **16 processing elements**. Each PE contains an 8-bit weight register, a signed 8 × 8 multiplier, a sign extension from 16 to 32 bits, a 32-bit adder, and registers for the forwarded activation, partial sum, and valid signal.

![Processing-element datapath and forwarding registers](images/processing_element.webp)

*Processing element: the weight register, multiplier, sign extension, adder, and forwarding registers.*

When enabled, the partial-sum datapath computes:

```text
next partial sum = incoming partial sum + (activation × stored weight)
```

The activation, sum, and valid outputs update on the rising clock edge. `valid_in` identifies whether the incoming partial sum represents a meaningful computation; it does not by itself stop the PE datapath from updating. Consequently, intermediate values visible when `valid_out` is low must not be interpreted as completed results. `compute_ena` controls whether the forwarding and sum registers advance.

The multiplier treats its 8-bit operands as two's-complement signed values (`0x80` = −128, `0xFF` = −1, `0x7F` = 127). Products are sign-extended before 32-bit addition. Output RAMs and probes display 32-bit bit patterns, commonly in hexadecimal; e.g., `0xFFFFFFFF` represents −1. For one four-term dot product, the specified signed 8-bit input range fits safely within a signed 32-bit sum.

<details>
<summary>View the arithmetic building blocks</summary>

**One-bit full adder**

![One-bit full adder built from logic gates](images/fadder_1bit.webp)

The full adder generates sum and carry bits from two inputs and a carry-in.

**32-bit adder**

![32-bit adder constructed from one-bit full-adder subcircuits](images/fadder_32bit.webp)

Thirty-two one-bit adders form the partial-sum addition path.

**Signed 8 × 8 multiplier**

![Signed eight-bit multiplier subcircuit](images/signed_multiplier.webp)

The multiplier subcircuit wraps Logisim's configured signed multiplier component and combines its 16-bit product.

</details>

## Input buffering and scheduling

Four independent **4-word × 8-bit** input RAMs store the activation tile. Each bank uses a 2-bit address and has a shared loading address input selected by `load_mode` or a bank-specific compute address from `Input_Scheduler`.

The input write condition for bank `k` is:

```text
input_write_enable[k] = load_mode AND input_write AND decoded_input_bank[k]
```

The memories are configured for synchronous rising-edge reads. The input scheduler supplies skewed addresses so row `k` receives the correct activation `k` cycles after row 0. A priming register prevents the array from advancing on the first read edge; a registered valid request and three top-row delay registers align the valid signals with the datapath.

With separate read/write data buses, the scheduler's active signal controls the input RAM output enables. While the scheduler is paused, the previously read values are held for the PEs. The data-bus separation does **not** imply independently addressed read and write ports.

<details>
<summary>View the input scheduler</summary>

![Input scheduler with its counter, valid registers, decoder, and address logic](images/Input_Scheduler.webp)

*The scheduler generates bank addresses and aligns the row-zero valid signal with the synchronous reads.*

</details>

## Output buffering and scheduling

Four independent **4-word × 32-bit** output RAMs store the results. Each is fed by the bottom PE of one array column. `Output_Scheduler` contains four 2-bit counters, each advanced by the same final write-enable signal used by its RAM. The counters write addresses `00`, `01`, `10`, and `11`, then remain at `11` until `reset_pipeline` clears them.

For output bank `j`:

```text
capture_allowed = output_capture_ena AND NOT output_read_mode
write_enable[j] = valid_out[j] AND capture_allowed AND compute_ena
                  AND NOT reset_pipeline AND NOT reset_weights
```

A 2-bit mux selects the counter address during computation (`output_read_mode = 0`) or the bank's manual `output_read_address` during readback (`output_read_mode = 1`). Each RAM has one shared address input for writing and reading. Output probes show the selected 32-bit data after a synchronous read edge.

<details>
<summary>View the output scheduler</summary>

![Output scheduler with four independently enabled address counters](images/Output_Scheduler.webp)

*Each output counter advances with its corresponding RAM's write-enable signal.*

</details>

## Controller and operating boundaries

The controller counts 12 enabled rising edges: one input-read priming edge and eleven compute/drain edges. It raises the `DONE` indicator after the final result is written and holds completion until `reset_pipeline` is asserted. `run_request` controls start/pause; selecting `output_read_mode` also pauses the active operation.

<details>
<summary>View the controller</summary>

![Controller counter, done detection, and run-control logic](images/Controller.webp)

*The controller counts enabled edges, detects completion, and gates run and capture control.*

</details>

The interface remains manual: the user loads weights and input RAMs, sets the modes, pulses reset/clock, and selects output addresses. The design does not interlock weight writes or safely abort an in-flight operation on `reset_weights`. **Do not reset or modify weights, or replace input data, during a run.** If that happens, stop, reload the intended data as necessary, pulse `reset_pipeline`, and start again. `reset_pipeline` clears pipeline/control state and address counters; it does not erase loaded weights or output RAM contents.

## Selection and address logic

The design also uses small decoders and a two-input address mux to select a memory bank or address source. These screenshots show their internal logic.

<details>
<summary>View the decoders and address mux</summary>

**2-to-4 decoder — input-bank selection**

![Two-to-four decoder and bank-select output](images/decoder_2_4.webp)

**4-to-16 decoder — PE selection and scheduler decoding**

![Four-to-sixteen decoder with grouped one-hot outputs](images/decoder_4_16.webp)

**2-to-1 mux — address-source selection**

![Two-input address multiplexer implemented with gates](images/mux_1_2.webp)

</details>

This prototype is fixed at one 4 × 4 tile. Larger matrices, tiling and accumulation across tiles, bias/activation/quantization stages, a host interface, and an FPGA implementation are outside the current circuit. No physical clock rate or FPGA resource usage is claimed from the Logisim simulation.
