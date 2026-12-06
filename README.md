# myprogram

C23 template: CMake presets + Ninja, Clang as the main compiler, GCC as a second check.
`src/` sources, `include/` headers, `third_party/` vendored libraries.

## Requirements

CMake 3.25, Ninja, Clang 18+ (with clang-format and clang-tidy), GCC 14+.
Optional, used when found: `ccache`, `lld`.

- **Ubuntu:** `sudo apt install clang clangd clang-tidy clang-format gcc-14 cmake ninja-build gdb valgrind`.
  On 24.04 `gcc` is 13, and `cmake --workflow` does not accept `-D`, so run the GCC check as
  `cmake --preset check-gcc -DCMAKE_C_COMPILER=gcc-14 && cmake --build --preset check-gcc`.
- **Windows (untested):** LLVM (`clang`, not `clang-cl`) plus the Visual Studio Build Tools
  for the C runtime and Windows SDK, or llvm-mingw. Sanitizers are disabled.

## Commands

| Goal                    | Command                                           |
| ----------------------- | ------------------------------------------------- |
| Run (Debug, ASan/UBSan) | `cmake --workflow --preset run`                   |
| Run (Release)           | `cmake --workflow --preset run-release`           |
| Before committing       | `cmake --workflow --preset check` and `check-gcc` |
| Format                  | `cmake --build --preset dev --target format`      |
| Install                 | `cmake --install build/release --prefix <dir>`    |

- `check`: format check, clang-tidy and a `-Werror` Clang build. `check-gcc`: the same build
  with GCC (no format or tidy). Both use ASan/UBSan.
- Each preset builds in `build/<preset>/`; delete `build/` to start over.
- With arguments: `build/dev/myprogram foo bar`.
- clangd reads `build/dev/` (see `.clangd`): run the `run` workflow once.
- VS Code: install the recommended extensions and pick a preset in the status bar.
  F5 debugs (stops on sanitizer errors); Ctrl+Shift+F5 runs without a debugger.
- Rename the program in `project()` in `CMakeLists.txt`.

Release-type builds add LTO, `_FORTIFY_SOURCE=3`, `-fstack-protector-strong` and full RELRO (Linux).

## Memory checks

```
valgrind:  cmake --preset dev -B build/valgrind -DSANITIZE=OFF && cmake --build build/valgrind
           valgrind --leak-check=full --error-exitcode=1 build/valgrind/myprogram
analyzer:  cmake -S . -B build/analyzer -G Ninja -DCMAKE_C_COMPILER=gcc -DCMAKE_C_FLAGS=-fanalyzer
```

## Vendoring a library

1. Check the archive against the upstream checksum (`sha256sum`).
2. Copy the needed files and `LICENSE` into `third_party/<lib>/` (no `.git`, no submodules).
3. Note version, URL, checksum, license and local patches in `third_party/VENDORED.md`.
4. Commit it alone, then uncomment `add_subdirectory(third_party)` and `target_link_libraries`
   in `CMakeLists.txt`.
