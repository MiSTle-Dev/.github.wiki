# MiSTle on Tang Primer 25K

Many MiSTle cores like the [NanoMig](Cores_NanoMig) or the
[MisteryNano](Cores_MisterNano) can be used in the [Tang Primer
25K](https://wiki.sipeed.com/hardware/en/tang/tang-primer-25k/primer-25k.html). This
offers a 10% bigger FPGA than the [Tang Nano 20K](Baords_TangNnao20k)
the MiSTeryNano was initially developed for. Unlike the Tang Nano 20k, the
Tang Primer does not come with an internal SDRAM. Nor does the board
come with HDMI or an SD card slot.

Some SDRAM can be added in the form of the [Tang SDRAM](https://wiki.sipeed.com/hardware/en/tang/tang-PMOD/FPGA_PMOD.html#TANG_SDRAM), HDMI can be added via the [PMOD DVI](https://wiki.sipeed.com/hardware/en/tang/tang-PMOD/FPGA_PMOD.html#PMOD_DVI) and the SD card is installed using the [PMOD TF-CARD](https://wiki.sipeed.com/hardware/en/tang/tang-PMOD/FPGA_PMOD.html#PMOD_TF-CARD). All three add-ons need to carefully be mounted with the SDRAM's "THIS SIDE FACES OUTWARD" pointing to the boards edge. The HDMI needs to be mounted to the leftmost PMOD slot andf the SD card to the rightmost.

The Companion required to control the core is to be mounted in the middle PMOD with e.g. the help of the [M0S PMOD adapter](https://github.com/MiSTle-Dev/Boards/tree/main/m0s_pmod), [Pi-Pico-PMOD](https://github.com/MiSTle-Dev/Boards/tree/main/pipico_pmod) or [Pi-Zero-PMOD](https://github.com/MiSTle-Dev/Boards/tree/main/pizero_pmod).

The whole setup will look like this:
![MiSTeryNano on TP25K](https://github.com/MiSTle-Dev/Boards/blob/main/m0s_pmod/m0s_pmod_tp25k.jpg)

On the software side the setup is very simuilar to the original Tang Nano 20K based solution. The core needs to be built specifically
for the different FPGA of the Tang Primer 25K.

The resulting setup has no spare connectors and thus no MIDI or DB9 retro joystick ports are available.
