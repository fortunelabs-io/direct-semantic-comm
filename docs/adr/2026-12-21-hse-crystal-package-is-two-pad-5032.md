# The HSE crystal is a two-pad 5032 part, not a four-pad 3225

**Date:** 2026-12-21 **Status:** Proposed
**Argument of record:** [`../hardware-harness-v1/hardware_hld.md`](../hardware-harness-v1/hardware_hld.md) §6, §14.1, and the sync log in §16
**Sits under:** [`capture-engine-clock-is-hse-8mhz-crystal`](./2026-09-13-capture-engine-clock-is-hse-8mhz-crystal.md), which decides the oscillator type and the PLL tree and names no part. This ADR decides the package only. It does not supersede that ADR.
**Updates:** the crystal row in [`../hardware-harness-v1/hardware_hld.md`](../hardware-harness-v1/hardware_hld.md) §14.1, which recorded a 4-pin 3225 YXC X322508MSB4SI, and §12 item 5, which recorded the crystal check as cleared
**Verification (2026-12-21):** Confirmed by direct read of `harness/hardware/kicad/obol-harness/mcu.kicad_sch`: `Y101` is `Device:Crystal`, a two-pin symbol carrying pins `1` and `2` only, and it has carried that symbol since the sheets were split in `961f65c`. Its footprint was `Crystal:Crystal_SMD_3225-4Pin_3.2x2.5mm` until commit `0368488` and is `Crystal:Crystal_SMD_5032-2Pin_5.0x3.2mm` now. Confirmed by direct read of the KiCad footprint files: the 3225 footprint carries four pads of identical size, one at each corner, with pads `1` and `3` on one diagonal and pads `2` and `4` on the other; the 5032 footprint carries two. `BORROWED`, not primary-read: the SMD3225/4 convention that pads `1` and `3` are the crystal terminals and pads `2` and `4` are case ground. The footprint cites the TXC 7M-series accuracy sheet, which has not been opened directly. Also `BORROWED`: the load capacitance and frequency tolerance of the selected Abracon ABM3 variant, which are not read. The second borrowed figure is what holds this ADR at `Proposed`.

## Context

The clock ADR fixed the oscillator as an external 8 MHz HSE crystal. It deliberately
named no part. It stated the load-capacitor formula and left the crystal itself, and
therefore `C_L`, to the hardware HLD, which recorded a 4-pin 3225 YXC X322508MSB4SI
in §14.1.

Assigning footprints in the schematic exposed a defect in that pairing. The `Y101`
symbol is `Device:Crystal`, which has two pins. The footprint it carried was the
4-pad `Crystal_SMD_3225-4Pin_3.2x2.5mm`. On an SMD3225/4 crystal, pads 1 and 3 are
the two crystal terminals and sit on one diagonal, and pads 2 and 4 are case ground
pads on the other diagonal. The footprint does not record that split, because all
four of its pads are the same size.

A two-pin symbol on a four-pad footprint maps symbol pin 1 to pad 1 and symbol pin 2
to pad 2. Pad 1 is a crystal terminal. Pad 2 is a case ground pad. The second crystal
terminal, at pad 3, receives no net at all. Nothing reports this. The schematic is
electrically correct, the symbol has two pins and both are connected, and ERC passes,
because ERC checks the symbol and never reads the footprint's pad map.

If nothing is decided, the board goes to fabrication with `OSC_OUT` wired to the
crystal can and one crystal terminal floating. The oscillator does not start. The
symptom at bring-up is a board that never leaves the HSE start-up wait, and because
the single clock is the architecture, every function below it fails at the same
moment, which makes the root cause expensive to find. The two-pin symbol and the
four-pad footprint have to agree before layout, and the question is which one moves.

## Alternatives considered

- **Keep the 3225 package and change the symbol to a four-pin crystal symbol
  (`Device:Crystal_GND24`).** For: the smallest package of the three options, and the
  can is tied to ground, which helps both radiated emission and susceptibility on the
  one net the instrument cannot afford to have disturbed. Against: it changes the
  symbol, the netlist, and the pin map of the part, where the chosen option changes
  one property field. Rejected, and recorded here as the option to return to if
  emission at bring-up argues for a grounded can.
- **Keep the 3225 package and accept the mismatch.** Rejected: the oscillator does not
  start.
- **Move to a two-pad 5032 part.** Chosen. Symbol and footprint agree on pin count
  with no change to the symbol or the netlist, and both crystal terminals carry a net.
- **A packaged oscillator or a TCXO.** Already considered and rejected in the clock
  ADR, and nothing here reopens that. Not reconsidered.

## Decision

`Y101` is an 8 MHz two-pad crystal in the 5032 package, 5.0 x 3.2 mm, Abracon ABM3
class, on footprint `Crystal:Crystal_SMD_5032-2Pin_5.0x3.2mm`. The `Device:Crystal`
two-pin symbol stays as it is.

The clock decision is untouched. The frequency stays 8 MHz, the PLL stays at
`PLLM = 4` and `PLLN = 96`, and every downstream frequency in the clock ADR holds.
This ADR moves the package, not the clock.

## Consequences

- Symbol and footprint agree on pin count, so both crystal terminals carry a net and
  the oscillator can start. This is the defect the change exists to fix.
- The crystal gives up its case ground. A two-pad part has no shield pad, so the can
  floats. The oscillator needs a ground guard pour and the shortest achievable loop at
  layout, per AN2867, to recover part of what the grounded can would have given.
- The crystal footprint grows from 3.2 x 2.5 mm to 5.0 x 3.2 mm. Nothing competes for
  that area on this board today.
- The load capacitors stay at 2 x 27 pF, which assumes `C_L = 18 pF`. That figure came
  from the displaced YXC part. It binds to the ABM3 variant only when that variant's
  sheet is read. If the selected variant specifies `C_L = 20 pF`, then
  `C_ext = 2 x (20 - 5) = 30 pF` and both capacitors change. The capacitors are the
  thing to watch, not the package.
- §12 item 5 of the hardware HLD no longer reads as cleared. It cleared against the
  displaced part. The package is now confirmed and the electrical figures are not.
- The hardware HLD §14.1 crystal row, §12 item 5, and §16 sync log are edited in the
  same change as this file, so the record and the schematic do not drift apart.
- Nothing in the clock ADR changes, and that ADR stays `Accepted` and unedited.

## What would reopen this

- The SMD3225/4 pad convention being read from a primary sheet and proving different
  from the reading above. The mismatch would still be real, because a two-pin symbol
  cannot drive four pads correctly under any convention, but the described failure
  would change and the four-pin-symbol option would deserve a second look.
- The selected ABM3 variant specifying a load capacitance other than 18 pF. This
  changes the two load capacitors and clears this ADR to `Accepted`. It does not
  change the package.
- Radiated emission or oscillator stability at Tier 3 bring-up showing the ungrounded
  can matters, which returns the board to a four-pad part and a `Device:Crystal_GND24`
  symbol, the first alternative above.
