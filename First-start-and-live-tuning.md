Steps 7 to 9 of the [setup guide](Setup-guide).

## 7. Load the image, ignition off

- EPROM: burn the `_P07.bin` file.
- Emulator: open the `_P07.bin` in HTS and upload it.
- Never upload the original, unconverted file. When in doubt, drop it on hts2p07 again: an
  already converted file is reported as "Already converted".

## 8. First checks

| When | What you should see |
|---|---|
| Ignition on | The fuel pump primes, then stops. The check engine light comes on |
| Start | The light goes out and the idle is normal |
| A/C | The compressor engages only on request |
| VTEC | Engages at the conditions set in HTS |
| Datalog | The wideband value follows the controller |

Anything else: [Troubleshooting](Troubleshooting).

## 9. Tune live

Once the tune is converted, work in HTS 2.22 as on a P28: edits with the engine running, saves,
uploads. HTS keeps the patch on every save and every upload. Go through hts2p07 again only for a
new tune started from an unconverted file.

---

Previous: [Wideband on D12](Wideband-on-D12) · Next: [Troubleshooting](Troubleshooting)
