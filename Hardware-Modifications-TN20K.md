# JTAG programming via PiPico 

The latest FPGA-Companion has the ability to programm the FPGA from the PiPico.  
build target: MSP20K (MiSTeryShieldPico, rp2040)  
build target: MSP2_20K (MiSTeryShieldPico,Pico2 rp2350)  

Cores can be selected by hitting shift + F12.  
  
The following wiring is required:

<img src="https://github.com/user-attachments/assets/c20709ae-06dc-4f2a-84b2-713cb396b8ed" />

> [!WARNING]
>If you are using stock TN20K ```20K's FRIEND``` BL616 firmware the JTAG pins are **blocked** and Pico JTAG loader won't work. On fused (encrypted) boards update to 'partner' firmware and on unfused ones you need to keep BL616 in fw update mode ```Bouffalo CDC DEMO``` (keep BOOT button pressed during power-up) to release needed pins.

# JTAG programming via M0SDock (BL616)

The M0S Dock assembled onto the MisteryShield can be used to program the FPGA by uploading a core bitstream via JTAG.  
build target: m0sdock (MiSTeryShield) [-> see description of wiring M0S Dock:](https://github.com/MiSTle-Dev/FPGA-Companion/blob/main/src/bl616/README.md)

<img src="https://raw.githubusercontent.com/MiSTle-Dev/FPGA-Companion/main/src/bl616/M0S.png" />

# Buzzer addon for drive sounds

Pin 53 on the Tang Nano 20K is reserved for drive sounds 
played back on a passive Buzzer.

Ready to use / circuit on board:  
<img src="https://github.com/user-attachments/assets/543077e5-78db-43f7-9bd8-591ed6385ef5" />
<img src="https://github.com/user-attachments/assets/bd7624b2-93b8-4365-960d-5f40c583d149" />  

> [!CAUTION]
> Do not connect a Buzzer directly to the pin! A small circuit is required!

For a Piezo Buzzer:
<img src="https://github.com/user-attachments/assets/c57a2015-6a90-44ad-ad99-d0db610f6248" />

For a Magnetic Buzzer:
<img src="https://github.com/user-attachments/assets/5227631c-73a3-4741-8f23-7ca785937a7e" />






