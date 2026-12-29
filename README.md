# NOMAD — Autonomous VARA-Compatible & Data2G TNC for LiNK-500MP

**NOMAD** (` since v4.0.0`) is a turnkey, standalone digital sound-modem firmware that combines various wave-forms (modulations) in a single hardware unit. Designed for the **Teensy RPR** board inside the **[LiNK-500MP](https://diy599.net/products/link500mp-tnc)** interface (for **Lab599 Discovery TX-500 / TX-500MP**, tested and compatible with **Mark 1** and **Mark 3**), it turns your interface into an autonomous TNC — with zero hardware modifications.

Want to build your own hardware? You can build a compatible Teensy RPR board using the open hardware design here: [HardLabs RobustRobby / TeensyRPR](https://www.hardlabs.io/boards/robustrobby--rpr-tnc--teensyrpr).

---

## Why a Hardware TNC Instead of a Software Modem?

- **Single USB Cable & Native RNDIS**: Plug in one USB cable and NOMAD appears as a high-speed USB Ethernet (**RNDIS**) network adapter (`192.168.7.2`) — no virtual audio cables, no OS soundcard mixer surprises, and no audio sample-rate drift.
- **Zero Host DSP Load**: All modulation, demodulation, FEC decoding, and ARQ timing run deterministically on the Teensy 4.0 @ 600 MHz, freeing your PC, tablet, or phone.
- **Field & Standalone Ready**: Works even without a host computer for Beacons, Info messages, RF ping, Find Target Call, heard-station logging, and onboard Flash BBS.

---

## Repurposing LiNK-500MP / Teensy RPR

The **LiNK-500MP** (compatible with **Mark 1** and **Mark 3**) houses two independent processors connected via an internal USB 2.0 High-Speed hub:
- **CAT Controller** (`ATmega328PB` / `CP2102`) dedicated to radio CAT control.
- **Teensy RPR** (`Teensy 4.0` ARM Cortex-M7 @ 600 MHz + `NXP SGTL5000` 24-bit stereo audio codec + hardware PTT) wired directly to the transceiver's audio lines.

By flashing **NOMAD** onto the Teensy RPR, the LiNK-500MP becomes a self-contained, multi-mode digital TNC with full hardware PTT and calibrated audio levels saved in EEPROM.

---


- **Adrian — YO3HJV**
- **Robert — YO3ZRO**
