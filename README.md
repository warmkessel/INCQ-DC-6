# INCQ-DC-6

A six-channel ESP32 relay controller for the INCQ ecosystem. Intended to augment existing camper switches and control appropriate electrical loads locally or remotely, standalone or paired with INCQ Camp.

**Status:** Design baseline; no firmware or hardware validation has been completed in this repository.

## Primary hardware

[Waveshare ESP32-S3-Relay-6CH](https://www.waveshare.com/product/iot-communication/esp32-s3-relay-6ch.htm), with Wi-Fi, Bluetooth, isolated RS485 and a Pico-compatible expansion interface. Hardware profiles keep the application independent of the board revision.

## Features

- Six independently configurable outputs; short aliases, groups, local/manual control where compatible, and clear status.
- MQTT configuration/control and secured HTTP GET/SET plus compact command syntax.
- Standalone password/credential provisioning and secure pairing with Camp.
- Remote Meshtastic and MeshCore access through the INCQ mesh gateway.
- Device status and help, optional temperature/environmental inputs, and potential thermostat equipment integration.
- Local operation, defined power-up/failure behavior and protection against duplicate commands.
- Optional sensor/fault events for common notification routing (email first).

## Dependencies and documentation

- [INCQ-ESP32-Common](https://github.com/warmkessel/INCQ-ESP32-Common): shared components and normative protocol.
- [INCQ Thermostat](https://github.com/warmkessel/INCQ-Thermostat): optional climate equipment integration.
- [Detailed DC-6 design and requirements](docs/DESIGN.md): electrical constraints, control model, commands, configuration, safety, tests and delivery plan.

## Planned layout

~~~
firmware/
  main/
  components/
    relay_controller/ input_controller/ automation/
    relay_commands/ sensor_adapters/ board_driver/
  boards/
integrations/camp/
protocol/
tests/
docs/
~~~

The relay module is not itself an HVAC safety controller. Appropriately rated interfaces, fusing and manufacturer protections are required. Do not assume an original physical switch can be preserved by placing a relay across it without inspecting the circuit.
