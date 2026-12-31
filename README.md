# Logism-TPU
A TPU-inspired accelerator designed, built, and simulated in Logisim Evolution, showcasing digital logic design from logic gates to a systolic array.

## Architecture Progress
As of 12/30/2026

- [x] **Processing Element (PE):** Built the core multiply-accumulate unit.
- [x] **2D Systolic Array / Matrix Multiply Unit (MXU):** Connected processing elements to perform matrix multiplication.
- [x] **Input and Weight Buffers:** Built buffers to store and supply inputs and weights to the array.
- [x] **Output Buffer:** Store completed results from the systolic array for later access.
- [x] **Control Unit:** Coordinate data loading, computation, and result collection.
- [ ] **Activation and Output Processing:** Add functionality such as ReLU and prepare results for the next computation.
- [ ] **System Integration:** Connect the buffers, systolic array, control unit, and output processing into a complete accelerator.
- [ ] **Verification and Testing:** Test the integrated design with a variety of matrices and compare the results against expected values.
