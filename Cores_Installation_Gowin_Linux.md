# Core installation on Gowin FPGAs using a Linux PC

Most MiSTle setups use Gowin FPGAs. These include all the Tang boards as well as the
MiSTle custom boards.

## Using openFPGALoader

Using [openFPGAloader](https://github.com/trabucayre/openFPGALoader) to install a core is rather simple. The software
should auto detect your FPGA:

```
$ openFPGALoader --detect
No cable or board specified: using direct ft2232 interface
Jtag frequency : requested 6.00MHz    -> real 6.00MHz   
index 0:
        idcode 0x81b
        manufacturer Gowin
        family GW2A
        model  GW2A(R)-18(C)
        irlength 8
```

In this case it has detected the GW2AR-LV18 used on the Tang Nano 20k or the MiSTle Mini20k.

## Step 1: Flashing a core itself

The Gowin cores are usually named [```*.fs```](https://github.com/MiSTle-Dev/NanoMig/releases). E.g.
the NanoMig Amiga AGA core for the Tang Nano 20k can be flashed like so:

```
 openFPGALoader -f impl/pnr/nanomig_tang_nano20k_aga.fs 
write to flash
No cable or board specified: using direct ft2232 interface
Jtag frequency : requested 6.00MHz    -> real 6.00MHz   
Parse file Parse impl/pnr/nanomig_tang_nano20k_aga.fs: 
Done
DONE
after program flash: displayReadReg 00006020
        Memory Erase
        Done Final
        Security Final
Erase SRAM DONE
Jtag probe limited to 6000000 Hz
Jtag frequency : requested 10.00MHz   -> real 6.00MHz   
JEDEC ID: 0xef4017
Detected: Winbond W25Q64 128 sectors size: 64Mb
JEDEC ID: 0xef4017
Detected: Winbond W25Q64 128 sectors size: 64Mb
RDSR : 0x00
WIP  : 0
WEL  : 0
BP   : 0
TB   : 0
SRWD : 0
00000000 00000000 00000000 00
start addr: 00000000, end_addr: 000de000
Erasing: [==================================================] 100.00%
Done
Writing: [==================================================] 100.00%
Done
```

## Step 2: Installation of ROM image(s)

Many cores like the NanoMig/Amiga and the MiSTeryNano/Atari ST core
need [additional OS ROMs](Cores_ROMs) to be stored in the FPGAs flash
memory. These can also be flashed using openFPGALoader.

For example a NanoMig core on the Tang Nano 20k requires its main
kickstart ROM to be flashed to flash location 0x400000. The different
[core need different ROMs](Cores_ROMs) to be flashed.

Kickstart 3.1 for the NanoMig on a Tang Nano 20k can thus be flashed
like this:

```
 openFPGALoader --external-flash -o 0x400000 kick31.rom
write to flash
No cable or board specified: using direct ft2232 interface
Jtag frequency : requested 6.00MHz    -> real 6.00MHz   
Parse file DONE
after program flash: displayReadReg 00006020
        Memory Erase
        Done Final
        Security Final
Erase SRAM DONE
Jtag probe limited to 6000000 Hz
Jtag frequency : requested 10.00MHz   -> real 6.00MHz   
JEDEC ID: 0xef4017
Detected: Winbond W25Q64 128 sectors size: 64Mb
JEDEC ID: 0xef4017
Detected: Winbond W25Q64 128 sectors size: 64Mb
RDSR : 0x00
WIP  : 0
WEL  : 0
BP   : 0
TB   : 0
SRWD : 0
00400000 00000000 00000000 00
start addr: 00400000, end_addr: 00480000
Erasing: [==================================================] 100.00%
Done
Writing: [==================================================] 100.00%
Done
```

Some cores allow multiple ROMs to be flashed to different locations
and let the user select one through the menu. The flash process is
the same with the address changing approriately.
