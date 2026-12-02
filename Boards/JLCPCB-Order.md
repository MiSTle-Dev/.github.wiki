Setting up a MiSTle project usually requires several hardware
components to be wired together and used in conjunction. The typical
setup consists of a Microcontroller based component like the
Raspberry Pi Pico and an FPGA board like the Tang Nano 20k. Both can
be connected using breadboards and jumper wires. The details are
usually explained in the FPGA Companion repository for the
different microcontrollers like e.g. the [Raspberry Pi
Pico](https://github.com/MiSTle-Dev/FPGA-Companion/tree/main/src/rp2040#example-wiring).
However, these setups can be somewhat unreliable and once they get
more complex, they get difficult to maintain.

To solve that problem, the MiSTle project provides designs for various
several hardware setups. These setups are usually built around a custom
printed circuit board (PCB) which is to be populated with electronic
components as well as connectors to connect the aforementioned
Raspberry Pi Pico, Tang Nano 20k and similar. Some designs try to
avoid these separate boards and try to combine as many components
onto the board as possible.

In the following example, we'll have the [M0S PMOD
adapter](https://github.com/MiSTle-Dev/Boards/tree/main/m0s_pmod)
produced. You can try this at no cost if you avoid to actually place
an order in the final steps.

## Schematics

The details for most of the custom hardware designs can be found
in the [MiSTle Boards Repository](https://github.com/MiSTle-Dev/Boards).
They are all designed using [KiCad](https://www.kicad.org/) and come
at least with a schematic of the design. The schematics by themselves
are the documentation of the hardware. Usually these schematics
are also available in [PDF format](https://github.com/MiSTle-Dev/Boards/blob/main/m0s_pmod/m0s_pmod_schematic.pdf) so you don't have to install
KiCad just to take a closer look at them.

The following is how the [example schematic](https://github.com/MiSTle-Dev/Boards/tree/main/m0s_pmod)
is being displayed inside KiCad.

![Example schematic](.assets/jlcpcb_schematic.png)

## PCB Layouts

PCB layouts describe the actual design/layout of the printed
Circuit board. The PCB layout is derived from the schematic
and converts the human-readable schematic into a functional
hardware design.

Inside KiCad the PCB layout looks like this:

![Example layout](.assets/jlcpcb_pcb.png)

This is often also provided as a [PDF file](https://github.com/MiSTle-Dev/Boards/blob/main/m0s_pmod/m0s_pmod_pcb.pdf) allowing to have a closer look without having to install KiCad.

KiCad also has the ability to render the final device in a 3D
view. This is quite helpful to prepare production as it gives an
indication how the final device is supposed to look like:

![Example render](.assets/jlcpcb_kicad_render.jpg)

# Production through JLCPCB


If you want to build one of the designs yourself then you
have basically two choices:

  1. Have only the PCB manufactured and do all the soldering and assembly yourself
  2. Have the whole device manufactured

The first is usually significantly cheaper but requires
some soldering skills, especially when dealing with fine
pitched SMD components like microcontrollers and FPGAs
directly. This approach is thus mainly suited for simple
carrier boards and the MiSTle shields.

The latter approach has been historically very expensive, and the
automated production of low quantities and especially single
prototypes were not an option for hobbyists. This has changed with the
arrival of manufacturers like e.g. [JLCPCB](https://jlcpcb.com/) and
[PCBWay](https://www.pcbway.com/). These bring the cost of low
volumes into areas a hobbyist and a small business can deal with.

Getting from KiCad design data to the final product being shipped
requires several steps. These will be described here.

## PCB Production 

In both cases, the PCB itself needs to be produced, first. In order
to do this, point your browser to [www.JLCPCB.com](www.JLCPCB.com)
and hit the "Add gerber file" button.

![Upload button](.assets/jlcpcb_upload.png)

We provide the necessary
files for each device, usually in a directory named ```production```
or ```jlcpcb```. 

If you want to modify the device and its production data you'll need to use KiCad.
By default KiCad has no means to automatically generate the required
production files from the schematic or the PCB layout. But KiCad has
the ability to be extended using plugins. One of these plugins is the
[Fabrication Toolkit](https://github.com/bennymeg/Fabrication-Toolkit). This
adds an icon to the PCB layout editor which allows to generate all required
production files with one click. This is only needed if you want to modify
the device. You don't need this if you are just going to produce the existing
design as it is.

![Fabrication Tolkit](.assets/jlcpcb_fabrication_toolkit.png)

If you are ready to go, upload the
[```ZIP``` for the example](https://github.com/MiSTle-Dev/Boards/blob/main/m0s_pmod/jlcpcb/gerber.zip)
file from this directory.

After a few seconds, the JLCPCB site will display a rendering of the
PCB:

![Uploaded PCB](.assets/jlcpcb_uploaded_pcb.png)

There are plenty of further things to adjust on that page. You can leave all
of this as it is as the defaults are usually fine for all of our projects.

You may still experiment with these, and you may e.g. change the PCB color
to your taste.

If you are only going to have the unpopulated PCB produced, then you are
now done. You can click on "SAVE TO CART" and order the PCB. Otherwise continue
as described below.

## Production of a fully assembled board

To continue with production, you first need to enable assembly:

![Enable assembly](.assets/jlcpcb_enable_assembly.png)

The "SAVE TO CART" button has now become a "NEXT" button. Click it to proceed. You will again be shown
the empty PCB. Once more, click NEXT to proceed.

You'll now have to upload the Bill Of Materials (BOM) and the Component Locations (CPL). Both
are also provided in the ```production``` or ```jlcpcb``` directory. The BOM contains the information which
parts are to be populated on the PCB and the CPL file contains their exact locations on the PCB. Upload
the files [```bom.csv```](https://github.com/MiSTle-Dev/Boards/blob/main/m0s_pmod/jlcpcb/bom.csv) as the BOM and [```positions.csv```](https://github.com/MiSTle-Dev/Boards/blob/main/m0s_pmod/jlcpcb/positions.csv) as the CPL.

As you can see in the
[```bom.csv```](https://github.com/MiSTle-Dev/Boards/blob/main/m0s_pmod/jlcpcb/bom.csv)
some or even all entries have an entry in the ```LCSC Part #```
column. This entry tells JLCPCB which exact component to use. If a
part has no entry in this column, then JLCPCB will try to automatically
select the parts. This has the advantage that this may be able to
choose parts which are available in stock. The disadvantage is that the
selected part may be the wrong one.  You thus need to inspect the
selected parts carefully in the next step. In our little example, the parts
C1, C2, D2, R1, R2, R3 and U1 will automatically be selected.

![Upload BOM and CPL](.assets/jlcpcb_bom_and_cpl.png)

Click on "Process BOM and CPL" to proceed,

You'll now be presented a list of all parts incl. those that have been
automatically selected, although they are not selected, yet. You need
to verify those parts for being the correct type and select them
manually in the rightmost column.

![Select parts](.assets/jlcpcb_select_parts.png)

Again, click "NEXT".

You'll now be presented with a 3D view of the final device.

![Complete device](.assets/jlcpcb_complete_board.png)

You can compare this to the 3D view we've initially generated using
KiCad. This allows you to compare what we intended to build using
KiCad with what JLCPCB thinks is going to be built.

There are a few things you should check here:

## Are the selected parts using the correct package?

You can see the parts provided by JLCPCB being displayed on top of
the PCB as you just uploaded it. Make sure that the parts fit nicely
onto the exposed solder footprints on the PCB. If these don't match, then
go back to the previous view and select a matching device from JLCPCBs
parts inventory.

## Are the parts located in the right spot?

The white labels on the PCB depicted come from our PCB design as we
designed it in KiCad. The red and purple labels come from JLCPCB. The
red labels will tell you what JLCPCB thinks the parts is. It should
match the white label on the PCB. If the part is not in the correct
location you might drag it around until it fits nicely.

We have prepared the data to contain the correct positions in the
files provided by us. However, the parts' database on JLCPCBs side is
constantly being updated, and their reference locations may have changed
requiring you to manually update the location now. Or you may fix and
update the locations in KiCad and send us the updated data, so
everyone can benefit from this.

## Are the parts oriented correctly?

Even more important is the correct orientation of many parts. Parts
like ICs, diodes and certain capacitors can be mounted in several
orientations. Usually only one orientation is correct and having parts
oriented in the wrong order will most likely cause the device to not
work or even damage the parts once the device is supplied with power.

So you need to check carefully that the white PCB marks and the purple
marks by JLCPCB match. This may need some experience. E.g. KiCad
usually marks pin 1 of chip packages, like U1 in our example, with a
white marker line.  JLCPCB marks pin 1 with a purple dot. This dot thus
needs to match the white marker line. If it doesn't, you can rotate the
part in the 3d view.

Other parts to take care of are diodes like D1 and D2 in our
example. On the KiCad PCB the markings for the diodes are open
squares. The open end marks the so-called anode of a diode, the closed
end marks the cathode. JLCPCB marks the anode with a (+) sign, and the
cathode with a (-) sign. The purple + should thus facing the open side
of the square and the - sign the closed side. Again, you can fix this
by rotating the part in the 3d preview.

Other parts to care for are polarized capacitors. The capacitors in
our example are not polarized and their orientation thus doesn't
matter. Also, the polarity of the resistors (R1, R2 and R3) and the
inductor (L1) doesn't matter.

If you are satisfied, then click "NEXT". You can now save the device to the cart and proceed with checkout.

# Shipping and taxes

JLCPCB gives you various options for shipment and taxes. This has
failed for me with DHL several times and I ended up paying taxes two
times, one to JLCPCB and once to DHL. While I was able to get the tax
itself back from JLCPCB, the extra handling fees collected by DHL were
not compensated.

This seems to work more reliable with the cheaper shipment options. If
in doubt, open the chat windows at JLCPCB and ask for help.

After a few days the finished devices should arrive. It always amazes
me how accurate the 3D previews were ...

![Real device](.assets/jlcpcb_real_device.jpg)