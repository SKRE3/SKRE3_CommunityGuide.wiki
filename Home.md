Welcome to the SKRE3_Community Guide wiki!
In this Wiki we will try to gather the Infos necessary to install the Bigtreetech SKR E3 (DIP and Mini) Motherboard on your Ender 3.

# What is the SKR E3 Mini & DIP?
The E3 DIP / Mini is a 3D Printer motherboard, developed by Shenzen based company [BIQU / Bigtreetech](http://www.biqu3d.com/en/About-us.html). It is specifically designed for users of the [Creality](https://www.creality3d.cn/) Ender-3 printer and supposed to be a "drop-in" replacement for the stock motherboard.

# What is the difference between the E3 Mini & DIP?
The E3 Mini has on-bord Trinamic 2209 Stepper driver, while the E3 DIP has socketed stepper drivers which can be upgraded / replaced.

# Known Issues
* Temperature sensing fails if USB connected on Startup
* Problems with BL-Touch
* On the E3 DIP one of the mounting holes is too close to SMD components and might cause a short if not using a vinyl washer or leaving out this screw

# Tech Specs
E3 DIP / E3 Mini CPU: stm32f103rct6
https://www.st.com/resource/en/datasheet/cd00191185.pdf

# Compiling Firmware from the [Marlin](http://marlinfw.org/) Sources  

copied with permission from Matheus Marques' [Blog](https://matheusmbar.com/3d%20printer/2019/08/18/SKR_E3_DIP_firmware.html)

The main tip is completely ignoring the Firmware folder from BIGTREETECH-SKR-E3-DIP-V1.0 GitHub repository. The only useful info there is the hardware related PDFs and images.

Get the newest version of Marlin Firmware at its GitHub repository on branch bugfix-2.0.x. Go to Clone or download or just click here. Unzip this folder and open it on VSCode with PlatformIO (look for Marlin tutorials/documentation on how to setup it if this is your first time doing it).

There are only 3 files that require changes for this to work, I’ll go trough each one of them next.

**platformio.ini**

This file defines what will be compiled and how it will be done by PlatformIO. There is only one change required and it is right in the start of the file. Set default_envs to:

`default_envs = BIGTREE_SKR_MINI`

**Marlin/Configuration.h**

This is the file that holds configurations about the printer, the controller PCB and most of Marlin features. There are a lot of changes so I will only indicate the parameters that I’ve set. Look for them in the file and replace with what I list here.

`#define SERIAL_PORT -1`  
`#define SERIAL_PORT_2 2`  
`#define MOTHERBOARD BOARD_BIGTREE_SKR_E3_DIP`  
`#define CUSTOM_MACHINE_NAME "Ender-3"`  
`#define DEFAULT_NOMINAL_FILAMENT_DIA 1.75`  
`#define TEMP_SENSOR_BED 1`  
`#define BED_MAXTEMP 125`  
`#define DEFAULT_AXIS_STEPS_PER_UNIT   { 80, 80, 400, 93 }`  
`#define DEFAULT_MAX_FEEDRATE          { 500, 500, 5, 50 }`  
`#define INVERT_Y_DIR false`  
`#define INVERT_Z_DIR true`  
`#define X_BED_SIZE 235`  
`#define Y_BED_SIZE 235`  
`#define Z_MAX_POS 250`  
`#define HOMING_FEEDRATE_XY (40*60)`  
`#define DISPLAY_CHARSET_HD44780 WESTERN`  
`#define SDSUPPORT`  
`#define CR10_STOCKDISPLAY`  


Comment these lines (add // to line beginning:

`// Ultimaker`  
  `//#define DEFAULT_Kp 22.2`  
  `//#define DEFAULT_Ki 1.08`  
  `//#define DEFAULT_Kd 114`  


Add these lines (right next the the other ones is recommended):

`  // Creality Ender-3`  
  `#define DEFAULT_Kp 21.73`  
  `#define DEFAULT_Ki 1.54`  
  `#define DEFAULT_Kd 76.55`  

The DRIVER_TYPE defines are commented by default. Just uncomment the lines for: X, Y, Z and E0 and set its values to the driver you are using. In my case TMC2208s:

`#define X_DRIVER_TYPE  TMC2208`  
`#define Y_DRIVER_TYPE  TMC2208`  
`#define Z_DRIVER_TYPE  TMC2208`  
`#define E0_DRIVER_TYPE TMC2208`  

This is the end of the required changes in this file to put the board to work. I’ve made some additional personal changes to add the PID tune to the LCD menu and set preheat parameters for PLA and ABS:

`#define PID_EDIT_MENU`  
`#define PID_AUTOTUNE_MENU`  
`#define PREHEAT_1_TEMP_HOTEND 205`  
`#define PREHEAT_1_TEMP_BED     60`  
`#define PREHEAT_1_FAN_SPEED   255 // Value from 0 to 255`  
`#define PREHEAT_2_FAN_SPEED   255 // Value from 0 to 255`  

Mesh bed leveling is the best feature I’ve find to hel in first layer adhesion. My printer bed has a pronounced unleveling in its center and this technique can compensate that without requiring any additional sensor. These changes are required in this file to make it work:

`#define PROBE_MANUALLY`  
`#define MESH_BED_LEVELING`  
`#define RESTORE_LEVELING_AFTER_G28`  
`#define MESH_INSET 35`  
`#define EEPROM_SETTINGS`    
`#define EEPROM_AUTO_INIT`  

**Marlin/Configuration_adv.h**

There is only one change in this file that I’d list as required if using Trinamic drivers, uncomment this line:

`#define TMC_DEBUG`

I have some personal changes listed below that I recommend analysing if they make sense to you or not. They are basically uncomment lines:

`#define QUICK_HOME`  

`#define LCD_INFO_MENU`  
`#define STATUS_MESSAGE_SCROLLING`  
`#define SCROLL_LONG_FILENAMES`  
`#define BABYSTEPPING`  
`#define DOUBLECLICK_FOR_Z_BABYSTEPPING`  

Building the firmware
Save all the changed files and build the firmware (click in the  :heavy_check_mark: at the bottom left). Check the TERMINAL log for any errors (red lines). There will be many warning (yellow lines) but just ignore them. The crucial part is making sure that this line is shown:

`Environment BIGTREE_SKR_MINI            [SUCCESS]`

The next step is going to the folder Marlin/.pioenvs/BIGTREE_SKR_MINI and copying the file firmware.bin to the SD Card (this name must be kept). Insert the SD card in the board and power cycle it. The BLUE LED will blink while the firmware is updating. The board will boot up after the update is finished. I recommend removing the SD card from the printer at this moment and renaming the firmware.bin file to something like firmware_current.bin so the PCB won’t run the update every time it boots up.

This procedure will be the same for updating the firmware in the future to make changes in parameters and features. I recommend not deleting the firmware_current.bin from the previous update before checking that everything is working as expected so there is an easy backup to run to if something foes south.