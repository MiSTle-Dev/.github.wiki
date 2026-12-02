# NanoMig - Amiga 500/1200 Core

The NanoMig is an implementation of the Commordore Amiga:

  - Chipsets: OCS, ECS and AGA
  - CPU: 68000, 68010 and 68020
  - 0.5 - 2MB chip RAM
  - 0 - 1.5MB slow RAM
  - fast RAM
    - max. size depends on FPGA and/or installed RAM
  - ...



## ROMs

Part of the Commodore Amiga's operating system resided in a ROM chip. This part was
called the Kickstart ROM. Early versions like the Amiga 1000 and the Amiga 500 came
with 256kBytes ROM, later versions were 512kBytes in size.

Since the ROM is too big to fit inside the FPGA, it is placed in unused space inside
the FPGAs boot flash memory. The default location for the kickstart ROM inside that
flash is 0x400000. This address may vary for different FPGA versions and different
kickstart versions. Read [here](FlashingRoms.md) for more informantion on flashing
ROM images.

# Releases and nightly builds

TODO: Link to the releases and the nightly builds ...

## Variants

Some FPGAs are too small to hold all possible features. Thus the NanoMig comes
in different variants for the various boards.

These variants e.g. include:

  - ```nanomig_tang_nano20k_aga.fs``` is the main variant for the Tang Nano 20k
    FPGA. It supports the 68000 CPU and the ECS/OCS chipsets for Amiga 500
    compatibility as well as the 68020 CPU and the AGA chipset of the Amiga 1200.
    Since space is very restricted, the CPU is not cycle/timing exact.

  - ```nanomig_tang_nano20k.fs``` is the cycle exact Amiga-500-only variant
    for the Tang Nano 20k. This variant does not include the 68020+AGA required
    by the Amiga 1200. Instead it includes an exact replicy of the 68000 CPU
    for a genuine Amiga 500 experience with maximum compatibility.

There are LCD variants if this core which can be used with an 5 or 7 inch RGB
LCD. On some boards this functionality physically overlaps with e.g. the HDMI
capability making requiring seperate setups and core varaints for either
HDMI and/or LCD usage.

Some bigger and more advanced FPGAs can hold all features at once and support
all CPU variants and simultaneous LCD and HDMI.
