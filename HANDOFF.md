# Handoff notes

This project is driven from a Mac mini (Apple Silicon, always on) via Claude Code Remote Control.
Working branch: `claude/dreamy-noether-v6kuav`.

## Status
- Nothing changed from upstream yet; the project has not been started.
- `train.py` targets a single NVIDIA GPU (CUDA). It will not run on Apple Silicon as-is.

## Next steps
1. Make training run on the Mac: port to MLX (see https://github.com/trevin-creator/autoresearch-mlx)
   or PyTorch MPS (see https://github.com/miolini/autoresearch-macos), applying the small-compute
   tuning tips in README.md ("Platform support").
2. `uv sync && uv run prepare.py && uv run train.py` to verify one 5-minute run.
3. Follow `program.md` to start the autonomous experiment loop.
