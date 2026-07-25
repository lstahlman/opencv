# AGENTS.md

## Cursor Cloud specific instructions

This repo is **OpenCV** (v4.15.0-dev): a CMake-built C++ computer-vision library with
Python/Java bindings, CLI apps (`apps/`), and a large GoogleTest suite. There are no
long-running services — development is edit → build → run tests/samples.

### Build tree
- A configured build tree already exists at `/workspace/build` (Ninja generator, Release).
  It is gitignored. To (re)configure from scratch, see the caveat below.
- Rebuild after code changes with `ninja` from `/workspace/build` (incremental).

### Non-obvious caveats
- **Use GCC, not the default `c++`.** The default `/usr/bin/c++` resolves to Clang, which
  fails to link `libstdc++` in this image (`cannot find -lstdc++`). Configure with
  `-DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++`.
- **Lint tools must be on PATH at CMake configure time.** `flake8`/`pylint` live in
  `~/.local/bin`. The `check_flake8` / `check_pylint` targets are only registered if these
  are found during `cmake` configure. Run `export PATH="$HOME/.local/bin:$PATH"` before
  configuring, otherwise the lint targets silently do not exist.
- **Python bindings**: after building, import the freshly built `cv2` via
  `PYTHONPATH=/workspace/build/lib/python3 python3 ...`.
- **Full test data is not present.** Data-driven C++/Python tests expect the separate
  `opencv_extra` checkout via `OPENCV_TEST_DATA_PATH`. Without it, data-dependent tests
  skip/fail; self-contained tests (e.g. many `opencv_test_core` cases) still run.

### Common commands (run from `/workspace/build`)
- Configure: `cmake -GNinja -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++ -DBUILD_EXAMPLES=ON -DBUILD_PERF_TESTS=OFF /workspace`
- Build: `ninja`
- Lint: `PATH="$HOME/.local/bin:$PATH" ninja check_flake8` and `... ninja check_pylint`
- C++ tests: `./bin/opencv_test_<module>` (e.g. `./bin/opencv_test_core`)
- Version app: `./bin/opencv_version`
