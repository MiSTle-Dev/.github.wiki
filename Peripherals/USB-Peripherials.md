## Proven USB Hubs Circuits

| Type |USB ID| USB Hub IC|Hub IC Vendor|BL616 (M0S)|Pi Pico|
|------|-------|--------|-----------|-|-------|
| 1+4                                   |1a86:|[CH334](https://www.wch-ic.com)|WCH-IC|OK|OK|
| 1+4                       ||[FE1.1S](http://www.terminus-tech.com) |Terminus-tech|OK|OK|
| [1+3] (https://a.aliexpress.com/_EIidgjH)|214b:7250|[HS8836A](https://github.com/user-attachments/assets/08624a63-2427-4d01-a9e2-a9cbb56a6a85)|Huasheng Electronics|OK|OK|
| [1+3] (https://a.aliexpress.com/_EHxG1Ow)|05e3:0610|[GL3510](https://www.genesyslogic.com.tw/en/)|Genesyslogic|OK|?|
| [1+4] (Aukey CB-C64)       |05e3:0620|[GL3523](https://www.genesyslogic.com.tw/en/) |Genesyslogic|OK|?|
| [1+4] (Ugreen CM480 15651) |05e3:0625|[GL3590](https://www.genesyslogic.com.tw/en/) |Genesyslogic|OK|?|
| [1+4]                      |05e3:0608|[GL850G](https://www.genesyslogic.com.tw/en/)|Genesyslogic|OK|?|
| [1+4]                      |2109:0812|[VL812](https://www.via-labs.com) |Via-Labs|OK |?|
| [1+4]                      |0409:005a|[uPD720114](https://www.nec.com) |NEC|OK|?|
| [1+7]                      |0bda:5411|[RTS5411](https://www.realtek.com) |Realtek|OK|?|
| [1+7] ||[ISP1521BE](https://www.nxp.com) |NXP|NOK|?|

## USB Hubs
To Power USB Device like Keyboard etc.  
Powered via **PiPico or M0S Dock**  

* [Huasheng 1+3 Hub](https://a.aliexpress.com/_EIidgjH)
* [USB3.0*3 1+3 Hub Style E](https://a.aliexpress.com/_EHxG1Ow)
* [Aukey CB-C64](https://images.aukey.com/en/downloads/CB-C64%20%20User%20Manual.pdf)
* [Ugreen CM480 15651]()
* [USB Neo-Hub](https://github.com/OLIMEX/USB-NeoHub)

## USB Hubs with Power Delivery (PD) pass-through
To Power Tang Board + USB Devices like Keyboard etc.  
Powered by **Power Supply Adapter**  

* [Vention TGDHB](https://www.vention.es/product.php?prod_id=194)  
* [Huasheng 1+3 Hub](https://a.aliexpress.com/_EIidgjH) + selfmade Power Delivery  USB-A (M) to USB-A cable (M) + USB-A Power Supply Adapter 2Amps   
* [USB3.0*3 1+3 Hub Style E](https://a.aliexpress.com/_EHxG1Ow) + selfmade Power Delivery  USB-A (M) to USB-A cable (M) + USB-A Power Supply Adapter 2Amps   
* [Aukey CB-C64](https://images.aukey.com/en/downloads/CB-C64%20%20User%20Manual.pdf) + selfmade Power Delivery USB-A (M) to USB-A cable (M) + USB-A Power Supply Adapter 2Amps 
* [BENFEI USB C Hub 5in1](https://www.amazon.de/dp/B0CSYYKB97) QinHeng Electronics USB Hub 0x1a86:0x8095 (only older version is working and delivering power)
* Moman CT4
* DM CHB081

## Proven USB Joysticks
| Photo | Type | Version | USB ID |BL616 (M0S)|Pi Pico/2|
|-------|------------------------------|-----------------|-----------|-----------|-------|
|<img alt="CompProExtra" src="https://github.com/user-attachments/assets/47dfda17-4545-42bf-ac52-2f035d670e9e" />|COMPETITION PRO USB* | SL-6602/3 | : | OK | OK |
|<img alt="CompProExtra" src="https://github.com/user-attachments/assets/47dfda17-4545-42bf-ac52-2f035d670e9e" />|COMPETITION PRO EXTRA USB KOKA EDITION |SL-650210| 0x040b:0x6533 | OK | OK |
|<img alt="CompProExtra" src="https://github.com/user-attachments/assets/47dfda17-4545-42bf-ac52-2f035d670e9e" />|[SPEEDLINK COMPETITION PRO EXTRA USB V3](https://www.speedlink.com/en/COMPETITION-PRO-EXTRA-USB-Joystick-black-red/SL-650212-BKRD)|SL-650212| 0x0079:0x181C| OK  except for button mapping | OK  except for button mapping |
|<img alt="SNES" src="https://github.com/user-attachments/assets/7b946601-a6b9-4449-9c3b-7b9e5661d98d" />|SIPEED SNES Style Pad||0x081F:0xE401|OK|OK|

*The first generation of the Competition Pro USB has a very low polling (12 x sec.) rate, which makes it unusable for action games.

## Proven USB Gamepads
| Photo | Type | USB ID|BL616 (M0S)|Pi Pico|
|-------|------|--------|-----------|-------|
||XBOX 360 Clone DataFrog|?|OK|OK|
||XBOX 360 Wireless Clone RH-360|?|OK|OK|
||Logitech RumblePad 2 |?|OK|OK|
||Logitech DualAction |?|OK|OK|
|<img alt="PC07" src="../.assets/datafrog_pc07.jpeg" />|DATA FROG PC07 Twin SNES Adapter|0x0810:0x0001|OK|OK|

## LAN dongle

| Type        | USB ID      |BL616 (M0S)|Pi Pico|
|-------------|-------------|-----------|-------|
|ASIX AX88772B|0x0b95:0x772b|OK         |OK     |
|ASIX AX88772 |0x0b95:0x7720|OK         |OK     |
|RTL8152      |0x0BDA:0x8152|OK         |-      |

any other GbE dongles like **ASIX AX88179A or RTL8153** are not supported.

