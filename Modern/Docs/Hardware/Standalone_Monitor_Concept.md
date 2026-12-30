# SerialComm Future — Standalone Monitor — Preliminary Design Ideas (SM-PD-1.5)

Status: concept only; not an approved implementation or mechanical drawing.

## Purpose
Option B: self-contained Malibu SerialComm instrument, sharing the communications engine, decoding and logging with the computer-based HMI. Preserve the legacy VB6 system and original PIC RTU protocol.

## Front panel
- 5-inch capacitive touchscreen, portrait (90 degrees CCW from landscape); rotate touch coordinates accordingly.
- Four fixed bottom navigation buttons: HOME, DATA, SEND, LOG. No SETUP button.
- Station selector: PWR, DAM, MLK.
- Separate horizontal green backlit 20 x 4 dot-matrix character LCD with recessed black bezel, dedicated to incoming RX and outgoing TX bursts. Hold/truncate preview as needed; retain complete timestamped bursts in logs.
- PWR, RX, TX, ERR indicator LEDs.
- Dark textured enclosure with removable screw-fastened panels.

## HMI
HOME: system and station status. DATA: vertically scrollable decoded telemetry, station selector, stale-data and alarm indications. SEND: prepare and preview authorized protocol messages; explicit transmission action, disabled in passive mode. LOG: historical RX/TX, errors and telemetry. Configuration access location remains undecided.
DAM documented points: dam water level, air breather stack level, spillway overflow, air temperature, water temperature, battery voltage, camera status. Eight configured points per RTU is provisional; verify mapping against historical source. Do not invent the eighth point or assume demo values are live.

## LCD example (20 characters maximum per line)
```text
RX: --
TX: --
RX:000000 TX:000000
ERR:000
```
Serial settings and raw frame format must be verified; no assumption of Modbus or 9600 8N1. Rendering is illustrative and not a literal character-count or mechanical specification.

## Candidate hardware
Raspberry Pi 5 (4 GB), 5-inch DSI capacitive display (exact model TBD), 20 x 4 LCD with appropriate voltage-level interface, isolated RS-232 per modernization requirements (verify actual wiring), local SSD preferred per requirements, active cooling, single external power supply and UPS candidate. Custom 3D-printed enclosure; tentative 4.5 x 7 x 2.5 inches, subject to module dimensions, connector and thermal clearances.

## Development
Bench prototype with simulated serial traffic first. Capture and logging independent of HMI. Auto-start into full-screen application. Validate passive monitoring before any live connection; verify protocol and safety independently before enabling active polling or remote controls. No live commands authorized by this concept.

## References
- [HMI requirements](../HMI/README.md)
- [Modern requirements](../Requirements/README.md)
- [Historical system narrative](../../../Docs/Historical/Malibu_Hydro_SCADA_Historical_Document.md)

Latest photorealistic concept rendering was generated in the design conversation; PNG attachment not yet committed. No hardware purchased.

## Approved rendering
Approved destination after directory migration: `Future/Docs/Hardware/Images/Standalone_Monitor_PD-1.5.png`. Binary upload and embedding remain pending.
