Steps 3 and 4 of the [setup guide](Setup-guide).

## 3. Prepare the tune in HTS 2.22

- Basemap created from **baserom v1.15** ("Honda Tuning Suite Main Baserom"), P28 base.
- O2 heater: disabled. The wideband controller heats its own sensor.
- Do not set any output list (General Purpose Output, Fan Control...) to the O2 Heater output
  (A6): on a P07 / P1G the HTS program does not drive that pin.
- Save the `.bin`.

## 4. Convert with hts2p07

1. Start `hts2p07.exe` and drop the `.bin` on the window.
2. Check what the window says (see below).
3. Click **Convert for P07 / P1G**.

It writes `my-tune_P07.bin` and its `.report.txt` next to the original, which is never modified.

If `my-tune_P07.bin` already exists, hts2p07 asks before replacing it. If you tuned that file in
HTS 2.22 since the last conversion, replacing it loses that work: choose **Save as…** instead.

### What the window says

| Message | Meaning | What to do |
|---|---|---|
| Ready to convert | HTS 2.22 baserom v1.15 ROM, program as expected | Convert it |
| Already converted | The ROM already runs on a P07 / P1G | Open it in HTS 2.22 and tune |
| Converted by an earlier hts2p07 | Converted with an earlier private build of hts2p07 | Click **Bring up to date**, then reload the file in HTS 2.22. The result is the same as a direct conversion |
| This file cannot be converted | Not an HTS 2.22 baserom v1.15 ROM, or its program was changed by another tool. The reason is given, and nothing is written | See [Refused files](Troubleshooting#refused-files) |

The window also warns about anything to check, such as an O2 Input other than EGR (d12): see
[Wideband on D12](Wideband-on-D12).

---

Previous: [Prepare the board](Prepare-the-board) · Next: [Wideband on D12](Wideband-on-D12)
