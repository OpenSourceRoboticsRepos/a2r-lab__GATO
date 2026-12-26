# Notes on the Docker replication (docker/osrr)

The repository's own `CLAUDE.md` describes the solver. This file covers only what `docker/osrr/` adds.

## What it is

An image with the solver modules already compiled, and scripts that rerun the simulated experiments of the
ICRA 2026 paper without a display. The root `Dockerfile` is a prerequisites image and stays as it is.

- `Dockerfile`: a build stage on the same `nvidia/cuda:12.8.0-devel-ubuntu24.04` base (it runs `tools/install.sh
  --no-regen` and `tools/build.sh`), then an `ubuntu:24.04` stage with the results and `libcudart`. No CUDA toolkit at
  run time, so `gato.register_robot` and first-use compiles do not work inside it.
- `/workspace`: the current code (package `gato`), modules indy7 N = 8, 16, 32, 64, 128 and iiwa14 N = 16, 64.
- `/paper`: the authors' `ICRA-26` branch at 34a68e779 (package `bsqp`), modules indy7 N = 64 and iiwa14 N = 16, 64.
  Only the unused `import torch` is removed.
- `/workspace/.venv-cpu-baseline`: the CPU solver of Fig. 3 (`pysqpcpu`: OSQP with QDLDL).

## Build and run

```bash
docker build -f docker/osrr/Dockerfile -t osrr/a2r-lab__gato:demo .   # --build-arg CUDA_ARCH=89 or 120 for newer GPUs
docker run --rm --gpus all osrr/a2r-lab__gato:demo                    # demo, prints [demo] RESULT
```

| Command | What it runs |
|---|---|
| `demo` | small samples of Fig. 4 (both code versions), 5 and 7 (`GATO_DEMO_GOALS`, `GATO_DEMO_SCENARIOS`) |
| `fig4 --goals 10 [--code paper]`, `fig5` | the repository's scripts, checked against the paper (`figures.py`) |
| `fig7 --task stop --last 50` | pick-and-place, current code (`pickplace.py`) |
| `table1 --pace 10 --last 40` | the same task with the paper branch and the paper's protocol |
| `docker/osrr/pool.sh fig7 ...` | the same with three processes on one pool |
| `sweep --robot indy7 --N 64 --out /out/gpu.csv`, `cpu 2.0 1 64 /out/cpu.csv --robot indy7` | solve times; only on an idle machine |
| `cpu-check` | correctness of the CPU baseline, no GPU needed |

Mount a writable directory on `/out` to keep the data; episodes and Fig. 4 cost settings already there
are skipped.

## Things to know

- Fig. 4, 5 and 7 use fixed pacing: a busy GPU does not change them. Solve times need an idle GPU.
- The paper branch advances its simulation by the measured wall time of each solve. `--pace 10` counts every solve as
  10 ms instead; `--pace wall` is the original behaviour and depends on the machine.
- Fig. 4 of the paper is met by the paper branch (`--code paper`), not by the current code, whose relative merit falls
  more slowly because the inertias of the iiwa14 were replaced on 2 August 2026 (74df831). The demo prints both, but counts
  only the order of the batch sizes for the current code, so it ends with PASS. Fig. 7 with few scenarios is compared by Fisher's exact test.
- Table I of the paper gives the success rate per target (steps of 0.2 % = 500 targets). The refresh report of the
  repository counts episodes with all five targets. `pickplace.py` prints both.
