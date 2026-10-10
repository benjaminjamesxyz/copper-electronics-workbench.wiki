# Using the App

1. **Search or filter** the calculation library (left panel): free text plus Domain and Experience dropdowns; the match count updates live.
2. **Select a calculator**: the detail pane shows the illustration (diagram + caption + quantity legend), the input form, the formula, assumptions and cited references.
3. **Enter inputs**: each field shows its unit (`suffix`), a helper range line, and rejects NaN/infinity/out-of-range values with an explicit message.
4. **Load worked example**: fills a validated reference case; its expected outputs appear under *Worked example & references* at the bottom.
5. **Calculate**: results render as cards; large integers stay exact (e.g. `4294967296` for a 32-bit ADC), continuous values use seven significant digits.
6. **Stale-result invalidation**: editing any input immediately clears displayed results — the app never shows numbers that don't match the current inputs.
7. **Errors are explicit**: invalid inputs, model-domain violations and a stopped engine all produce a readable error banner; the app never fabricates a plausible-looking zero.

Quantity labels in every diagram bind to the exact input/output names on the form — see [[Illustrations]].
