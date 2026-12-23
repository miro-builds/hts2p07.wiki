Steps 1 and 2 of the [setup guide](Setup-guide).

## 1. Check the board

- P07 board "1560" (02D01560) **with** the M66201 second CPU next to the 66207. This is the
  board hts2p07 is made for.
- P07 variants without the M66201 run P28-style code and do not need this conversion.
- Bench-validated on a P07-G02 (66207 marked 316). The G01 (marked 252) was used for the code
  analysis. The P1G belongs to the same family but has not been tested yet.

## 2. Chip the board

As for a P28, plus the points the PGMFI community found on the P07:

| Part | Where | Note |
|---|---|---|
| 28-pin socket | IC3 | |
| 74HC373 | IC4 | |
| Jumper | J1 | |
| 0.1 µF capacitors | C51 and C52, solder side | |
| 1 kΩ resistor | R57, solder side | |
| 2SC2240 transistor (according to the forum) | **Q37** | Alternator control. Missing on some boards: the known cause of a solid check engine light |
| 27C256 EPROM, **150 ns or faster** | in the socket | P07s have been reported going into limp mode with 200 ns parts. An emulator works as well |

---

Next: [Convert the tune](Convert-the-tune)
