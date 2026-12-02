# Troubleshooting

Your MiSTle setup does not work? These steps may help to find the issue.

## 1. Does the display receive a signal?

Required:

- [FPGA Board](Boards) flashed with a [core](Cores)
- A HDMI display

With the core correctly installed many boards will display an
all-black 60Hz scan doubled video signal and the HDMI screen should be
able to sync to it. This is e.g. true for the [Atari ST](Cores_MisterNano) and the
[NanoMig](Cores_NanoMig) cores.

Many screens have some kind of "menu" or "info" button and will tell the mode
they are seeing.

If this is "720x480@60Hz", "720x576@50Hz" or similar, then the core
has correctly been flashed onto the board and the video part of the
chipset is working properly.

However, many screens (especially TVs) are quite picky regarding the
signals. Thus a screen not accepting the HDMI video doesn't necessarily
mean that the FPGA isn't working. It may also be the case that tge
screen isn't accepting the video signal.

## 2. Does the Core boot?

Some simpler cores include system ROMs and do boot into some basic
screen or the like. The more complex cores may need a
[rom image stored in flash](Cores_ROMs) to do more than a black screen.

Additionally required:

- A properly installed ROM

If step 1 works and at least one commonly used ROM image
(for the Atari ST e.g. a german TOS 1.04 as this has been tested most)
has been flashed to the correct flash address then many cores will
boot into some splash screen (e.g. Amiga/NanoMig) or even to the
desktop (e.g. MisteryNano/AtariST).

## 3. Does the Compnaion work?

Additionally required:

- A [Companion MCU](Companion) flashed with the firmware and
  connected correctly to the FPGA Board

If step 2 works and a working Compnaion is conncted, then the
Companion will detect the presence of the FPGA and on most cores will
instruct it to switch the built-in RGB LED to blue and later to green
or red. Such a LED is present on many boards like the [Tang Nano
20k](Boards_TangNano20k).

If the RGB LED lights up green, red or blue, then the Companion is
properly flashed and most of the connections between the Companion and
the FPGA are fine.

## 3. Does the SD card work?

Additionally required:

- A formatted SD card inserted in the FPGA Board

If A SD card is inserted then the LED (if present) should light up
blue and then green or even immediately green. Then the Companion and
the FPGA are working properly an the SD card is detected. If it lights
up red, then the initialization of the SD card failed. Please try a
different SD card, preferrably 8, 16 or 32 GB in size and FAT32
formatted.

## 4. Does USB host work?

Additionally required:

- A USB mouse, keyboard or combo device
- For some boards a USB C-to USB-A adapter

If the SD card is detected correctly and a USB mouse or keyboard is
connected using a matching adapter, then some boards like the
MiSTeryShield two additional LEDs should light up.

If a USB keyboard is connected and detected the OSD can be opened via
F12 and the cores menu should be displayed.



