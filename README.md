# Zigbee garage door relay

An ESP32-H2 and a two-channel relay board that press a garage door opener's up and down buttons over Zigbee. It runs ESPHome and is designed for Home Assistant with ZHA. It replaces an older [Raspberry Pi version](https://github.com/stevencoutts/garagedoor).

## Status: untested

- **Firmware:** passes ESPHome 2026.12.2 config validation. It has not been compiled or run on hardware.
- **Case:** has not been printed or test-fitted.
- **Relay board position:** the case's clearances and terminal openings are inferred, because no dimensioned drawing was found. Measure your board before printing.

## Safety

- Connect only to low-voltage button terminals. Measure them first. If they carry mains voltage, stop and use an electrician.
- Check that the door reverses when it meets an obstruction before you automate it.
- Bench test with nothing connected to the opener.

## Files

| File | Purpose |
| --- | --- |
| `garage-door-relay.yaml` | ESPHome firmware |
| `home-assistant-cover.yaml` | Home Assistant cover that combines the two switches and a door sensor |
| `case/case-base.stl`, `case/case-lid.stl` | Printable case |
| `case/case-base.3mf`, `case/case-lid.3mf` | The same parts, with wall and infill settings |

## Parts

| Part | Notes |
| --- | --- |
| [ESP32-H2-DevKitM-1-N4S](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32h2/esp32-h2-devkitm-1/user_guide.html) | Controller |
| [BC Robotics 2 Channel Isolated Relay Breakout, 5V](https://thepihut.com/products/2-channel-isolated-relay-breakout-5v) | Active-high, accepts 3.3 V triggers |
| Two 10k resistors | Hold the relays off while the ESP32 boots |
| 5 V USB supply, 1 A or more | Powers both boards |
| Four M3 x 12 mm pan head screws | Case lid |
| One PG7 cable gland | Opener cable |
| Zigbee door contact sensor | Separate device, needed only for the Home Assistant cover |

## Wiring

| From | To |
| --- | --- |
| ESP32 5V | Relay board VCC |
| ESP32 GND | Relay board GND |
| ESP32 GPIO10 | Relay input 1 (up) |
| ESP32 GPIO11 | Relay input 2 (down) |
| 10k resistor | Between input 1 and GND |
| 10k resistor | Between input 2 and GND |
| Relay 1 COM and NO | Opener "up" button terminals |
| Relay 2 COM and NO | Opener "down" button terminals |

Wire the relay contacts in parallel with the wall button, so the button still works. Use NO, not NC, so a power cut leaves the contact open.

For an active-low relay board, set `active_low` to `"true"`. The 10k resistors to GND are for an active-high board only: on an active-low board they could hold the relays on during boot.

## Behaviour

This is how the firmware is written to behave:

- Turning a switch on closes its relay for 500 ms, then the ESP32 releases it without waiting for Home Assistant. Change `pulse` if your opener misses it.
- Up and down are interlocked, with a 500 ms gap when changing direction.
- Both relays stay off after a power cut.
- The board also acts as a Zigbee router.
- Holding BOOT for 5 seconds makes it leave the network, ready to pair again.

## Build

1. Install [ESPHome](https://esphome.io/), then flash over USB with no relay board attached: `esphome run garage-door-relay.yaml`
2. In ZHA, choose **Add device** and wait for two switches, "Door up" and "Door down".
3. Attach the relay board and resistors only. Check that each relay clicks and releases by itself, and that both are never on together.
4. Cut and restore the power several times, then press RESET. If either relay clicks on, fix that before going further.
5. Isolate the opener, connect the relay contacts, then restore power.
6. Test up and down while standing by the door.
7. Add `home-assistant-cover.yaml` to your configuration. Correct the switch and sensor names to match yours.

The ESP32-H2 has no Wi-Fi, so later firmware changes need a USB cable.

## Printing the case

The case mounts on a wall and measures about 129 x 109 x 38 mm, including the screw ears. Both boards sit in seats held by the lid, and a small PAIR hole reaches the BOOT button.

Suggested starting settings, not yet tried on a printer:

| Setting | Value |
| --- | --- |
| Material | PETG, about 115 g |
| Nozzle / bed | 235 °C / 75 °C |
| Layer height | 0.2 mm |
| Walls / infill | 4 / 25% |
| Speed | 40 mm/s |
| Supports | None |

Before printing, check that:

- The relay board is 67.3 x 42.1 mm, with about 6 mm clear at each corner, top and bottom.
- The PAIR hole and USB opening line up with your ESP32 board. Their positions were measured from pictures, so they could be about 0.5 mm out.

## Licence

[MIT](LICENSE)
