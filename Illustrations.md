# Illustrations

Every calculator ships a native Flutter vector illustration: a circuit schematic, physical cross-section, response sketch, timing diagram or energy-flow view. Captions explain topology, reference directions and scale limits.

![NTC Steinhart-Hart thermistor model](img/sensors.ntc_steinhart_hart.png)
*NTC Steinhart-Hart: thermistor symbol, leads and a response curve with the sensitivity annotation.*

![Low-pass L-match network](img/rf.lowpass_l_match.png)
*L-match: series inductor and shunt capacitor with the labeled quantities.*

![Boost output capacitor](img/power.boost_output_capacitor.png)
*Boost converter output stage with ripple and ESR components.*

![Transformer turns ratio](img/magnetics.turns_ratio.png)
*Transformer turns ratio with polarity dots and load.*

![Peukert runtime](img/batteries.peukert_runtime.png)
*Log-log runtime against discharge current with the fitted exponent.*

![PM DC motor load equilibrium](img/motors.pm_dc_load_equilibrium.png)
*DC motor equivalent circuit with back-EMF and mechanical coupling.*

![Jitter SNR](img/measurement.sampling_jitter_snr.png)
*Sampling clock jitter mapped to phase error and SNR.*

![Fuse pulse coordination](img/protection.fuse_pulse_coordination.png)
*Fuse I²t pulse coordination bands.*

## Reading rules

- Illustrations are **explanatory schematics**, not simulations or scale drawings. Changing inputs changes numbers, never the drawing.
- Quantity labels (colored text) bind to the **exact** input/output names on the form; derived annotations such as `Ts = 1/fs` reference a parameter, they are not displayed results.
- Current arrows define positive reference directions. Junction dots mark real connections; a bare wire crossing is **not** a connection.
- Captions state idealizations and anything nonobvious about the topology.
- All 100 expansion illustrations were rendered from the running application and pixel-reviewed; 9 representative captures are embedded here. Per-model diagrams render inside the app for every calculator.
