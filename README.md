# Science Bowl buzzer (Rev A)

Main board for a Science Bowl buzzer system: two teams of five players, a moderator reset button, a light for each
player and a speaker. Designed in KiCad 10 and made and assembled by JLCPCB.

The picture on the front is in loving memory of Shambho, my best friend (March 13, 2025).

![Top of the board](exports/buzzer_RevA_render_top.png)

## Board

- ESP32-S3-WROOM-1 (N8R8). The antenna hangs over a cut-out in the top edge with no copper under it.
- 2 layers, 100 x 85 mm (3.94 x 3.35 in), four M3 mounting holes.
- Runs on 5 V from USB-C. J3 is power only and J4 is power plus USB data for programming. SS34 diodes keep the two
  ports from feeding each other.
- Player and reset inputs are active low, with a 10k pull-up, 1k in series and a USBLC6 for ESD at each connector.
- Lights: two 74HC595s drive ten AO3400A MOSFETs, one per panel LED. The LEDs are common anode on +5 V.
- Sound: PAM8302A amp into an 8 ohm speaker on J8.

## Connectors

| Ref | Use | Pins |
|---|---|---|
| J1 | Panel lights, JST XH 12-pin | 1 and 12: +5V (LED anodes). 2-6: Team 1 red, players 1-5. 7-11: Team 2 green, players 1-5 |
| J3 | USB-C, 5 V power in (back of the box) | |
| J4 | USB-C, data and power | |
| J5 | Team 2 buttons, JST XH 6-pin | 1-5: players 1-5. 6: GND |
| J6 | Team 1 buttons, JST XH 6-pin | 1-5: players 1-5. 6: GND |
| J7 | Moderator reset, JST XH 2-pin (jack on the front of the box) | 1: GND (sleeve). 2: switch (tip) |
| J8 | Speaker, JST XH 2-pin | 1: +. 2: - |

GPIO: players 1-10 on 4-13, reset 14, shift register data/clock/latch 15/16/17, output enable 21, speaker PWM 18,
amp shutdown 38, USB D-/D+ 19/20.

## Files

- `buzzer.kicad_pro`, `buzzer.kicad_sch`, `buzzer.kicad_pcb`: the KiCad 10 project. KiCad 9 can't open it.
- `exports/`: Gerber and drill zip, BOM and CPL for JLCPCB, plus the schematic PDF, netlist, renders and the
  ERC/DRC reports.
- `docs/RevA_review_calcs.md`: my notes on LED current, the power budget, the speaker and the antenna.

## Ordering

Upload `buzzer_RevA_gerbers_drill.zip`, then the BOM and CPL for top-side assembly. In JLCPCB's placement preview,
check that the diodes, ICs and MOSFETs face the right way before paying. The cathode band on D1, D2, D11 and D12 is
on the left, and pin 1 on each IC lines up with its pin 1 mark on the silkscreen.

Power the box from a USB-C charger rated 2 A or more on J3. A laptop port browns out when the speaker beeps loud.

(c) 2026 Yuva Gade
