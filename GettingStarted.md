# Getting started with the MiSTle FPGA retro framework

To get started with the MiSTle project in order to have some
cheap FPGA retro gaming fun you need a few things:

  - [FPGA Board](Boards)
  - [Retro core](Cores)
  - [Companion firmware](Companion)

The [FPGA Board](Boards) is the hardware you'll be running the MiSTle project
on. The [retro core](Cores) is the hardware description of the retro device
like e.g. a Commodore Amiga, you want to run. The [Companion firmware](Companion)
is a additional code that is executed by a seperate MCU to assist with
modern peripherals like USB keyboards and SD cards which the retro
systems themselves usually cannot deal with. All three parts are
required for a fully working MiSTle setup.

You'll probably also need a few [off-the-shelf components](Peripherals) to use the MiSTle
setup:

   - A [USB keyboard and mouse](Peripherals_USB.md)
   - A [USB hub](Peripherals_USB.md)
   - A joystick (either USB or on some setups a [classic DB9 joystick](Peripherals_ClassicJoysticks.md))
   - An SD card (usually a few Gigabytes are more than sufficient, some
     big retro games collections will require 16 Gigabytes and more)

# Troubleshooting

if you are having trouble getting your MiSTle setup to work the
[troubleshooting guide may be helpful](Troubleshooting).