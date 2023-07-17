The motion controller for the pixie placer runs a software called “Marlin”. Marlin was actually created to be a 3d printing software, but it can be easly canged inoder to use it for a pick and place machine. I would highly recommend for everyone to download the newest malin firmware and do all the changes themselves, since it has to be configured to your individual machine.
Therefore I would recommend to download the free software called VSCode inorder to make the changes in the setup file for marlin. After having installed VSCode the extension “PlatformIO” has to be downloaded as well, see xxx for a installation guide.

> It is VERY important to safe the Marlin file on your pc on a directory inclosed not into to many folders. What I mean with this Is that marlin resondes an error when the file is saved in a folder with **special characters** and inorder to avoid this mistake I would recommend to safe the folder in the Default “Documents” Folder on Windows just to avoid this mistake.
{.is-warning}

After having opened the marlin folder in VSCode all the changes done will be in the Config.h and Adv_Config.h file. A small blue arrorw at the bottom of the screen is for compiling the code. After having compiled the code, the Hex file is daved to the SCR-PIO folder. The Compiled code is in the .pio folder under buids.
Inorder to flash a new software to the SKR1.4TURBO this Hex file has to be copied over to the micro sd card of the motion controller. After reseting the board it will automatically load the new firmware.
The changes that have to be done for the PixiePlacer are as followed. You might have to adjust them for you individual machine.
 
All GCode Commands and their explanation can be found on the official marlin website marlinfw.org/docs.
 
After having done all the changes and successfully flashed a new firmware to the motion controller it is time to test machine. You could use openpnp for the initial testing but I found Pronterface a free software to be quicker and easier. The machine can be jogged around and commands send to the motion controller inoder to verify a functunal machine.
I would recommend to Reset the EPROM (A memory that does not get lost when rebooting the machine) after reflashing a new firmware.
The most used commands when setting up the machine:
 
G28:                	Home all axis
G92:                	Set current position
M119:            	Check the enstop status
M500:            	Save EPROM settings
M502:            	Reset EPROM to Factory settings
M502:            	Report EPROM settings
G94:                	Set XYZ Offset
