# NKI Puzzles Release

This repository contains the classroom release notebook for the full six-puzzle NKI Beta 2 teaching path.

## Open In Colab

After this repository is created on GitHub at `gujialiang123/NKIpuzzles_Release`, click:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gujialiang123/NKIpuzzles_Release/blob/main/NKI_Puzzles_Release_Full6.ipynb)

Direct notebook path:

`https://colab.research.google.com/github/gujialiang123/NKIpuzzles_Release/blob/main/NKI_Puzzles_Release_Full6.ipynb`

## What Is Included

- `NKI_Puzzles_Release_Full6.ipynb`
- Beta 2 demo
- Puzzle 01: constant add
- Puzzle 02: outer vector add
- Puzzle 03: single-tile matmul
- Puzzle 04: q @ x^T
- Puzzle 05: pairwise L2 distance
- Puzzle 06: KNN classification assembly

## Classroom Plan

Use `NKI_Puzzles_Release_Full6.ipynb` for class.

- Puzzle 01 and Puzzle 02 already include worked solutions with comments.
- Students are expected to complete Puzzle 03, Puzzle 04, Puzzle 05, and Puzzle 06.
- The later four puzzles include more detailed reminders to help students finish on time.

## How To Use The Notebook

1. Open the notebook in Colab.
2. Run the install cell first. It installs `triton-viz[nki]` from GitHub by default.
3. Run the runtime helper cells.
4. Run the Beta 2 demo cell to confirm the environment works.
5. Read the worked solutions for Puzzle 01 and Puzzle 02.
6. Complete Puzzle 03, Puzzle 04, Puzzle 05, and Puzzle 06.

This is a student-facing notebook. Any puzzle cell that still contains TODOs will raise `NotImplementedError` until students fill in the missing logic.

## How To Launch The Visualizer

Each implemented demo or puzzle cell ends with a commented `# viz_launch()`.

To use the visualizer:

1. First run the cell normally and make sure the kernel output is correct.
2. Uncomment the final `viz_launch()` line in that cell.
3. Run the cell again.
4. Open the generated local or public link from the cell output.

If you do not need the visualizer for a puzzle, leave `viz_launch()` commented out.

## Visualizer And LLM

- `pre_trace` is enabled by default in the notebook.
- The optional LLM setup cell defaults to `max_tokens = 40960`.
- If you want to use the visualizer without the LLM assistant, you can skip the LLM setup cell entirely.

## Teaching Notes

- This notebook is a student-facing release version.
- It uses the NKI Beta 2 interpreter path and the `triton-viz` GitHub branch configured in the install cell.
- The notebook keeps the main path single-tile on purpose so students can focus on NKI semantics before blocked kernels.
