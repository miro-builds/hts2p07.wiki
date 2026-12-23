Steps 5 and 6 of the [setup guide](Setup-guide).

## 5. Wire the wideband controller to D12

| Controller wire | Goes to |
|---|---|
| 0-5 V analog output | **D12** on the ECU's D connector |
| Analog ground | **D21 or D22**, the ECU sensor grounds, not an engine ground |
| Power and power ground | As the controller's manual says |

![The three OBD1 ECU plugs seen from the wire side, latches on top. On plug D: D12 takes the wideband signal, D21 or D22 the analog ground, D14 stays unconnected.](images/wideband-obd1-pinout.svg)

- Unplug the stock LAF sensor. The controller's sensor takes its place.
- If the D12 cavity of the harness is empty, add a terminal.

> **Do not connect anything to D14.** On the P07, D14 is the pump line of the LAF sensor, driven by
> the second CPU. It does not reach the main CPU: HTS would not see it, and the controller output
> would be tied to that circuit.

## 6. Set HTS up for the wideband

- **O2 Input > EGR (d12)**. This choice is built into HTS.
- Set the voltage-to-AFR conversion to the controller's output scale.

hts2p07 warns when O2 Input is set to anything else.

## Pins to know

| Pin | On a P28 | On a converted P07 |
|---|---|---|
| D12 | EGR lift | Wideband controller, with O2 Input = EGR (d12) |
| D14 | O2 sensor | Pump line of the stock LAF sensor: leave it alone |
| D10 | ELD | ELD, read by HTS as on a P28 once the tune is converted |
| A6 | O2 heater | Not driven by the HTS program, most likely the stock LAF heater: do not use it as an output |

---

Previous: [Convert the tune](Convert-the-tune) · Next: [First start and live tuning](First-start-and-live-tuning)
