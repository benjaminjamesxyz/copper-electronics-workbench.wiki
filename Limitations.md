# Limitations

**What these calculators are.** Closed-form engineering estimates for study and early design trade-offs, with stated assumptions, valid domains and cited sources.

**What they are not.**

- Not certification, standards compliance, or a safety approval of any design.
- Not a SPICE/transient simulator: no time-domain nonlinear behavior, layout parasitics you didn't enter, or device-level effects unless the model states them.
- Not a substitute for manufacturer data sheets, derating guides, or measurement.

**Model discipline.** Every calculator declares its inputs, units, valid ranges and cross-input constraints. Out-of-domain requests are rejected with explicit errors; subnormal and extreme values are handled by stable algebra rather than hidden clamps, and some extreme-but-representable cases are therefore *errors by design* when the result would not be physically meaningful.

**Platform.** Linux is the verified platform. Windows/macOS build configurations exist and the packaging script supports them, but those native runs were not exercised by this repository's workflow; the CI matrix covers all three.

**Dependency note.** The transitive Rust dependency `nom 1.2.4` emits a future-incompatibility warning on current compilers. It is visible and unsuppressed; current builds pass.

**Numerical honesty.** Results are binary64. Large integers are preserved exactly up to 2^53; continuous values are displayed to seven significant digits; the underlying engine value remains an f64, not arbitrary precision. See [[Architecture]] for the checked-evaluation policy.
