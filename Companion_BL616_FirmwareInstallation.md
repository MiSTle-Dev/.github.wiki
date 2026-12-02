**Programmer Toolset**  
[BouffaloLabFlashCube Version 1.1 for ***_cfg.ini**](\.assets/bouffalo_flash_cube-1.1.zip)  
[BouffaloLabDevCube Version 1.9 for single ***.bin**](https://dev.bouffalolab.com/media/upload/download/BouffaloLabDevCube-v1.9.0.zip)  
[SDK](https://github.com/MiSTle-Dev/bouffalo_sdk.git)

1. Launch Flash Cube → **Browse** → Select:
   ```bash
   /flash_<board-model>.ini
   ```
   *(e.g., `fpga_companion_CONSOLE60K_cfg.ini`)*

2. Boot Mode Activation:
   - Hold **BOOT / UPDATE** button → Connect USB → Release after connection

M0S DOCK <img width="520" height="210" alt="m0s_dock_top" src="https://github.com/user-attachments/assets/ae0f7d54-7a82-4405-be7f-b13a316b231b" />

TANG NANO 20k <img width="643" height="256" alt="tn20kupdate" src="https://github.com/user-attachments/assets/0091f902-f5b0-41a8-b0d1-0b49ded9e7dc" />

Old CONSOLE 60k/138k <img width="575" height="392" alt="boot_button" src="https://github.com/user-attachments/assets/e0dbdc71-7f2e-412f-bb27-60de27ce21eb" />

New CONSOLE 60k/138k 32001**C** <img width="375" height="292" alt="console_new_boot" src="https://github.com/user-attachments/assets/0ce4905b-abd1-4a5b-ad87-ed0841b70015" />

TANG PRIMER 25k <img width="700" height="339" alt="tp25k_program" src="https://github.com/user-attachments/assets/56e100fe-c2bd-4466-946b-19588b42d940" />  

>> **Shorten the two Test Points, marked as 3V3 & TDO** and then connect USB-C cable  

TANG MEGA 138k Pro <p align="center"><img src="./.assets/Mega-138kpro_update.jpg" alt="image" width="40%" height="auto"></p>


TANG MEGA 60k <p align="center"><img src="./.assets/Mega-neo_update.jpg" alt="image" width="40%" height="auto"></p>

3. Flash Process:
   - Refresh COM ports → Select Port/SN → **Download**
   - Confirm success screen:

<img width="1058" height="685" alt="bl616prog" src="https://github.com/user-attachments/assets/c2c65be4-6a6c-4971-8ad6-f6d17e3f8e59" />

   *Green status indicates successful programming*
