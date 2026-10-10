# Architecture

## Rust engine (`backend/`)

- Catalog definitions live in `backend/catalog/*.json` (32 domain files) and are embedded at compile time.
- Formulas are expression strings parsed once at startup via `meval`, evaluated by a checked evaluator that **rejects any non-finite intermediate** — a calculation that would produce a plausible-looking zero or infinity errors out instead.
- Sequential outputs may reference earlier outputs; cross-input model constraints guard each model's physical domain before any output is computed.
- JSON-lines protocol on stdin/stdout, fully offline:
  - `{"command":"catalog"}` → the full calculator list
  - `{"command":"calculate","id":"domain.slug","inputs":{...}}` → `{"ok":true,"outputs":{...}}` or `{"ok":false,"error":"..."}`
- Input numbers are parsed lexically from the raw literals (see `RequestShape`/`lexical_inputs` in `backend/src/lib.rs`) so that extreme decimal values keep their exact meaning.
- Conditioning primitives (`log1p`, `expm1`, `exprel`, `hypot`, `sinc`, `expm1mx_ratio`, stable power-factor algebra, …) preserve analytic behavior at short times, near-equal values and extreme scales.

## Flutter frontend (`frontend/`)

- Desktop-only (Linux/Windows/macOS); launches the engine as a managed child process, serializes requests, surfaces errors verbatim.
- All forms, units, formulas, assumptions, references and examples come from the engine catalog — the frontend implements **no mathematics**.
- Diagrams are native Flutter vectors in `frontend/lib/diagrams/` (shared primitives + painter), one entry per calculator ID in the registry.
- Edited inputs invalidate displayed results; a request token owns busy-state cleanup across switches.
- Packaging (`tool/build_desktop.dart`) copies the engine beside the app binary so the bundle needs no override.

## Verification layers

Rust unit/integration suites (856 tests) → real-process example smoke (228) → ordered lane scenario replay (481) → Flutter widget/accessibility tests → full native journeys on a real window.
