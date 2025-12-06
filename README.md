# bricks

## Building (Emscripten)

The project only targets WebAssembly and must be built with Emscripten.

1. Install the [Emscripten SDK](https://emscripten.org/docs/getting_started/downloads.html) and activate it for the current shell:
   ```sh
   source /path/to/emsdk/emsdk_env.sh
   ```
2. Configure for a debug build (includes ASan, DWARF, modularized output, etc.):
   ```sh
   emcmake cmake -S . -B build/debug -DCMAKE_BUILD_TYPE=Debug
   ```
3. Build the artifacts (`bricks.wasm`, `bricks.js`, `index.html`, source maps, etc.):
   ```sh
   cmake --build build/debug
   ```
4. Optional: run the app via `emrun` (served from the build directory without auto-opening a browser):
   ```sh
   cmake --build build/debug --target run
   ```
5. For an optimized release build, configure with `-DCMAKE_BUILD_TYPE=Release` in a separate build directory (e.g., `build/release`) and run `cmake --build build/release`.
