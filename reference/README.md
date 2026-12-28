# River reference projects

Download one ZIP per project and extract it to its own folder. Open the project's .rPrj file, or a workspace's .rWork file, in River 0.1.0 or later. Each archive includes the libraries and models used by the project.

- [555 LED flasher](flasher-555.zip)
- [ATmega328P board](avr328-board.zip)
- [ESP32-S3 sensor board](esp32s3-board.zip)
- [Thermal power board](thermal-power-board.zip): a power board set up for River's thermal analysis (power, mounts, power nets)
- [Power switch and 5 V supply](power-switch.zip): parts simulated at the temperatures they reach on the board. The temperatures in its report need River 0.1.3; earlier versions open the project and simulate without the temperature feedback
- [Main board and daughter board](stack.zip): a workspace of two boards stacked on a header and four M3 joints. The analysis of the heat between the two boards needs River 0.1.3; earlier versions open the workspace without it
- [Split-flap display](splitflap.zip): a workspace of five boards from three projects, the electronics of the open source [splitflap](https://github.com/scottbez1/splitflap) by Scott Bezek and contributors (Apache-2.0), imported from KiCad; changes are listed in its README
- [RC low-pass filter](sim-rc-filter.zip)
- [0-9 counter](sim-counter.zip): a TLC555 and a CD4026B that count on a 7-segment display on the sheet (Simulate > Live). Needs River 0.1.3
- [Common-emitter amplifier](sim-ce-amplifier.zip)
- [Audio power amplifier](sim-audio-amplifier.zip)

See the [River examples guide](https://github.com/rivermicro/river/blob/main/doc/examples.md) for project descriptions and build instructions.
