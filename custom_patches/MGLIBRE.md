# MG Libre in Loop (branch `mglibre`)

Loop with the FreeStyle Libre 3 / 3 Plus CGM (LibreLoop, see LIBRE3.md) plus the extras of the
MG Libre Reader app, from `custom_patches/mglibre_in_loop.patch` (applied after
`libreloop_loop3.patch`).

In Loop › Settings › CGM (shown as "MG Libre · FreeStyle Libre 3 / 3+"), section **MG Libre**:

- **Actions**: large buttons: Replace sensor, Recover existing sensor (with its Receiver ID),
  Hand the sensor to MG Libre Reader / Take it back, Reconnect now, Upload now, Snooze alarms,
  Copy the Bluetooth log, Delete sensor.
- **Sensor history**: every sensor read in Loop: started, ended, how, time worn, log.
- **Extra upload sites**: up to 2 Nightscout-style sites (Nightscout, bg.inforap.com), sent
  directly by the reader, separately from Loop's own services: every reading (1 a minute),
  the last 24 h when turned on, catch-up after an outage, Sensor Start and Sensor Stop.
- **Alarms**: urgent low, low, high, no reading (phone notifications from Loop).

Also: connect requests are rate-limited with a 2–60 s backoff after a failed connect (the
"Device is invalid" loop that crashed MG Libre Reader 0.1.7).

## Moving the sensor between MG Libre Reader and Loop

- MG Libre Reader → Loop: in MG Libre Reader, Actions › Transfer sensor (note the Receiver ID).
  In Loop: add the CGM "MG Libre · FreeStyle Libre 3 / 3+" (or Actions › Recover existing sensor),
  choose Recover, enter that Receiver ID, scan the sensor. Set Loop's CGM to it.
- Loop → MG Libre Reader: Actions › Hand the sensor to MG Libre Reader, then in MG Libre Reader:
  Actions › Recover existing sensor with Loop's Receiver ID (shown in Actions). Switch Loop's
  glucose source back to the Nightscout CGM if Loop should keep looping.

## Build

Actions › 4. Build Loop Manual › branch `mglibre`. Compile check (unsigned): "Libre 3 compile
check" runs on each push to `mglibre`.
