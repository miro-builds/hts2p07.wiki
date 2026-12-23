The steps are in the order they are done in the workshop.

| Step | Page |
|---|---|
| 1. Check the board<br>2. Chip the board | [Prepare the board](Prepare-the-board) |
| 3. Prepare the tune in HTS 2.22<br>4. Convert with hts2p07 | [Convert the tune](Convert-the-tune) |
| 5. Wire the wideband controller to D12<br>6. Set HTS up for the wideband | [Wideband on D12](Wideband-on-D12) |
| 7. Load the image, ignition off<br>8. First checks<br>9. Tune live | [First start and live tuning](First-start-and-live-tuning) |

If something does not behave as described: [Troubleshooting](Troubleshooting).

## What you need

- A P07 board **02D01560 with the M66201 second CPU** ([how to recognise it](Prepare-the-board#1-check-the-board)).
- The parts to chip it, and a 27C256 EPROM of 150 ns or faster, or an emulator.
- HTS 2.22, with a basemap created from baserom v1.15.
- [`hts2p07.exe`](https://github.com/miro-builds/hts2p07/releases/latest), on Windows 11 or Windows 10
  version 1803 or later, 64-bit.
- A wideband controller with a 0-5 V analog output, if you want HTS to read the AFR.

## Three rules

1. **Always load the `_P07.bin` file**, never the original one.
2. **Connect nothing to D14.** The wideband controller goes to D12.
3. **Load a new image with the ignition off**, and keep the original file.
