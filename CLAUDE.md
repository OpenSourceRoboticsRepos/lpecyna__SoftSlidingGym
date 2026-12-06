# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

SoftSlidingGym is the simulated benchmark of the IROS 2022 paper "Visual-Tactile Multimodality for Following Deformable Linear Objects Using Reinforcement Learning" (Pecyna, Dong, Luo). It is a fork of SoftGym (NVIDIA FleX 1.2 + PyFleX bindings, gym API) that adds the **RopeFollow** task: a two-finger gripper (two capsules) holds a rope whose first particle is fixed in space and must slide along it, with a suitable grasp force, to the free end without dropping it. The RL agent (adapted SAC) is in a separate repository (`lpecyna/SoftSlidingAgent`). This repo has no training code and ships no trained policies.

## Architecture

- `PyFlex/`: NVIDIA FleX 1.2 headers and **prebuilt static libs** (`lib/linux64/NvFlex*ReleaseCUDA_x64.a`, CUDA 9 era) plus the pybind11 module source `bindings/pyflex.cpp` (includes `main.cpp`, scenes in `bindings/softgym_scenes/*.h`, OpenGL/EGL renderer in `bindings/opengl/`). `bindings/CMakeLists.txt` builds `pyflex*.so`, using `$PYFLEXROOT`.
- `softgym/envs/flex_variant_env.py`: `FlexEnv` base class (pyflex init, cached configs/states, `reset`/`step` with `action_repeat`, rendering).
- `softgym/envs/rope_sliding_env.py`: `RopeNewEnv` (rope scene `env_idx=2`, randomised stretch/bend stiffness and friction, `key_point` observation = `[Y, theta]` tactile contact line + picker xyz + grasp + 4 "vision" features of the rope leaving the fingers).
- `softgym/envs/rope_follow.py`: `RopeFollowEnv` (variation generation, reward = progress along the rope + bonus near the end, info `farthest`, `stay_last10`, `get_end_stay`, `get_end_fall`, `stop_before`).
- `softgym/action_space/action_space_sliding.py`: `Picker` for sliding; raw action `[dx, dz, grasp]` in `[-0.0025, 0.0025]^2 x [0, 1]`; grasp > 0.5 picks the nearest held particle and lowers its inverse mass (`4.5 - 5*grasp`).
- `softgym/registered_env.py`: `env_arg_dict` (RopeFollow: key_point obs, 1 picker, horizon 150, action_repeat 8) and `SOFTGYM_ENVS`. Original SoftGym cloth/rope envs are still registered; the fluid envs are commented out.
- `examples/random_env.py` (random policy, GIF), `examples/random_env_manual_check.py`.

## Build / run (native, as upstream)

Ubuntu 16.04, CUDA 9.2, conda env from `environment.yml`, then `. ./prepare_1.0.sh` (sets `PYFLEXROOT`, `PYTHONPATH`, `LD_LIBRARY_PATH`; has a hardcoded `/home/leszek/softgym` path) and `. ./compile_1.0.sh` (cmake with `PYBIND11_PYTHON_VERSION=3.6`). Then `python examples/random_env.py --env_name RopeFollow --headless 1`.

Constraints of the prebuilt FleX libs: they need the CUDA 9.x runtime (`cudaSetupArgument` was removed in 10.1; with 10.0 the larger `cudaDeviceProp` causes "stack smashing detected" in `NvFlexInit`) and glibc < 2.31 (`__powf_finite`). On newer GPUs (RTX 30xx) the kernels run via driver PTX JIT.

## Docker

The upstream `docker/Dockerfile` (base `nvidia/cuda:9.2-devel-ubuntu18.04`) no longer builds: the base tag was removed from Docker Hub. It is kept untouched. Replication image: `docker/Dockerfile.demo` (base `nvidia/cudagl:9.2-devel-ubuntu18.04`, Python 3.6, pip-pinned deps, pybind11 2.4.3 CMake package from source, PyFleX compiled at build time).

```bash
docker build --progress=plain -f docker/Dockerfile.demo -t osrr/lpecyna__softslidinggym:demo .
docker run --rm --name osrr_softsliding --gpus all -e NVIDIA_DRIVER_CAPABILITIES=all \
  -v /tmp/ssg_out:/out osrr/lpecyna__softslidinggym:demo
```

The default command `docker/demo/run_demo.sh` runs `docker/demo/rope_follow_demo.py`: generates fresh RopeFollow variations headless (EGL), rolls out a random policy and a scripted tactile-following P-controller, prints per-episode JSON (steps, return, farthest, outcome category as in the README table) and `[demo] RESULT: PASS|FAIL`, and writes GIFs, a PNG and `results.json` to `/out`. Env vars: `DEMO_EPISODES`, `DEMO_SEED`, `DEMO_IMG`, `DEMO_TIMEOUT`. A GPU is required (FleX is CUDA only; there is no CPU path).

Note: `get_default_config()` samples stiffness/friction once per env construction, so all variations of one env instance share them (only the segment count 30-60 varies per variation).

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/lpecyna__softslidinggym:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/lpecyna__softslidinggym:demo osrr/lpecyna__softslidinggym:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
