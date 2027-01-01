# Testing and validation

[Back to the README](../README.md) · [Architecture](architecture.md) · [Timing and operation](timing.md)

This document records tests performed on the uploaded `TPU(8).circ` in Logisim Evolution **4.1.0**. The packaged [`circuits/TPU.circ`](../circuits/TPU.circ) is an unchanged copy of that circuit. This guide also provides a manual test for the `TPU_MAIN` circuit. The results are sampled simulation evidence, not an exhaustive proof of correctness or a measurement of FPGA performance. Re-run these tests after changing the circuit.

## What was tested

| Check | Result |
|---|---|
| Identity multiplication | A 4 × 4 input matrix multiplied by the identity weight matrix produced the original matrix in all 16 output locations. |
| Signed, non-identity matrices | Two specifically constructed signed matrix pairs matched a software reference at every output. They included mixed signs, zero, `−128`, and `127`. One example appears below. |
| Random signed matrix pairs | Twelve `java.util.Random` matrix pairs using seed `20270101`, with elements sampled across the INT8 range, matched a software reference for all **192** output entries. |
| Pause and resume | In tested cases, pausing with `run_request = 0` or `output_read_mode = 1` while applying clock edges held the operation; resuming produced the expected matrix. |
| Readback | After a completed run, all 16 entries were read through the manual address inputs and synchronous output-RAM data outputs. |
| Completion and repeat runs | `DONE` asserted after 12 enabled rising edges, including the priming edge. Extra clock edges after completion did not change the output memories in the tested case. A second operation following pipeline reset produced the expected results. |
| Weight reset during a run | Deliberately asserting `reset_weights` during an operation and resuming without restarting produced incorrect results while `DONE` still asserted. Treat a weight reset or weight change during a run as an abort; reload as needed and reset the pipeline before restarting. |

The matrix tests above were performed using a headless Logisim simulation harness and a software matrix-multiplication reference. The local harness used for this review is not included in this documentation; the manual procedure below is independently repeatable in the GUI. Random testing is a sample, not exhaustive verification of every INT8 matrix pair.

## Manual identity-matrix test

This test exercises loading, the input scheduler, the array, output scheduling, completion, and readback. It uses `A × I = A`, making the expected result easy to check. It does not replace a non-identity signed test.

**Clock convention:** `CLK` in `TPU_MAIN` is an input pin. Start with `CLK = 0`. A clock pulse here means taking it from `0` to `1` and back to `0`. Each load or compute action occurs on a rising edge. Allow the simulation to settle after each change.

**Data entry:** The 8-bit data pins display binary by default. Convert decimal table values to 8-bit patterns before entering them: for example, decimal 13 is `00001101` and decimal 16 is `00010000`.

### 1. Load the weights

Keep `run_request = 0` while loading. Assert and then release `reset_weights` to clear the weight registers. Set `weight_data` to `1` and write the diagonal weights using the indicated `weight_row` and `weight_col`; hold `weight_write = 1` for one rising edge for each selected PE, then return it to `0`:

| PE | `weight_row` | `weight_col` | `weight_data` |
|---|---:|---:|---:|
| P00 | `00` | `00` | `1` |
| P11 | `01` | `01` | `1` |
| P22 | `10` | `10` | `1` |
| P33 | `11` | `11` | `1` |

The remaining cleared weights are zero, so the stored weight matrix is the identity matrix. `reset_weights` clears weights; it is not a substitute for restarting the pipeline after loading.

### 2. Load the input matrix

Use this matrix:

```text
A = [  1   2   3   4 ]
    [  5   6   7   8 ]
    [  9  10  11  12 ]
    [ 13  14  15  16 ]
```

Each bank stores a **column** of `A`: bank `k`, address `i` holds `A[i,k]`. Set `load_mode = 1`; for each entry, set `input_bank`, `input_address`, and `input_data`, assert `input_write`, and apply one rising edge. Deassert `input_write` after loading.

| `input_address` | Bank `00` | Bank `01` | Bank `10` | Bank `11` |
|---|---:|---:|---:|---:|
| `00` | 1 | 2 | 3 | 4 |
| `01` | 5 | 6 | 7 | 8 |
| `10` | 9 | 10 | 11 | 12 |
| `11` | 13 | 14 | 15 | 16 |

Values in the table are decimal; RAM views and probes may display hexadecimal. For example, decimal 13 is `0x0D` and decimal 16 is `0x10`.

### 3. Run the operation

1. Ensure `run_request = 0`, `input_write = 0`, `weight_write = 0`, and `reset_weights = 0`.
2. Set `load_mode = 0` and `output_read_mode = 0`.
3. Pulse `reset_pipeline` and release it. This resets the input schedule, controller count, output address counters, and PE pipeline without clearing the loaded weights or input RAMs.
4. With `CLK` low, set `run_request = 1`.
5. Apply **12 rising edges**: the first primes the synchronous input RAMs, and the following 11 advance and drain the array through the final output-RAM write.
6. Confirm that `DONE` asserts after the twelfth enabled edge. Set `run_request = 0` before starting readback.

If you pause the run, count **enabled** edges, not clock edges applied while the scheduler is paused. Never reset or change weights, or alter input data, during an in-flight operation and then assume the result remains valid.

### 4. Read the output memories

Set `output_read_mode = 1`. Set all four `output_read_address0`–`output_read_address3` inputs to the same address, then apply one rising edge for the synchronous read. Observe the four output-RAM probes; repeat for all four addresses.

| Output address | Buffer 0 | Buffer 1 | Buffer 2 | Buffer 3 |
|---|---:|---:|---:|---:|
| `00` | 1 | 2 | 3 | 4 |
| `01` | 5 | 6 | 7 | 8 |
| `10` | 9 | 10 | 11 | 12 |
| `11` | 13 | 14 | 15 | 16 |

`reset_pipeline` does **not** clear the output RAMs. Before `DONE`, or after an aborted or incomplete run, a location may still contain an older result. A full successful four-row run writes all 16 output locations.

## Signed, non-identity reference case

The following signed case was checked against a software reference. Each input and weight is an 8-bit two's-complement value; output values are signed 32-bit sums.

```text
A = [ -128   127    -1     0 ]    B = [   -1     2  -128     0 ]
    [    3    -2     5     7 ]        [  127    -7     3     1 ]
    [   11  -128   120    -1 ]        [ -128   127    -1     4 ]
    [  127   127   127   127 ]        [    2     3    -2  -128 ]

C = A × B

  = [  16385   -1272   16766     123 ]
    [   -883     676    -409    -878 ]
    [ -31629   16155   -1910     480 ]
    [      0   15875  -16256  -15621 ]
```

For example, `C[0,0] = (−128 × −1) + (127 × 127) + (−1 × −128) + (0 × 2) = 16,385`.

To repeat this case, load input bank `k`, address `i` with `A[i,k]`, and load PE row `k`, column `j` with `B[k,j]`. Use the 8-bit two's-complement bit pattern for negative values—for example, `−1 = 0xFF` and `−128 = 0x80`. Read output buffer `j`, address `i` for `C[i,j]`. If a 32-bit probe displays hexadecimal, interpret a negative result in two's complement; for example, `−1` is `0xFFFFFFFF`.

### Calculate the reference result with Python

This short Python 3 example calculates the same reference result. It runs independently of Logisim; it does not load or test the circuit automatically.

```python
A = [[-128, 127, -1, 0], [3, -2, 5, 7],
     [11, -128, 120, -1], [127, 127, 127, 127]]
B = [[-1, 2, -128, 0], [127, -7, 3, 1],
     [-128, 127, -1, 4], [2, 3, -2, -128]]

C = [[sum(A[i][k] * B[k][j] for k in range(4))
      for j in range(4)] for i in range(4)]
for row in C:
    print(row)
```

## Further verification

Useful future checks include additional random seeds and directed corner cases, checking every output against a reference; reset and pause at more cycle boundaries; output-read-mode transitions; accidental writes or weight changes while active; and independent SystemVerilog/FPGA verification. The current tests do not demonstrate exhaustive correctness, maximum clock frequency, resource usage, or behavior for larger matrices without a tiling mechanism.
