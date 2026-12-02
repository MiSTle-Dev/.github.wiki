# Choosing an FPGA Board

The FPGA Board is the hardware you'll be using and which will run the
retro setup on.

Unlike MiST and MiSTer, the main goal of the MiSTle project is to provide
flexibility with respect to the choice of an FPGA Board. Which one is the
best choice for your depends on a different factors.

  - How much money do you want to spend?
  - Are you willing to use a breadboard and jumper wires?
  - Are you able to solder?
  - Are you willing to order custom parts from far east?

## How much money do you want so spend?

Fully working MiSTle setups start at around $35-$40 and can go up to
several hundreds of dollars. The price a mainly determined by the FPGA
that's installed on the board you are using. Many MiSTle setups are
designed around the Gowin GW2AR-LV18 FPGA which is a rather small and
cheap FPGA with integrated 8 Megabytes of RAM. A very popular example
for such a board is the Tang Nano 20K which is also the board the MiSTle
project started with. A complete setup based on this board
will cost around $40 and will give you a decent user experience including
a Amiga A1200/AGA compatibility. However, this FPGA is currently being used
to the limit by some cores.

A board with a bigger FPGA will mainly give you more options with future
updates of existing cores or the possibility to run future more advanced
cores. For most users the Tang Nano 20k or a similar board will do just
fine.

## Are you willing to use a breadboard and jumper wires?

A standard MiSTle setup can be run on a stock FPGA board like the Tang
Nano 20k.  This requires a firmware update on some of the crucial
components on this board. This update may involve several non-triavial
steps. As an alternatice you can leave the firmware of the FPGA Board
itself untouched and use an additional seperate microcontroller board
instead. A most popular example for such a board is the Raspberry Pi
Pico.

Using one of these makes the installation and setup much easier and
less error prone but also requires you to place the FPGA Board on a
breadboard together with the microcontroller board. You might also
need to wire up a few additional things like a USB port.

If you have some experiance with breadboard setups this is probably
the easiest most reliable way to get started. The number of connections
required is quite low can be done in a few minutes.

## Are you able to solder?

While the breadboard setup is probably the easiest and fastest to
get your started, the result is anything bit robust. If you are
willing to do some soldering you may connect the FPGA Board and the
Microcontroller in a more robust way giving you a mechanically robust
result.

It's recommended to start with a breadboard setup and once this is known
to work the way you intend it to you might replace the breadboard by
solder connections.

## Are you willing to order custom parts from far east?

Using breadboards and/or soldering your custom setup is not everyones
cup of tea. A solution for this is to use custom hardware that was
specifically designed to give a complete and robust MiSTle setup
without any breadboard or soldering required. We provide all the
necessary design files that can be used to order a low quantity of
this custom hardware in far east at reasonable price for quantities as
low as five devices. This is thus a solution if you plan to use a few
of these devices or if you plan to share the MiSTle experience with
some friends.

The biggest hurdle here is the order process itself. You'll not just
be ordering a ready-made and tested product. Instead you'll be
uploading design data into a quite technical electronics manufacturing
process.  We have instructions to guide you through this process as
good as possible.

When you decide to go with a custom hardware you usually have another
choice to make:

  - Do you want a simple and cheap custom hardware to use with your
    FPGA Board and the microcontroller, or Do you want one fully
  - integrated board that does not need any other components?

The boards designed to be used in conjunction with your existing FPGA
and microcontroller board are usually easier and cheaper to get
manufactured as they consits of fewer and easier to obtain parts. The
downside is that you still need those extra FPGA Board and the
Microcontroller board making the whole setup bigger and slightly more
expensive.

A fully integrated board on the other hand will give you one single
and nicely designed device. The big downside here is that especially
the FPGA chip is not a very common part and it may be tricky to get
this chip into the manufacturing process at a reasonable price. We are
trying to get this solved in cooperation with the manufacturers. Still
it's possible to achieve this now. We provide all the necessary
production data for this as well.

## Tang

The Tang series is a family of FPGA boards made by [Sipeed](https://sipeed.com/).
Many of their boards are supported by the MiSTle project. All Tang boards
use [FPGAs made by Gowin](https://gowinsemi.com) ([Tang Board overview](Boards_Setup.md)).

 - [Tang Nano 20k](Boards_TangNano20k) is a small and cheap FPGA Board
   made by Sipeed. This is the board the MiSTle project started with.
   Most cores are av available for this board.
 - [Tang Primer 25k](Boards_TangPrimer25k) is a slightly bigger board.
   Many cores are available for this board.

## Custom MiSTle boards

The MiSTle projects provides [custom designed
boards](https://github.com/MiSTle-Dev/Boards). These can e.g. be
manufactured by [JLCPCB](http://jlcpcb.com) following [our
instructions](Boards_JLCPCB-Order.md).

 - [Mini20k](Baords/Mini20k) is a small board paring a Gowin GW2AR-LV18 FPGA
   with the RP2350 microcontroller and a USB hub to implement a
   minimal yet complete FPGA retro console.
