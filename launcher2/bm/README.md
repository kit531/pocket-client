# Better Minecraft files for the Pocket Client 2 build

The build workflow copies these two files into the app when they are here:

- `libbm_pocket.so` (arm64-v8a): the Better Minecraft engine, built from the Rust project (`cargo ndk -t arm64-v8a build -p bm-pocket --release`).
- `bm-prepare.jar`: the program that makes the game's data on the phone (`bm.BmPrepare`) and the block-shape exporter, compiled from the Rust project's `crates/bm-pocket/prepare` (`prepare/build.sh`). It is our own code; no file of the game is in it.

Without them the app still builds and the Better Minecraft card says the engine is not part of the build.
