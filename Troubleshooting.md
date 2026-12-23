## On the car or the bench

| Symptom | Likely cause | What to do |
|---|---|---|
| Pump runs all the time, A/C engages at start, flat engine | Unconverted image, or the original file uploaded from HTS | Convert with hts2p07 and open only the `_P07.bin` in HTS |
| Solid check engine light from start | Q37 missing, or incomplete chipping | Fit Q37; check J1, the socket, the 74HC373, C51/C52/R57 ([Chip the board](Prepare-the-board#2-chip-the-board)) |
| Hard start, limp mode | EPROM too slow | 27C256 at 150 ns or faster |
| Wideband value frozen in the datalog | Wrong input selected, or no analog ground | O2 Input = EGR (d12); controller ground on D21 or D22 ([Wideband on D12](Wideband-on-D12)) |
| D10 (ELD) reads 0 V; flex fuel or knock input on D10 dead | Tune converted with an earlier private build of hts2p07 (layout v2) | Drop it on this version: it is brought up to date |
| Pin A6 on at key-on, blinking for about 10 s after the start, then on, whatever the O2 heater setting | On a P07 the HTS program does not drive A6 (most likely the stock LAF heater, run by the second CPU) | Nothing to change in the tune; do not use A6 as an output |

## Refused files

When hts2p07 refuses a file, nothing is written and the window gives the reason:

| The window says | Cause | What to do |
|---|---|---|
| The file has ... bytes | Not a 32 KB ROM image | Choose the `.bin` that HTS 2.22 saved |
| No HTS signature | Not a ROM made by HTS | Same |
| This ROM is on baserom v... | Another baserom than v1.15 | Start from a v1.15 basemap and carry the tune over |
| The program at 0x... is not the one of HTS 2.22 baserom v1.15 | The ROM carries the version number 1.15, but its program is not the one of HTS 2.22 | Start again from a clean v1.15 basemap and carry the tune over |
| At 0x... the ROM holds ... | One of the places to patch was already changed by another tool | Same |

## Still stuck?

[Open an issue](https://github.com/miro-builds/hts2p07/issues) with:

- the hts2p07 version (in the window title), the board code (for example P07-G02) and the 66207
  mask if you know it;
- the `_P07.bin.report.txt` file, or the message of the window if the ROM was refused;
- what you expected and what happened.

Do not post a ROM that is not yours: the report is usually enough.
