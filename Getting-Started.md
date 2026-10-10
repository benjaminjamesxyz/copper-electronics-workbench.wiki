# Getting Started

## Prerequisites (Linux — verified platform)

- **Rust/Cargo**, edition 2024 (verified with 1.98.1)
- **Flutter** desktop Linux (verified 3.47.7): Clang, CMake, Ninja, pkg-config, GTK3 development libraries
- Windows/macOS need their native Flutter desktop toolchains (configured, not exercised in this repo's CI)

## Development run

```sh
git clone git@github.com:benjaminjamesxyz/copper-electronics-workbench.git
cd copper-electronics-workbench
cargo build --locked --release --manifest-path backend/Cargo.toml
cd frontend && flutter pub get
PCB_CALCULATOR_BACKEND=$PWD/../backend/target/release/pcb-calculator flutter run -d linux
```

`PCB_CALCULATOR_BACKEND` must name the engine **executable**, not a directory.

## Packaged release (no override needed)

```sh
cd frontend
dart run tool/build_desktop.dart
./build/linux/x64/release/bundle/pcb_design_calculator
```

The bundle carries the Rust engine beside the Flutter binary; the app finds it automatically. Keep the directory together (`lib/`, `data/`, `pcb-calculator`).

## Verify

| Command | Checks |
|---|---|
| `cargo test --locked --release --manifest-path backend/Cargo.toml` | 856 numerical/boundary/protocol tests |
| `python3 tools/smoke_backend.py backend/target/release/pcb-calculator` | all 228 worked examples through the real process |
| `python3 tools/replay_scenarios.py` | 481 ordered lane scenarios |
| `cd frontend && flutter test test/diagrams_test.dart` | diagram layout, large text, accessibility |

See [[Limitations]] for what the verification does and does not establish.
