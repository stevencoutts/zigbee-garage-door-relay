# Zigbee garage door relay

An ESP32-C6 and a two-channel relay board that press a garage door opener's up and down buttons over Zigbee. Firmware updates go over Wi-Fi, which is off the rest of the time. It runs ESPHome and is designed for Home Assistant with ZHA. It replaces an older [Raspberry Pi version](https://github.com/stevencoutts/garagedoor).

## Status: untested

- **Firmware:** passes ESPHome 2026.12.3 config validation. It has not been compiled or run on hardware.
- **Wiring:** the relay board connections are read from the maker's photos of the 12 V version, because no datasheet was found, and the maker's general guide seems to disagree. They have not been bench tested.
- **Case:** has not been printed or test-fitted. The relay board's hole positions were measured from photos, so measure your board before printing.
- **Zigbee range:** not tested. [ESPHome's documentation](https://esphome.io/components/zigbee/) says there are reports of ESP32-C6 boards that work only next to the coordinator. Test yours where it will be mounted before you print the case.

This version replaced an ESP32-H2 design, which could only be updated over USB. The last H2 version is in this repository's history.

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
| [ESP32-C6-DevKitM-1-N4](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32c6/esp32-c6-devkitm-1/user_guide.html) | Controller. The similar DevKitC-1 is about 3.5 mm longer and does not fit the case |
| [BC Robotics 2 Channel Isolated Relay Breakout, 5V](https://thepihut.com/products/2-channel-isolated-relay-breakout-5v) | Active-high, accepts 3.3 V triggers |
| Two 10k resistors | Hold the relays off while the ESP32 boots |
| Six female to female jumper wires, 2.54 mm, about 20 cm | Two have one end cut off and stripped |
| Heat-shrink tube, 3 mm | Covers the resistor joints |
| 5 V USB supply, 1 A or more, and USB-C cable | Powers both boards |
| Low-voltage 4-core cable, up to 5.5 mm across | Runs to the opener |
| Two M3 x 12 mm pan head screws | Case lid |
| One cable tie, 2.5 mm wide | Holds the opener cable inside the case |
| Two 4 mm countersunk wall screws and plugs | Fix the case to the wall |
| Zigbee door contact sensor | Separate device, needed only for the Home Assistant cover |

## Wiring

From the maker's photos, the relay board appears to have two separate supplies. The two-way screw terminal powers the relay coils, and the white four-pin plug is the logic side. The maker's [general guide](https://bc-robotics.com/tutorials/getting-started-bc-robotics-relay-breakouts/) seems to disagree: it describes VCC on the plug as the coil supply. So check your board first.

An earlier version of this README put 5V on the white plug and left out the screw terminal. Don't use that wiring.

### Check before connecting 3V3

1. Leave the relay board unpowered, with nothing connected to it.
2. Use a multimeter to test continuity between VCC on the two-way screw terminal and VCC on the white plug.
3. **If they are joined, do not connect 3V3.** The 5 V supply would feed back into the ESP32's 3V3 pin and could damage it. Make the other connections only.
4. If they are not joined, make all the connections below.

### Connections

| ESP32 pin | Relay board |
| --- | --- |
| 5V | VCC on the two-way screw terminal |
| G | GND on the two-way screw terminal |
| 3V3 | VCC on the white plug, only if the check above shows the two VCCs are not joined |
| G | GND on the white plug |
| GPIO2 | 1 on the white plug (up) |
| GPIO3 | 2 on the white plug (down) |

Fit one 10k resistor between GPIO2 and G, and another between GPIO3 and G. Each is a side branch to ground, not in line with the signal wire.

| Relay contacts | Opener |
| --- | --- |
| Relay 1 COM and NO | "Up" button terminals |
| Relay 2 COM and NO | "Down" button terminals |

Using 3V3 for the logic supply is inferred from the board's 3.3 to 24 V logic rating. Bench test it with nothing connected to the opener.

Wire the relay contacts in parallel with the wall button, so the button still works. Use NO, not NC, so a power cut leaves the contact open.

For an active-low relay board, set `active_low` to `"true"`. The 10k resistors to GND are for an active-high board only: on an active-low board they could hold the relays on during boot.

## Behaviour

This is how the firmware is written to behave:

- Turning a switch on closes its relay for 500 ms, then the ESP32 releases it without waiting for Home Assistant. Change `pulse` if your opener misses it.
- Up and down are interlocked, with a 500 ms gap when changing direction.
- Both relays stay off after a power cut.
- The board joins as a Zigbee end device, so it does not repeat for other devices. ESPHome warns that Wi-Fi with a Zigbee router makes the network unstable.
- Wi-Fi is off unless "Firmware update mode" is on, and turns itself off after 15 minutes.
- Both relays are switched off when an update starts.
- After 10 failed starts in a row, it starts in ESPHome's safe mode with Wi-Fi on, so you can load working firmware.
- A quick tap on BOOT turns firmware update mode on. Holding BOOT for 5 seconds makes the board leave the network, ready to pair again.

## Build

1. Install [ESPHome](https://esphome.io/). Next to `garage-door-relay.yaml`, create `secrets.yaml` with your own `wifi_ssid`, `wifi_password` and `ota_key`. Make the key with `openssl rand -base64 32`. Do not commit this file.
2. Flash over USB with no relay board attached: `esphome run garage-door-relay.yaml`. In ZHA, choose **Add device** and wait for three switches: "Door up", "Door down" and "Firmware update mode". Then test the Zigbee link where the board will be mounted, and do one update over Wi-Fi.
3. Do the continuity check in [Wiring](#check-before-connecting-3v3), then wire the relay board and resistors, with nothing connected to the opener. Check that each relay clicks and releases by itself, and that both are never on together.
4. Cut and restore the power several times, then press RESET. If either relay clicks on, fix that before going further.
5. Fix the empty case base to the wall and fit the boards. Isolate the opener, connect the relay contacts, tie the cable to the fin inside the case, close the lid, then restore power.
6. Test up and down while standing by the door.
7. Add `home-assistant-cover.yaml` to your configuration. Correct the switch and sensor names to match yours.

## Updating the firmware

1. Turn on "Firmware update mode" in Home Assistant, or tap BOOT through the PAIR hole.
2. Wait about a minute for the board to join Wi-Fi.
3. Install from ESPHome over the network. The computer running ESPHome must be able to reach the board on TCP port 3232.

Updates are encrypted and need the `ota_key`. Anyone who has that key and access to your Wi-Fi could load their own firmware and open the door, so keep it private. If an update leaves the board unreachable, use the USB cable.

## Printing the case

The case mounts on a wall and measures about 77 x 89 x 33 mm. Two countersunk wall screws are hidden inside, and two recessed screws hold the lid. The opener cable enters through a plain hole and is tied to a fin inside.

Both boards sit in seats held by the lid. To pair again, hold the BOOT button through the PAIR hole for 5 seconds with a thin plastic or wooden stick.

Print the base floor down and the lid outside face down.

Suggested starting settings, not yet tried on a printer:

| Setting | Value |
| --- | --- |
| Material | PETG, about 67 g |
| Nozzle / bed | 235 °C / 75 °C |
| Layer height | 0.2 mm |
| Walls / infill | 4 / 25% |
| Speed | 40 mm/s |
| Supports | None |

Before printing, check that:

- The relay board is 67.3 x 42.1 mm, with mounting holes about 35.6 x 55.1 mm apart. If yours differ by more than 1 mm, the case needs changing first.
- The PAIR hole and USB opening line up with your ESP32 board. Their positions were measured from pictures, so they could be about 0.5 mm out.

## Licence

[MIT](LICENSE)
