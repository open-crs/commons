# `commons` 📦

## Description

`commons` is a Python 3 library containing useful implementations for all CRS modules:

- utility functions and classes
- interfaces
- enumerations

The enumerations are not exhaustive.
They define the minimal set of members that are used in OpenCRS.
For example, `InputStreams` doesn't define an `ENVIRONMENT_VARIABLE` (a valid input stream for an executable) as this case is not tacked yet by the project.

## Setup

1. Make sure you have set up the repositories and Python environment according to the [top-level instructions](https://github.com/open-crs#requirements).
   That is:

   - Docker is installed and is properly running.
     Check using:

     ```console
     docker version
     docker ps -a
     docker run --rm hello-world
     ```

     These commands should run without errors.

   - The current repository and the [`commons` repository](https://github.com/open-crs/commons) are cloned (with submodules) in the same directory.

   - You are running all commands inside a Python virtual environment.
     There should be `(.venv)` prefix to your prompt.

   - You have installed Poetry in the virtual environment.
     If you run:

     ```console
     which poetry
     ```

     you should get a path ending with `.venv/bin/poetry`.

1. Disable the Python Keyring:

   ```console
   export PYTHON_KEYRING_BACKEND=keyring.backends.null.Keyring
   ```

   This is a problem that may occur in certain situations, preventing Poetry from getting packages.

1. Install the required packages with Poetry (based on `pyproject.toml`, including `pyelftools` used for ELF architecture detection — re-run this after pulling updates):

   ```console
   poetry install --only main
   ```

1. Build the [Ghidra](https://ghidra-sre.org/) and [QBDI](https://github.com/QBDI/QBDI) Docker images used by other modules:

   ```console
   docker build --tag ghidra -f commons/ghidra/docker/Dockerfile commons/ghidra/docker
   docker build --platform linux/386 --tag qbdi_args_fuzzing -f commons/qbdi/docker/Dockerfile commons/qbdi/docker
   docker build --platform linux/amd64 --tag qbdi_args_fuzzing_x86_64 -f commons/qbdi/docker/Dockerfile.x86_64 commons/qbdi/docker
   docker build --platform linux/arm64 --tag qbdi_args_fuzzing_aarch64 -f commons/qbdi/docker/Dockerfile.aarch64 commons/qbdi/docker
   ```

   The `qbdi_args_fuzzing_aarch64` image is only needed for AArch64 targets, and the host must be able to run `linux/arm64` binaries, both when building the image and when using it.
   On an x86 host, this requires QEMU user emulation, registered in `binfmt_misc` with the `F` (fix binary) and `C` (credentials) flags:

   ```console
   docker run --privileged --rm tonistiigi/binfmt --install arm64
   grep flags /proc/sys/fs/binfmt_misc/qemu-aarch64
   ```

   The flags printed by the second command must include both `F` and `C`.
   Without `F`, containers can fail to start with `exec format error` or `no such file or directory`.
   Without `C`, `sudo` doesn't work inside the container, and the analysis returns empty results.

   The user inside the QBDI images has UID 1000, so the analysis results can only be written if the host user also has UID 1000.
