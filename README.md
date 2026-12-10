# Meadow.Samples

A copy of the Wilderness Labs Meadow sample collection (1,428 files, last pushed 1 Oct 2026), kept in examplesForMeadow as a reference for the ECET 230 Meadow labs. Open `Meadow.Samples.slnx` in Visual Studio 2026, or open a single sample's project.

This is a public repository.

## Folders

| Folder | Samples | Contents |
| --- | --- | --- |
| `Meadow F7/` | 8 groups | Basics: Blinky (C#, F#, VB), Bluetooth (basics, notify, restart), board-specific samples, IO, NTP, network, OS, utilities |
| `Meadow F7 Feather/` | 34 | Projects for the F7 Feather: Bluetooth, EdgeASketch, Frogger, LCD and LED displays, Maple web server, MCP23008 LEDs, Morse code trainer, motion detector, plant and moisture monitors, Rover, RotaryServo, Simon, temperature displays, Wi-Fi clock and weather |
| `ProjectLab/` | 21 | Project Lab board: ambient room monitor, clock face, cellular, Grid-EYE thermal camera, Modbus stepper, moisture meter, Morse code, plant monitor, rotating cube, Simon, touchscreen, water storage monitor, Wi-Fi weather |
| `Meadow.Desktop/` | 19 | Meadow on a PC: Avalonia, Blazor and MAUI hosts, simulated displays and sensors, I2C, SPI displays, serial port, keyboard, HMI views |
| `Meadow.Cloud/` | 8 | OTA updates, health metrics, logging, commands and the API client |
| `Azure/` | 5 | Azure IoT Hub (F7 Feather, Project Lab, Function, web) and a Custom Vision detector |
| `Juego/` | 8 | Games for the Juego handheld: Snake, Tetraminoes, Game of Life, Starfield, Froggit and more |
| `Modbus/` | 6 | Modbus client and server samples, Keller pressure sensor, stepper, Tstat8 |
| `MultiPlatform/` | 5 | Apps that run on several Meadow platforms: ambient monitor, gallery viewer, Blazor, WiFinder, Wi-Fi weather |
| `RaspberryPi/` | 7 | Meadow on a Raspberry Pi: Blinky, BME280, character display, distance meter, ST7789, Wi-Fi |
| `GnssTracker/` | 1 | GNSS tracker connectivity |

Most device samples use the `Meadow.Sdk` project SDK. A few folders have their own `Readme.md` (the Bluetooth samples and the Azure web sample).

## Related ECET 230 examples

`examplesForMeadow/RotaryServo` and `examplesForMeadow/EdgeASketch` are older class copies of samples in `Meadow F7 Feather/`. The Lab 7 firmware is in `examplesForMeadow/meadowBTport` and `examplesForMeadow/MeadowComAndMQTT20261201`.
