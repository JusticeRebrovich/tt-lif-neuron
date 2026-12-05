# Dev log: submitted to SKY 26D (2026-12-05)

The design is submitted to the Tiny Tapeout SKY 26D shuttle (SkyWater 130 nm). The submitted commit is
`d6b212e` on `main`, which passed `test`, `docs` and `gds` (gate-level test, 15 of 15 prechecks).
The final numbers are in [2026-11-18-final-checks.md](2026-11-18-final-checks.md).

## Bring-up plan for the real chip

These steps follow the test list in [`docs/info.md`](../info.md). They are ordered so the first check
covers the most logic:

1. **Self-test first.** Set `uio[3] = 1`, which starts the self-test, and `uio[4:3] = 01`, which shows its status
   on `uo`. Clock for at least 1025 cycles, then expect `uo[1:0] = 3` (DONE and PASS). If PASS stays low, set
   `uio[4:3] = 11` and read the high byte of the signature to compare with the golden 0x53DF.
2. **One neuron.** Return to normal mode, apply a constant input and check that `uo[0]` spikes at the rate the
   golden model predicts (every 13 clocks for input 30).
3. **Ring behaviours.** Run the travelling wave (`uio[1:0] = 3`), the rate division (`= 2`) and the
   self-sustaining loop (`uio[2:0] = 7` with one kick). Watch `uo[0]` and `uio[7:5]` on a logic analyzer.
4. **Clock sweep.** Repeat the self-test from a low clock up past 10 MHz to find where PASS first fails. This
   gives a measured speed limit to compare against the slow-corner timing.

## Still open

- Max-slew warning at the slow corners: accepted, and step 4 above checks it on real silicon.
- Hardware results, once the chip arrives.
