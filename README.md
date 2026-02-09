# OnStep Smart Web Server (Fork)
This is a fork of the WiFi and Ethernet web server for OnStep, also known as the "SWS".
The SWS enables OnStep to be controlled from a website and/or by passing commands over IP.
The SWS is known to work from personal computers (using a web browser, ASCOM, or INDI), phones (Android and iOS), tablets, and the wireless Smart Hand Controller.

**Upstream Repository:** [hjd1964/SmartWebServer](https://github.com/hjd1964/SmartWebServer)

## Fork Modifications

### Fork Mount Horizon Limits
- **Removed restrictive horizon limit validation** for fork mounts to allow full ±90° range
- **Updated UI guidance** to reflect the proper ±90° horizon limit range for fork mounts
- Fork mounts can now be configured with appropriate horizon limits without artificial restrictions

### WiFi Connection Status Beeps
- **Added audible feedback** for WiFi connection status via OnStepX buzzer
- **3 short beeps (250ms each):** Successfully connected as a station (STA) to an access point
- **1 long beep (1000ms) + 2 short beeps (250ms each):** Failed to connect to AP, now running in AP mode
- Helps distinguish between successful STA connection and AP fallback mode without checking logs

## Optionally, the SWS can also provide:
Support for encoders where it integrates tightly with OnStep; or if not using Encoders, OnStepX can use those four connections (pins) as general purpose I/O.
There is also support for using the "ACGAM R1 Bluetooth 4.0 Wireless Gamepad" over Bluetooth LE which you can read about here:
https://onstep.groups.io/g/main/wiki/26762

## Flashing The Smart Web Server
The exact flashing procedure depends on which device you will be using.  You can find instructions for setting up the SWS in its Wiki here:
https://onstep.groups.io/g/main/wiki/26881

## License
The Smart Web Server is open source free software, licensed under the GPL.

See [LICENSE.txt](./LICENSE.txt) file.

## Authors
**Primary Author:** [Howard Dutton](http://www.stellarjourney.com)

**Fork Modifications:** Vincent J. Geisler
- Fork mount horizon limit improvements
- WiFi connection status beep patterns
