# ZX-Calculus Circuit Reduction on Noisy Hardware

This project compares two PyZX reduction functions:

- **careful:** `teleport_reduce`, which changes phases and keeps the circuit's structure
- **aggressive:** `full_reduce`, which rewrites the diagram and then extracts a new circuit

Each is compared with the unreduced **baseline** circuit.

## Circuits

| Family | Qubits | Sizes | Score |
|---|---|---|---|
| TFIM Trotter | 4, 7, 10 | n = 4, 7, 10 | magnetization error (lower is better) |
| Ripple-carry adder | 4, 7, 10 | m = 1, 2, 3 | accuracy (higher is better) |
| Toffoli chain | 4, 7, 10 | k = 2, 5, 8 | accuracy |
| Random Clifford+T (seed 7, 10n gates) | 4, 7, 10 | n = 4, 7, 10 | 1 − TVD |

## Backends

- Noise model: `FakeKingston` (simulated with Qiskit Aer, 3 repeats)
- Hardware: `ibm_kingston` (4000 shots, transpiler optimization level 1)

## Run dates and calibration

Hardware jobs were run in December 2026.

IBM devices are recalibrated regularly, so running this code later may give different results. The `FakeKingston` snapshot can also differ between package versions. The hardware runs did not fix a transpiler seed, so qubit layout and routing may differ too.

Most hardware points come from a single run. The 10-qubit adder was run several times and varied widely. The paper reports the median of three of four runs; the job IDs of the fourth were not recorded.

## How to run

1. Install the packages:

   ```
   pip install qiskit qiskit-ibm-runtime qiskit-aer pyzx pylatexenc matplotlib
   ```

2. Open the notebook for the circuit family you want.
3. Choose `REAL_MODE` (the notebooks are shared with it set to `"off"` and no job IDs):
   - `"off"`: noise model only, no IBM account needed
   - `"restore"`: load jobs you have submitted yourself
   - `"submit"`: send new jobs to IBM (uses your IBM time)
4. Run all cells.

**Never commit your IBM token or instance CRN.**

## Versions used

- PyZX: **[ADD VERSION]**
- Qiskit: **[ADD VERSION]**
- qiskit-ibm-runtime: **[ADD VERSION]**
- qiskit-aer: **[ADD VERSION]**

## Note on `teleport_reduce`

`teleport_reduce` returns a new graph, so its result has to be kept:

```python
graph = zx.teleport_reduce(graph)
```

## Author

Ved Rode
