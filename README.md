# NKI Puzzles Release

This repository contains the full release version of the NKI Beta 2 puzzles, including all main-path puzzles and both bonus puzzles.

## Open In Colab

Notebook:

[![Open Student Notebook In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gujialiang123/NKIpuzzles_Release/blob/main/NKI_Puzzles_Release_Student.ipynb)

Direct notebook path:

`https://colab.research.google.com/github/gujialiang123/NKIpuzzles_Release/blob/main/NKI_Puzzles_Release_Student.ipynb`

## What Is Included

- `NKI_Puzzles_Release_Student.ipynb`
- Beta 2 demo
- Puzzle 01: constant add
- Puzzle 02: outer vector add
- Puzzle 03: single-tile matmul
- Puzzle 04: q @ x^T
- Puzzle 05: pairwise L2 distance
- Puzzle 06: KNN classification assembly

## Notebook

`NKI_Puzzles_Release_Student.ipynb` is the only notebook in this repository. It is the full problem notebook with all main-path puzzles and bonus puzzles.

## Quick Start

1. Open the notebook in Colab.
2. Run the install cell.
3. Run the runtime helper cell.
4. Decide whether you want to run on the default beta2 simulator path or on a real Trn2 machine.
5. Run the demo cell before moving on to the puzzles.

## Execution Modes

The release notebooks support two execution modes:

- Simulator mode: uses `triton-viz`'s `nki_beta2` interpreter on CPU. This is the default mode and is the recommended path for most users.
- Trn2 mode: uses `nki.jit(...)` to compile and run on Trainium hardware.

The runtime helper cell now exposes two key environment variables:

- `NKI_PUZZLES_USE_TRITON_VIZ_INTERPRETER`
- `NKI_PUZZLES_PLATFORM_TARGET`

By default the notebook sets:

- `NKI_PUZZLES_USE_TRITON_VIZ_INTERPRETER = "1"`
- `NKI_PUZZLES_PLATFORM_TARGET = "trn2"`

That means the default behavior is:

- run on the beta2 simulator
- if you later switch to hardware mode, the platform target is already set for Trn2

## How To Use The Simulator

Simulator mode is the default configuration.

Use this mode when:

- you are in Colab or on a machine without Trainium hardware
- you want to use the visualizer
- you want fast debugging and trace inspection

Steps:

1. Run the install cell.
2. Run the runtime helper cell without changing anything.
3. Make sure `NKI_PUZZLES_USE_TRITON_VIZ_INTERPRETER` stays `"1"`.
4. Run the demo cell.
5. Run the puzzle cells in order.

Notes:

- This path uses the beta2 CPU interpreter.
- `pre_trace` is enabled by default.
- The visualizer is available in this mode.

## How To Use Trn2

Use this mode when you are on a real Trn2 environment with the required Neuron / XLA stack available.

Steps:

1. Run the install cell.
2. Run the runtime helper cell.
3. Before running any puzzle kernel, add a small config cell such as:

```python
import os

os.environ["NKI_PUZZLES_USE_TRITON_VIZ_INTERPRETER"] = "0"
os.environ["NKI_PUZZLES_PLATFORM_TARGET"] = "trn2"
```

4. Run the demo cell again to confirm the hardware path works.
5. Continue to the puzzle cells.

Important notes:

- In Trn2 mode the notebook goes through `nki.jit(...)`, not the beta2 simulator.
- The visualizer is not the main execution path in this mode.
- If you switch back to simulator mode in the same notebook session, set `NKI_PUZZLES_USE_TRITON_VIZ_INTERPRETER` back to `"1"`.

## How To Switch Back To The Simulator

If you already switched to Trn2 mode and want to return to the simulator in the same notebook session, run:

```python
import os

os.environ["NKI_PUZZLES_USE_TRITON_VIZ_INTERPRETER"] = "1"
os.environ["NKI_PUZZLES_PLATFORM_TARGET"] = "trn2"
```

Then rerun the puzzle cell you want to inspect.

## Notebook Workflow

1. Use `NKI_Puzzles_Release_Student.ipynb` as the main notebook.
2. Run the install cell first. It installs `triton-viz[nki]` from GitHub by default.
3. Run the runtime helper cell.
4. Choose simulator mode or Trn2 mode.
5. Run the Beta 2 demo cell.
6. Continue through the puzzles in order.

This notebook contains TODOs and will raise `NotImplementedError` until students fill in the missing logic.

## How To Launch The Visualizer

Each implemented demo or puzzle cell ends with a commented `# viz_launch()`.

To use the visualizer:

1. First run the cell normally and make sure the kernel output is correct.
2. Uncomment the final `viz_launch()` line in that cell.
3. Run the cell again.
4. Open the generated local or public link from the cell output.

If you do not need the visualizer for a puzzle, leave `viz_launch()` commented out.

Recommended usage:

- Use the visualizer mainly in simulator mode.
- Start with the demo cell to confirm the visualizer opens correctly.
- Then uncomment `# viz_launch()` in a puzzle cell only when you want to inspect that specific run.

## Visualizer And LLM

- `pre_trace` is enabled by default in the notebook.
- The optional LLM setup cell defaults to `max_tokens = 40960`.
- If you want to use the visualizer without the LLM assistant, you can skip the LLM setup cell entirely.

If you do want the LLM assistant:

1. Fill in the optional LLM setup cell.
2. Launch the visualizer.
3. Open the visualizer link and use the chat panel there.

## Running Order Recommendation

For a first pass through the material:

1. Run the demo.
2. Run Puzzle 01.
3. Run Puzzle 02.
4. Run Puzzle 03.
5. Run Puzzle 04.
6. Run Puzzle 05.
7. Run Puzzle 06.
8. Try Bonus A and Bonus B afterwards.

## Teaching Notes

- These notebooks use the NKI Beta 2 interpreter path and the `triton-viz` GitHub branch configured in the install cell.
- The main path stays in the single-tile regime so learners can focus on NKI semantics before blocked kernels.
- The bonus section keeps the blocked variants for students who want to go further.
