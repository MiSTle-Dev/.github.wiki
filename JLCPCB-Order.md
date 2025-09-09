# Ordering from JLCPCB

Setting up a MiSTle project usually requires several hardware
components to be wired together and used in conjunction. The typical
setup consists of a Microcontroller based components like the
Raspberry Pi Pico and an FPGA board like the Tang Nano 20k. Both can
be connected using breadboards and jumper wires. The details are
usually explained in the FPGA Companion repository for for the
different microcontrollers like e.g.  the [Raspberry Pi
Pico](https://github.com/MiSTle-Dev/FPGA-Companion/tree/main/src/rp2040).
However, these setups can be somewhat unreliable and once they get
more complex they get difficult to maintain.

To solve that problem, the MiSTle project provides designs for various
several hardware setups. These setups are usually built around a custom
printed curcuit board (PCB) which is to be populated with electronic
components as well as connectors to connect the aforementioned
Raspberry Pi Pico, Tang Nano 20k and similar. Some designs try to
avoid these seperate boards and try to combine as many components
onto the board as possible.

## Schematics

The details for most of the custom hardware designs can be found
in the [MiSTle Boards Repository](https://github.com/MiSTle-Dev/Boards).
They are all designed using [KiCad](https://www.kicad.org/) and come
at least with a schematic of the design. The schematics by themselves
are the documentation of the hardware. Usually these schematics
are also available in PDF format so you don't have to install
KiCad just to read them.

![Example schematic](https://github.com/MiSTle-Dev/Boards/blob/main/misteryshield20k/schematic.png)

## PCB Layouts

PCB layouts describe the actual design/layout of the printed
curcuit board. The PCB layout is derived from the schematic
and converts the human readable schematic into a functional
hardware design.

![Example schematic](https://github.com/MiSTle-Dev/Boards/blob/main/misteryshield20k/schematic.png)

# Building a MiSTle hardware design

If you want to build one of the designs yourself then you
have bascially two choices:

  a) Have only the PCB manufactured and do all the soldering
  and assembly yourself my hand
  b) Have the whole device manufactured

The first is usually significantly cheaper but requires
some soldering skills, especially when dealing with fine
pitched SMD components like microcontrollers and FPGAs
directly. This approach is thus mainly suited for simple
carrier boards and the MiSTle shields.

The later approach has been historically very expensive and the
automated production of low quantities and especially single
prototypes was not an option for hobbyists. This has changed with the
arrival of manufacturers like e.g. [JLCPCB](https://jlcpcb.com/) and
[PCBWay](https://www.pcbway.com/). These bring the cost of getting low
volumes produced into areas a hobbyist and a small business can with.

Getting from KiCad design data to the final product being shipped
requires several steps which will be described here.
