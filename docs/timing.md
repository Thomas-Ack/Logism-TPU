# Timing and operation

This guide describes the manual operating sequence and the rising-edge timing of the `TPU_MAIN` circuit in [`circuits/TPU.circ`](../circuits/TPU.circ). Inputs and weights are manually loaded; the controller schedules one fixed 4 × 4 matrix multiplication and stops when the final output has been stored.

[Back to README](../README.md) · [Architecture](architecture.md) · [Testing](testing.md)

## Before starting

- Set up Logisim Evolution 4.1.0 and open `TPU_MAIN`.
- `CLK` in this circuit is a **manual input pin**. Start with `CLK = 0`. A rising edge is the transition from `0` to `1`; return it to `0` before the next rising edge. Change data, addresses, and control inputs while the clock is low.
- The 8-bit data pins display binary by default. Enter decimal values as eight-bit patterns, such as decimal `16` as `00010000`.
- A run assumes four rows in each input bank and 16 weights have been loaded. Runtime RAM and register contents are volatile; load the required data rather than assuming it was saved with the circuit.
- When inspecting raw hexadecimal values, remember that the inputs/weights are signed 8-bit two's-complement values and outputs are signed 32-bit two's-complement values.

## Manual operating sequence

### 1. Load the weights

1. Set `run_request = 0` and `weight_write = 0`.
2. If desired, assert `reset_weights` to clear the PE weight registers, then deassert it. This is not a replacement for `reset_pipeline`.
3. Select the target PE using `weight_row` and `weight_col`; place its 8-bit two's-complement value on `weight_data`.
4. Set `weight_write = 1`, give `CLK` a rising edge, and return `CLK` to `0`.
5. Repeat for the remaining PEs. Deassert `weight_write` when finished.

`weight_write` selects a PE through the weight decoder; it is not automatically blocked during a computation. Keep it low during a run.

### 2. Load the input tile

1. Keep `run_request = 0` and set `load_mode = 1`.
2. Set `input_bank` to the bank number `k`, `input_address` to the input row `i`, and `input_data` to `A[i,k]`.
3. Set `input_write = 1`, give `CLK` a rising edge, and return it to `0`.
4. Repeat for all 16 input values. Then set `input_write = 0` and `load_mode = 0`.

The four banks store the columns of A: for example, bank 0 holds `A[0,0]`, `A[1,0]`, `A[2,0]`, `A[3,0]` at addresses `00`–`11`. The input RAM output enables are controlled by the scheduler; a held or error output during loading is not a substitute for checking the loaded RAM cells and the next scheduled read.

### 3. Reset the pipeline and compute

1. With `CLK = 0`, set `run_request = 0`, `output_read_mode = 0`, `load_mode = 0`, `input_write = 0`, `weight_write = 0`, and `reset_weights = 0`.
2. Assert `reset_pipeline`, then release it. This clears the PE pipeline, scheduler counters and controller count/`DONE` state, while retaining the loaded weights and RAM contents.
3. Assert `run_request`.
4. Provide **12 rising edges**. The first primes the synchronous input RAMs; the remaining 11 advance and drain the computation. The controller counts enabled edges and raises the `DONE` indicator after the twelfth, once the final output write has occurred.

The input scheduler's own 3-bit counter stays at `7` while the array drains. Its reaching `7` is **not** the completion condition; use `DONE`.

### 4. Read the outputs

1. Set `run_request = 0` and `output_read_mode = 1`.
2. Set `output_read_address0`–`output_read_address3` to the desired row addresses. The four banks can use independent addresses.
3. Give `CLK` a rising edge to update the synchronous output RAM read ports, then inspect the four output probes. For address `i` in every bank, the probes report row `i` of C across columns 0–3.
4. Change the read addresses and repeat the clock edge to inspect other words.

`reset_pipeline` does not clear output RAM. Old values can remain until a subsequent complete computation overwrites all four entries per bank. `DONE` pertains to the current run, not to the age or correctness of any value left from an earlier one.

## Control-circuit views

The [architecture page](architecture.md) contains screenshots of the [input scheduler](architecture.md#input-buffering-and-scheduling), [output scheduler](architecture.md#output-buffering-and-scheduling), and [controller](architecture.md#controller-and-operating-boundaries). The tables below show how those blocks interact over a complete run.

## Cycle-by-cycle schedule

In this table, `E0` is the first rising edge after `run_request` is asserted with a cleared pipeline. `E0` primes the input RAMs without advancing the PEs. `E1` is the first edge on which the array processes valid data. All entries assume uninterrupted operation and identity-independent valid timing.

`C[i,j]` means row `i`, column `j` of the output matrix. “Valid after edge” describes the newly registered bottom-PE result. “RAM writes at edge” describes the result sampled from the previous PE output.

| Edge | Input scheduler count before edge | New valid bottom-PE results after edge | Output RAM writes at edge |
|---|---:|---|---|
| `E0` | 0 | — | — |
| `E1` | 1 | — | — |
| `E2` | 2 | — | — |
| `E3` | 3 | — | — |
| `E4` | 4 | `C[0,0]` | — |
| `E5` | 5 | `C[1,0]`, `C[0,1]` | `C[0,0]` |
| `E6` | 6 | `C[2,0]`, `C[1,1]`, `C[0,2]` | `C[1,0]`, `C[0,1]` |
| `E7` | 7 | `C[3,0]`, `C[2,1]`, `C[1,2]`, `C[0,3]` | `C[2,0]`, `C[1,1]`, `C[0,2]` |
| `E8` | 7 | `C[3,1]`, `C[2,2]`, `C[1,3]` | `C[3,0]`, `C[2,1]`, `C[1,2]`, `C[0,3]` |
| `E9` | 7 | `C[3,2]`, `C[2,3]` | `C[3,1]`, `C[2,2]`, `C[1,3]` |
| `E10` | 7 | `C[3,3]` | `C[3,2]`, `C[2,3]` |
| `E11` | 7 | — | `C[3,3]`; `DONE` rises after the edge |

The one-edge gap exists because the PE and RAM are clocked on the same rising edge: a RAM samples the already-registered PE result and its valid signal; it cannot sample the new value the PE produces after that same edge.

### Input addresses requested

This table describes the addresses at the RAMs **before** each active rising edge. Outside a bank's active window, address `00` is a placeholder; valid signals mark which computations matter.

| Input scheduler count before edge | Bank 0 | Bank 1 | Bank 2 | Bank 3 |
|---:|---:|---:|---:|---:|
| 0 | `00` | `00` | `00` | `00` |
| 1 | `01` | `00` | `00` | `00` |
| 2 | `10` | `01` | `00` | `00` |
| 3 | `11` | `10` | `01` | `00` |
| 4 | `00` | `11` | `10` | `01` |
| 5 | `00` | `00` | `11` | `10` |
| 6 | `00` | `00` | `00` | `11` |
| 7 and later | `00` | `00` | `00` | `00` |

## Pause, reset, and safety

- **Pause:** Setting `run_request = 0` pauses the schedulers and PE registers; output capture is inhibited. `output_read_mode = 1` also pauses the run so results can be inspected. Resume only with the same loaded input data and weights. Clock edges while paused do not advance the active schedule.
- **Pipeline reset:** Assert `reset_pipeline` to restart the computation and counters. It clears `DONE`, but it does not erase PE weights or RAM contents. Set `run_request = 0` before releasing reset unless an immediate restart is intended.
- **Weight reset:** Do not assert `reset_weights` during a run. It clears weights and part of the valid pipeline without automatically restarting the controller. If asserted mid-run, stop, reload weights and inputs as necessary, pulse `reset_pipeline`, and start again.
- **Loading mid-run:** Do not write new weights or input data into an in-flight computation. Pause alone preserves state; modifying the data underlying that state does not produce a coherent continuation.
- **Valid vs. sum:** `psum_out` may change when `valid_out = 0`, since PE datapaths still advance on enabled edges. Treat a bottom-PE result as valid only when its own `valid_out` is high.
- **Output counters:** A bank's write counter stays at `11` after its fourth write. The 4 × 4 schedule generates four results per bank; extra writes before reset would overwrite address `11`.

The count above describes Logisim clock edges, not a measured FPGA frequency or execution time.
