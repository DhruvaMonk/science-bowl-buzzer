# Rev A review notes

Checks I did before ordering Rev A (December 2026). Anything marked "not confirmed" I couldn't check against a
datasheet or the LCSC page.

## Datasheets used

- Diodes AP2112 (DS39724 Rev 2-2): SOT25 pins 1 VIN, 2 GND, 3 EN. EN high 1.5-6.0 V. Dropout 250 mV typ, 400 mV max
  at 600 mA. 184 C/W.
- Diodes PAM8302A (DS41333 Rev 6-2): VDD 2.0-5.5 V. At 5 V and 10% THD, 2.5 W into 4 ohm or 1.3 W into 8 ohm.
  85% efficiency min. Internal RF 150k, RI 10k. SD low = shutdown. 1 uF at VDD plus at least 10 uF bulk. 180 C/W
  (MSOP-8).
- TI ULN2003A (SLRS027T, section 5.6): VCE(sat) 0.9 V typ, 1.1 V max at 100 mA. This is why it got replaced.
- Espressif ESP32-S3 Hardware Design Guidelines: supply 500 mA or more, EN 10k / 1 uF, USB D-/D+ on GPIO19/20 with
  22-33 ohm series resistors near the chip, antenna at the board edge or over a cut-out, 15 mm clear around the
  antenna inside the case.
- LC-LED product pages (items 178 and 181): 810JPF2D red, Vf 1.9 V typ / 2.6 V max, 6,700 mcd. 810TG2D green,
  Vf 3.0 V typ / 4.0 V max, 2,400 mcd ("3.3 V for optimal intensity"). Both 30 mA max DC.
- LCSC / JLCPCB part pages for every line in the BOM.

## Lid LEDs: MOSFETs instead of the ULN2003A

The ULN2003A drops about 0.9 V. After the OR-ing Schottky the LED anodes are at about 4.6 V, so a green 810TG2D
(Vf 3.0 typ, 4.0 max) only had about 0.7 V left for its resistor. Green current came out anywhere from 0 to 29 mA,
so some greens would have been dim or dark.

So U6/U7 are gone. Q1-Q10 are AO3400A (C20917, Basic, 48 mOhm at Vgs 2.5 V), one per LED, driven straight from the
74HC595 outputs at 3.3 V. R47-R56 (100k, C25741) pull the gates down so the LEDs stay off while SR_OE holds the
'595 outputs off at boot. The ULN2003A did that internally. Red resistors are 120 ohm 0805 (C17437, Basic) and green
are 68 ohm 0603 (C27592, Extended; there's no Basic 68 ohm). Firmware doesn't change: same '595 bits, high = on.

LED current, 30 mA max:

| | Vf | low USB (4.25 V) | typ (4.60 V) | high (4.95 V) |
|---|---|---|---|---|
| Red, 120 ohm | 1.9 V typ | 19.6 mA | 22.5 mA | 25.4 mA |
| Red, 120 ohm | 2.6 V max | 13.8 mA | 16.7 mA | 19.6 mA |
| Green, 68 ohm | 3.0 V typ | 18.4 mA | 23.5 mA | 28.7 mA |
| Green, 68 ohm | 3.3 V ("optimal") | 14.0 mA | 19.1 mA | 24.3 mA |
| Green, 68 ohm | 4.0 V max | 3.7 mA | 8.8 mA | 14.0 mA |

With the ULN2003A and 47 ohm, a typical green got 2-29 mA, and 0 mA on low USB once Vf hit 3.2 V.
Worst-case resistor power: red 78 mW (62% of 125 mW), green 56 mW (56% of 100 mW).
A green LED right at its 4.0 V maximum will still be dim on 5 V, and no 5 V driver fixes that. Test the greens when
they arrive (5 V through 68 ohm should read about 20 mA) and set aside any really dim ones.

## Power budget (5 V, worst case)

| Load | Current | Where it comes from |
|---|---|---|
| 3.3 V rail through the AP2112 | 0.51 A | Espressif's 500 mA figure + 5 mA of pull-ups (+0.3 mA gate pull-downs) |
| 10 lid LEDs | ~0.29 A max | 10 x 28.7 mA worst case (table above) |
| PAM8302A, 8 ohm, full-scale square beep | 0.74 A | 25 V^2 / 8 ohm = 3.1 W, / 0.85 / 5 V |
| Total | ~1.5 A | |

- D1/D2 are SS34 (3 A, C8678). They were SS14 (1 A), which wasn't enough.
- Use a 5 V USB-C charger rated 2 A or more (3 A is better) on J3. A laptop port (0.5-0.9 A) browns out on loud beeps.
- LDO: 4.18 V minimum input against 3.70 V needed, so 0.48 V of margin. Heat is about +29 C at ~120 mA average and
  about +97 C during 330 mA Wi-Fi bursts, which are short. Keep Wi-Fi traffic bursty.

## Speaker

- 8 ohm, rated 3 W or more, 88 dB/W/m or better. Not 4 ohm: a full-scale square beep would ask for 6.25 W and heat
  the PAM8302A by about +199 C.
- Amp gain is 22.7 dB (150k / (10k + R43 1k)). A 0-3.3 V PWM tone clips to a full 5 V square wave, which is as loud as
  a 5 V bridge amp gets (3.1 W into 8 ohm). There's no hardware volume limit.
- Amp heat with a full square wave into 8 ohm: 0.55 W lost, about +99 C steady state, so keep beeps to 1-2 s.
  Small speakers sound loudest around 2-4 kHz.
- The amp's 5 V comes from J1 pin 1 over a 0.8 mm bottom-layer trace (about 71 mm, 44 mOhm, 30 mV drop at 0.7 A)
  instead of the old 0.3 mm diagonal. The last ~4 mm into U5 pin 6 / C15 / C16 are 0.3-0.4 mm. The J8 traces are
  0.3 mm and carry 0.63 A rms, which is fine.
- Keep the speaker magnet and any metal at least 15 mm (0.6 in) from the antenna end of the board.

### Picking the speaker

| | INGHAi GSPK5010TN-4R3W (C2847982) | INGHAi GSPK5010TN-8R2W (C2847983) | FUET FS50DS0830-H13.3-R24 (C5156355) |
|---|---|---|---|
| Size | 50 mm | 50 mm | 50 mm |
| Impedance / rating | 4 ohm / 3 W | 8 ohm / 2 W | 8 ohm / 3 W rated, 4 W max |
| SPL (datasheet) | 100 dB +-2, conditions not confirmed | 96 dB +-2 (LCSC says 100), conditions not confirmed | 96 dB +-3 at 0.1 m / 0.1 W (~86 dB at 1 W / 1 m) |
| Full-volume square from the PAM8302A at 5 V | ~1.05 A, ~4.4 W into a 3 W speaker, ~0.8 W in the amp: thermal shutdown | ~0.57 A, ~2.6 W into a 2 W speaker | ~0.57 A, ~2.6 W into a 3 W speaker |
| Board 5 V peak (+0.8 A for the rest) | ~1.9 A | ~1.4 A | ~1.4 A |
| Price, 1 / 10 pcs (LCSC) | $0.61 / $0.44 | $1.17 / $0.97 | $1.73 / $1.47 |
| LCSC stock 2026-12-17 | 848 | 31 | 21 (alt: C2690496 FS50DS0830-H12.7, 95 dB, 41 in stock, $2.44 / $2.07) |

The amp numbers assume about 0.45 + 0.30 ohm of output FET resistance in the PAM8302A (from the DS41333 table; the
PDF text came out scrambled, so which row is which is not confirmed) and 180 C/W. The 4 ohm speaker would be at most
about 2.3 dB louder (10 log 4.4/2.6), and only if the amp doesn't shut down. 3 dB is barely noticeable.
Going with C5156355 (8 ohm, 3 W, 50 mm). It's about $5.60 more for 5 boxes and it's hand-wired to J8, so nothing
changes on the board.

## Filters and timing

R43/C12 low-pass at 15.9 kHz. C13 with the internal 10k is a 159 Hz high-pass. EN delay R16 x C5 = 10 ms.

## Before ordering

1. BOM: every part has to show in stock at JLCPCB. On 2026-12-17 all 24 lines were. C96446 (Samsung
   CL10A106MA8NRNC, 10 uF 25 V X5R 0603, Basic) had 5.1 M, so no swap needed. Lowest stock was C51118 AP2112K-3.3
   (U3) at 459 and C158027 B12B-XH (J1) at 4,682. That's enough for 5 boards, but check again at order time.
2. Placement preview: the CPL already has JLCPCB's rotation and centre corrections, and the Gerbers, drill and CPL
   all use the bottom-left corner as origin. Still go through the preview part by part, especially the diodes,
   MOSFETs and connectors.
3. Antenna (checked against the Espressif guide's "Positioning a Module on a Base Board" section): the module's top
   edge is on the board edge (y 50.0). The 6 mm antenna area is over a cut-out with no copper on either layer. The
   nearest copper is 0.76 mm away (GND under the module body) and the nearest part is C6 at 2.8 mm. I widened the
   cut-out on the feed side (pin 40, right) from 5 to 16.4 mm, so it's now 1.56 x 0.24 in (39.5 x 6 mm). Espressif
   would rather have the module in a corner with 15 mm clear on the non-feed side; here the left side only has 5 mm
   because U3/C9 are there. Moving the module means re-doing the layout, so I'm leaving it for Rev A since it only
   has to work across one room. Test Wi-Fi/BLE range on the prototype inside its box.
4. U4 centre pad has 12 GND vias (it had 4). The 8 new ones are just outside the 3x3 pad grid, tented, not in the pad.
5. D3 (TECH PUBLIC USBLC6-2SC6, C2827654): per the TECH PUBLIC datasheet on LCSC, pins 1 and 6 are I/O1, 3 and 4 are
   I/O2, 2 is GND and 5 is VBUS, with 1-6 and 3-4 linked inside. That matches ST DS4260 Rev 7 (fig. 15 and fig. 17).
   The board also ties 1-6 and 3-4 in copper, so D+/D- don't depend on the clone's internal link and D3 only acts as
   a shunt.
