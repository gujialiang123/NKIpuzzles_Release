# NKI Puzzles Release

This repository contains the classroom release notebook for the NKI Beta 2 single-tile path.

## Open In Colab

After this repository is created on GitHub at `gujialiang123/NKIpuzzles_Release`, click:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gujialiang123/NKIpuzzles_Release/blob/main/NKI_Puzzles_Release.ipynb)

Direct notebook path:

`https://colab.research.google.com/github/gujialiang123/NKIpuzzles_Release/blob/main/NKI_Puzzles_Release.ipynb`

## What Is Included

- `NKI_Puzzles_Release.ipynb`
- Beta 2 demo
- Puzzle 01: constant add
- Puzzle 02: outer vector add
- Puzzle 03: single-tile matmul

This first release intentionally stops after Puzzle 03. Later versions can add Puzzle 04 and Puzzle 05.

## How To Use The Notebook

1. Open the notebook in Colab.
2. Run the install cell first. It installs `triton-viz[nki]` from GitHub by default.
3. Run the runtime helper cells.
4. Run the Beta 2 demo cell to confirm the environment works.
5. Work through Puzzle 01, Puzzle 02, and Puzzle 03 in order.

The release notebook is a student notebook, so the Puzzle 01-03 kernel bodies still contain TODOs. Until students fill those in, the corresponding puzzle check cells will raise `NotImplementedError`.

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

- This notebook is the student-facing release version.
- It uses the NKI Beta 2 interpreter path and the `triton-viz` GitHub branch configured in the install cell.
- The notebook keeps the main path single-tile on purpose so students can focus on NKI semantics before blocked kernels.
