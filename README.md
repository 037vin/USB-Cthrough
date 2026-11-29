# USB Cthrough

## Notes

- Pin headers are arranged in a way that this board can be plugged into a breadboard.
- Signal names are silkscreened on the board, top and bottom layers (J7's OUT on the bottom only: the
  receptacle's body leaves no room for it on top).
- This repository also includes files for manufacturing a 2x3 panel.
- I recommend a stencil for assembling this board.

## Measuring power with a Nordic PPK2

J7 is the five-pin header at the receptacle end of the top row. A white square marks pin 1, its only ground
pin. IN is printed on both sides; OUT is the pair between the square and IN.

| J7 pin | Net | PPK2 |
|---|---|---|
| 1 | GND | GND |
| 2, 3 (OUT) | VBUS to the device (receptacle) | VOUT |
| 4, 5 (IN) | VBUS from the host (plug) | VIN |

- **Pass-through:** a jumper across pins 3 and 4, the only place OUT meets IN, or the two breadboard strips
  bridged. Without it the device gets no VBUS. Good for about 1 A (see the review below). R1 (1210, not
  fitted) can take a 0 Ω to make pass-through permanent; never fit it while a PPK2 is connected.
- **Source Meter (the safe way):** jumper off; PPK2 VOUT to pin 2 or 3, PPK2 GND to pin 1. The PPK2 powers
  the device at 0.8 to 5.0 V. The host's VBUS ends at pins 4 and 5, so a USB-PD source can never reach the
  PPK2. D+/D−, SuperSpeed, CC and SBU still pass through.
- **Ampere Meter:** jumper off; PPK2 VIN to pin 4 or 5, VOUT to pin 2 or 3, GND to pin 1. The host powers
  the device through the PPK2. VIN takes at most 5.0 V: use it only with a 5 V-only source measured at
  5.0 V or less, and a device that does not negotiate USB-PD (CC passes straight through, so the device
  could ask for 9 to 20 V).
- **One pin off:** OUT and IN are each a pair, so a jumper or lead one pin off usually lands on the same
  net. The exceptions: pins 1–2 (OUT to ground), and pin 5 with the next pin in the row, J3 pin 5 (host
  VBUS onto CC2).
- Nothing else on the board draws from VBUS, so the PPK2 measures only the device.
- **CC and SBU taps:** each pin pair on J3 (CC1, CC2) and J8 (SBU1, SBU2) is one device-side pin and one
  host-side pin, joined by an exposed link on the bottom. Device side: J3 pins 2 (CC1) and 5 (CC2), J8 pins 5
  (SBU1) and 2 (SBU2). Cut a link to separate the device's line from the host's. With the links intact,
  CC and SBU pass straight through.

Source Meter suits a device that asks only for 5 V (5.1 kΩ on CC, no USB-PD) and feeds VBUS to a linear
regulator: its current at the PPK2's 5.0 V is what a host's 5.1 to 5.25 V would give, and lowering the PPK2's
voltage shows the regulator's dropout under load.

## Review, version 4 (2026-11-29)

Checked with KiCad 10.0.7 on scratch copies: ERC, DRC with refilled zones and schematic parity, plotted
Gerbers against the previous commit, the Fabrication Toolkit's output, and JLC's parts list and footprints
(read 2026-11-29). Nothing here has been measured on a board.

**State:** DRC 0 violations, 0 unconnected items, 0 parity issues; ERC 5 findings, all from v3 (2 power
flags, 3 library-symbol differences). With the project's ignored DRC tests switched on there are 10, none
new in this round: four courtyard overlaps (R1 and the headers; J7 butts J3 end to end in one 2.54 mm row)
and six silkscreen items over pads (J1's outline, the ground squares, SBU2's label).

### Fixed in this version

- J7 is GND, OUT, OUT, IN, IN. Before, pins 2 and 5 were ground, so a jumper one pin off shorted the
  host's VBUS (4–5) or the PPK2's output (2–3) to ground.
- Copper to the board edge is 0.3 mm (JLC asks 0.2 mm for a routed edge; it was 0.01 mm), so the routed
  edge no longer exposes VBUS, VBUS_IN and ground side by side. Every pour, track and via keeps the
  0.3 mm. `cthruv2.kicad_dru` lets P1's own pads come to 0.1 mm (its outer contacts sit 0.15 mm from the
  tongue's sides: open item 4) and exempts copper beside the NPTH holes (drilled, and held to JLC's
  0.2 mm by the hole clearance).
- The four vias that joined P1's top and bottom contacts at the tongue's tip, 0.015 to 0.045 mm from
  the routed edge, moved inward. The VBUS_IN pair now sits on the ends of A4/B9 and A9/B4, 0.315 mm from
  the tip. The GND pair sits on A1/B12 and A12/B1, 0.32 mm from the tongue's side fillets, which is
  about 1 mm inward. All four are now inside the contacts' pads, so order the vias filled and capped
  (see the order page). The stubs that ran out to the old positions are gone, as are the two
  zero-length tracks there.
- The LCSC codes are in a field named `LCSC`, which the Fabrication Toolkit reads (it never read
  `LCSC_ID`). R1 lost v3's shunt code (C175856, 10 mΩ): it is a not-fitted 0 Ω link now.
- Placement corrections for JLC, from JLC's own footprints: J1 `FT Position Offset` −0.04,1.71; P1
  `FT Rotation Offset` 180 and `FT Position Offset` 0.01,−0.63. A rehearsal of the Toolkit's position file
  put both parts on JLC's footprints within 0.04 mm, pin A1 on pin A1.
- J3, J7 and J8 (hand-soldered, no LCSC code) are out of the position file. They stay in the BOM, which is
  also the hand-assembly list: skip their lines in JLC's BOM step.
- Title block: "USB Cthrough", revision 4, so the Toolkit's zip is `USB_Cthrough_4.zip`.

### Open before ordering (all from v3)

1. **J1's LCSC part isn't the part its land was drawn for.** C709359 is JLC's "KH-TYPE-C-24P-T9.87"; the
   land is Amphenol 12401548E4-2A's. With JLC's footprint aligned on the two locating posts, its B-row pins
   sit about 0.12 mm off our 0.4 mm holes. Check the Kinghelm part's drawing, or that v3 boards were built
   with it.
2. **P1's bottom row.** P1 straddles the board: its B row is on the bottom, with paste. JLC's single-sided
   assembly won't solder it; ask for double-sided assembly or solder that row by hand.
3. **J1's B-row land is tighter than JLC's limits.** It is KiCad's stock land: 0.125 mm annular rings
   (JLC: 0.15 mm minimum), and holes under 0.3 mm from the neighbouring pins' copper on the inner layers.
   Confirm it passes JLC's DFM check, or that v3 did.
4. **P1's outer contacts are 0.15 mm from the tongue's sides** (A1, A12, B1, B12; the front shield pad
   0.18 mm). JLC asks 0.2 mm. This is the plug's land: the tongue is as wide as the plug, so the pads
   can't move. Confirm that JLC's DFM accepts it, or that v3 passed with it.

### To measure at bring-up

- **Ampere Meter mode:** VBUS at J1 while the device is plugged in with the PPK2 leads in series. The leads
  add inductance ahead of the device's input capacitors, so scope it with a long cable and compare with the
  device regulator's absolute maximum. In Source Meter mode, plug the device in first and enable the
  output afterwards.
- **Pass-through current:** CC passes straight through, so a host can offer a device 3 A without any PD.
  That current runs through the jumper (2.54 mm jumpers are typically rated 2 to 3 A) and J7.3's copper,
  whose narrowest point is 0.86 mm on each of In2 and In3, beside J1's shell pin: about 1.3 A at a 10 K
  rise by IPC-2221 (inner layers, 0.5 oz assumed). Keep pass-through to 1 A, or fit a 0 Ω at R1 for more.
  Check that J7.3 stays cool at 1 A.
- **Pass-through on the jumper:** that the device enumerates, and how far VBUS drops across the jumper.

### Accepted

- **No OUT on the top:** the receptacle's body covers the space below pins 2 and 3.
- **The jumper note is 0.8 mm text** (JLC asks 1.0 mm): at 1.0 mm it would not fit beside J8. v3's labels
  were 0.8 mm too.
- **J3's and J8's middle pins are ground**, so a jumper one pin off there shorts CC, VCONN or SBU to ground.
- **J8's row sits 12.8 mm from the top row**, not 12.70: it fits a breadboard with a little force.
- **R1's paste:** printed on its unfitted lands, which leaves solder bumps. Fine for fitting a 0 Ω later.
- **Stackup:** the board's stackup is a placeholder (In1 listed as 0.55 mm copper). Gerbers ignore it, but
  don't trust KiCad's impedance numbers.
- **The rules file:** `.gitignore` ignores `*.kicad_dru` (plugin-generated files) except
  `cthruv2.kicad_dru`. If a plugin offers to overwrite it, keep this one.

### Not checked

- The 2×3 panel (`panel.json`; KiKit isn't installed where this was checked). The outline is unchanged
  since v3. Its cuts are mousebites, so the edge counts as routed (JLC: 0.2 mm).
- JLC's side: the assembly preview, the DFM check, and stock after 2026-11-29 (then C709359 1,955 and
  C319150 7,609, both extended parts).
- Datasheets: the J1/P1 drawings and the connectors' and jumper's current ratings.
- Impedance of the pairs on JLC's real stackup (USB 2.0 doesn't need it; USB 3 through this adapter would).

### Order page

- **Board:** 6 layers, 0.8 mm (for the plug), JLC's 6-layer 0.8 mm stackup. No impedance control for USB 2.0.
- **Finish:** ENIG, for the 0.5 mm-pitch USB-C lands.
- **Vias:** choose epoxy filled and capped. Four vias sit inside P1's contact pads (A1/B12, A4/B9,
  A9/B4, A12/B1). Left open, they would draw solder away from the plug's contacts. Seven more reach into
  pad openings, as in v3: four at R1, two at J1 A6/A7, and one at P1 A4/B9's feed. The vias are
  0.45 mm, inside JLC's 0.55 mm limit for filling.
- **Assembly:** use the panel (`panel.json` adds rails and 4 fiducials; the single board has none). J1 and
  P1 are extended parts. Ask about P1's bottom row. Hand-solder the headers. Turn on "Exclude DNP".

## Info

- Software: KiCad 10
- Version: 4 (v3's 10 mΩ shunt with its sense header and the 1/11 VBUS divider replaced by the PPK2 header)
- PCB size: 16.4mmx28mm
- Layer count: 6
- Recommended thickness: 0.8mm (for the USB-C plug)
