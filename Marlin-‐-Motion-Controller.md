# Downloading Marlin
The motion controller for the PixiePlacer runs a software called [Marlin](https://github.com/MarlinFirmware). Marlin was actually created to be a 3d printing software, but it can be easily changed in order to use it for a pick and place machine. I would highly recommend for everyone to download the newest malin firmware and do all the changes themselves, since it has to be configured to your individual machine.
Therefore I would recommend downloading the free software called VSCode inorder to make the changes in the setup file for marlin. After having installed VSCode the extension “PlatformIO” has to be downloaded as well, see [this video](https://www.youtube.com/watch?v=nICJinTdYp8) for an installation guide.

It is VERY important to save the Marlin file on your pc in a directory not in too many folders. What I mean with this is that marlin returns an error when the file is saved in a folder with **special characters** and in order to avoid this mistake I would recommend saving the folder in the Default “Documents" Folder on Windows just to avoid this mistake. It took me many hours to find this mistake, because I kept getting a compiling error.

# Compiling and Flashing Marlin
After having opened the marlin folder in VSCode all the changes done will be in the `Config.h` and `Adv_Config.h` file. A small blue arrow at the bottom of the screen is for compiling the code. After having compiled the code, the Hex file is saved to the `SCR-PIO` folder. The Compiled code is in the `.pio` folder under builds.
Inorder to flash a new software to the SKR1.4 TURBO this Hex file has to be copied over to the micro sd card of the motion controller. After resetting the board it will automatically load the new firmware.

# Marlin Setup
The changes that have to be done for the PixiePlacer can be found in the [ChangeLog File](https://github.com/PixiePlacer/PixiePlacer/tree/main/Software/Motion_Controller_Marlin). You might have to adjust them for your individual machine.
 
After having done all the changes and successfully flashed a new firmware to the motion controller it is time to test the machine. You could use openpnp for the initial testing but I found [Pronterface](https://www.pronterface.com/) a free software to be quicker and easier. The machine can be jogged around and commands sent to the motion controller in order to verify a functional machine.
I would recommend Resetting the EPROM (A memory that does not get lost when rebooting the machine) after reflashing a new firmware.

# G-Code Commands
All GCode Commands and their explanation can be found on the official [marlin website](https://marlinfw.org/meta/gcode/).

The most used commands when setting up the machine:

    G28:           		 Home all axis
    G92:           		 Set current position
    M119:       		 Check the endstop status
    M500:       		 Save EEPROM settings
    M502:       		 Reset EPROM to Factory settings
    M502:       		 Report EEPROM settings
    G94:           		 Set XYZ Offset

# Motor Driver Setup
The Motor Driver have to be set up according to the [ChangeLog File](https://github.com/PixiePlacer/PixiePlacer/tree/main/Software/Motion_Controller_Marlin). I am using TMC5160 Drivers for the X-,Y- and Z-Axis and TMC2208 drivers for the Rotation Axis A and B. When setting up the Motor Drivers I highly reccommend watching [this](https://www.youtube.com/watch?v=dOJbSrWVu_Q) video from Teaching Tech which explanins the setup nicely.
See picture down below for the setup of the Jumper Pins on the Motion Contoller Board and the extra wire that has to be soldered onto the Driver and the Pin that has to be broken off.
![](https://github.com/PixiePlacer/PixiePlacer/blob/main/Electronics/Pictures/TMC5160_Driver_Setup.png)


# Sensorless Homing
I am using Sensorless Homing for the X- and Y-Axis. The Motor Driver TMC5160 supports this feature. The machine bumps into the sides of the machine and the Motor Driver can sens this. No additional limit switches are needed. The Threshhold for the Bump Sensitivity is set up with the follwing commmand [M914 - TMC Bump Sensitivity](https://marlinfw.org/docs/gcode/M914.html). The Homing of the X- and Y-Axis does not have to be precise since a [Homing Fiducial](https://github.com/openpnp/openpnp/wiki/Visual-Homing) is used, which is much more precise and calibrates the machine at every start. Great [video](https://youtu.be/CSnczX6VJ7M?si=CUvoK4mMkzg4PsCA&t=552) for the Sensorless Homing Setup.


# GCode Driver Commands
**Command Confirm Regrex**
    
 `^ok.*`

**Position Report Regex**
	
    ^.*X:(?<X>-?\d+\.\d+) Y:(?<Y>-?\d+\.\d+) Z:(?<Z>-?\d+\.\d+).*

**Command Error Regex**
	

    ^error.*
	
**Connect Command**
	

    G21 ; Set millimeters mode
    G90 ; Set absolute positioning mode
    M82 ; Set absolute mode for extruder
    M42 I M1 P0205 S0; VAC Pump off
    M42 I M1 P0126 S0; LED Top on
    M42 I M1 P0010 S255; LED Bottom off
    M42 I M1 P0100 S255; Air Nozzle 1 off
    M42 I M1 P0125 S255; Air Nozzle 2 off

**Disable Command**
	

    M84 ; stepper motor off
    M42 I M1 P0205 S0; VAC off
    M42 I M1 P0205 S0; VAC Pump off
    M42 I M1 P0126 S255; LED Top off
    M42 I M1 P0010 S255; LED Bottom off
    M42 I M1 P0100 S255; Air Nozzle 1 off
    M42 I M1 P0125 S255; Air Nozzle 2 off
	
**Home Command**
	

    G28 Z;
    G28 Z;
    G0 Z0 F1000;
    G28 XY
    G0 X0 Y0 Z0 F10000;
    T0 S1;
    G92 E0;
    T1 S1;
    G92 E0;
    M42 I M1 P0205 S0; VAC Pump off
    M42 I M1 P0126 S0; LED Top on
    M42 I M1 P0010 S255; LED Bottom off
    M42 I M1 P0100 S255; Air Nozzle 1 off
    M42 I M1 P0125 S255; Air Nozzle 2 off
	
**Pump On Command**

    M42 I M1 P0205 S255; VAC on
	
**Pump Off Command**

    M42 I M1 P0205 S0;

**Get Position Command**
	

    M114 ; get position
	
**Move to Command**
	

    G0 {X:X%.4f} {Y:Y%.4f} {Z:Z%.4f} {Rotation:E%.4f} F{FeedRate:%.0f
				
**Move to Complete Command**
	

    M400 ; Wait for moves to complete before returning
	
	
## Changes in `machine.xml`

    supporting-pre-move="true" using-letter-variables="false"
    
    <pre-move-command><![CDATA[
    					T0S1
    					G92E{Coordinate:%.4f}
    				]]></pre-move-command>
    
    <pre-move-command><![CDATA[
    					T1S1
    					G92E{Coordinate:%.4f}
    				]]></pre-move-command>		
	
##   VAC PUMP 
Actuate Boolean Command
		

    {True:M42 I M1 P0205 S255}{False:M42 I M1 P0205 S0}
	
##   H1 N1_Vac
Actuate Boolean Command
	

    {True:M42 I M1 P0100 S0}{False:M42 I M1 P0100 S255}
    M42 I M1 P0205 S255; VAC on
	
##   H1 N2_Vac
Actuate Boolean Command
	

    {True:M42 I M1 P0125 S0}{False:M42 I M1 P0125 S255}
    M42 I M1 P0205 S255; VAC on
	
##  Down Light
Actuate Boolean Command
	

    {True:M42 I M1 P0010 S255}{False:M42 I M1 P0010 S0}
    {True:M42 I M1 P0126 S0}{False:M42 I M1 P0126 S255}

##   Up Light
Actuate Boolean Command
	

    {True:M42 I M1 P0010 S0}{False:M42 I M1 P0010 S255}
    {True:M42 I M1 P0126 S255}{False:M42 I M1 P0126 S0}



