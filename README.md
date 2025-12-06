# bricks

## Building

1. Configure the default ASan-enabled debug build:
   ```
   cmake -S . -B build
   cmake --build build
   ```
2. Run the debug executable from `build/bricks_debug`.

### Release build

Configure with the release target enabled and build it explicitly:
```
cmake -S . -B build -DBUILD_RELEASE_TARGET=ON
cmake --build build --target bricks_release
```
The release binary will be available at `build/bricks_release`.
