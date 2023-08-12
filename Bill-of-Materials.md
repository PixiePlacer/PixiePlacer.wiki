# Bill of Materials PixiePlacer Table
[Bill of Materials PixiePlacer Table](https://docs.google.com/spreadsheets/d/1CWFQ7bArdYDCNkc-MHFDlqN6pdHpugMOtVum4YUrMk8/edit?usp=sharing)

***

I would recommend **purchasing** all the components at least **five weeks before starting the assembly**. Most of the parts can be bought from known websites like ebay or amazon. But you can really **save** some **money** when you **buy directly from china**. I would recommend aliexpress and robotdigg. I haven’t had any issues with the parts, but you have to be aware that there is no real return policy and the shipping might take several weeks. Most of the parts are available on amazon or ebay within three days, but there are some parts that are hard to get, when they are not ordered from china, which are the following: Nema 8 Hollow Steppers, USB camera with 6mm lens, Yuki Nozzle and Nozzle Adapter to Motor.

# Hardware

Coming Soon

## Components

Coming Soon

## Nuts and Bolts

Coming Soon

# Electronics


## PC
I would suggest using a designated PC or Laptop for the machine. It does not have to be anything fancy, a cheap second hand pc will do everything just fine. My PC is mounted under the machine bed.
Don’t use a USB Hub! If you don’t have to, don’t use a USB Hub. This will only lead to problems down the road like losing connection during a job or cameras that can’t be accessed by OpenPnP. A major advantage of a pc it  it has plenty of usb ports. The machine uses up at least four ports (two cameras and the motion controller). The Keyboard, Mouse, USB Flash Drive and a Feeder Controller might take up more ports.
## Camera
I use cheap 720MP USB Cameras with a 6mm lens. These cameras are widely available, but getting them with a 6mm lens is tricky when they are not purchased directly in china. A 6mm lens was the widely suggested lens type for the camera by the OpenPnP community and I have not had any problems with it.
## Motor Controller
I went with the SKR 1.4 Turbo from BigTreeTech, since I was already familiar with this board, because it is widely used in the 3d printing community. I would suggest any SKR board like the 1.3 or the 1.4.. To be honest the Turbo does not affect the performance at all, for what we are using it for. The SKR boards have a great performance to price ratio in my mind and have all the necessary pins to connect all the parts and the ability to connect advanced motor drivers. The SKR board is a 32 Bit board, which is nice. But you don’t have to go with this exact model. The wiring can be done to any 3d printer board and the code can be quickly adjusted. Just make sure the board has enough available pins for all the sensors and actuators you want to control.
## Motor Driver
I am using TMC2208 stepper motor drivers for all axes. They deliver 1.4A constant current and 2A peak current. The drivers allow the motors to run very quietly and the desired output current can easily be adjusted in the Marlin firmware.
## Power Supply
A 12V 10A switching power supply was used.I decided to run the machine on 12 Volts, since the supply voltage for the Vacuum Pump and Solenoid Valve are 12V.
Emergency Stop Button
An emergency stop button is mandatory when running the machine. It does not only look cool, but will stop the machine eseassally when still figuring out the machine. The switch breaks the contact for the power of the motion controller and all other components.
## Stepper Motor
Stepper Motors are easy to control, cheap, have a high positional accuracy and holding torque and are therefore the obvious choice. The stepper motors for the rotation of the nozzle have to have a hollow shaft inorder to let the vacuum line run through it.
## Limit Switch
For the X-Axis and Y-Axis mechanical limit switches were chosen. The Z-Axis Limit Switch is an optical switch.
Relay Module
A 8 Channel relay module controls the output to various different electronic components and is controlled by the motion controller.
## Step Down Module
Steps down modules are used inorder to step down the 12V to the desired voltage. The brightness of the down facing and up facing camera can therefore be adjusted by turning the potentiometer on the step down module in order to get the desired brightness. The left and right nozzle valve can’t be supplied directly with 12V, since they would overheat and therefore the step down module reduces the voltage inorder to prevent overheating of the valves.

## Vacuum Pump
A motor motor switch is connected in between the supply voltage and the vacuum pump inorder to override and turn the pump off when not in use. The Vacuum Pump is mounted under the machine med in a sound dampening enclosure inorder to reduce the noise level. A temperature gauge is connected to the motor inorder to display the temperature to the front of the machine. I haven’t had any overheating issues, but I like to track the motor temperature.
A flyback diode (Vishay BYV27-200-TAP) should be connected to the leads of the motor in order to prevent a rush of current to flow back into the motion controller.

## Vacuum Sensing Module
Comming Soon

# Plumbing 
## Valve Nozzle

Nedds to be oen input two outputs , Exausts , dwell time

  

## Valve Nozzle

Nedds to be oen input two outputs , Exausts , dwell time

# Custom Parts
## 3D Printed Parts
All the necessary printed parts can be found in the GitHub as an STL file. See the BOM in order to find out the needed quantity.
All parts are designed to fit onto a printer with a build volume of at least 120x120x180mm and a 0.4mm nozzle. It doesn’t really matter what material you use, I used PLA for my machine. You will need around 2 kg of your favorite filament.
The parts are all designed in a way that you will be able to print them on any hobby printer like the Ender 3 without any calibration.

### Print settings
There are two different print setting profiles you’ll need for printing the parts.
#### Default Settings (majority of the parts):
- Layer height:					0.2 mm
- Vertical shell Perimeters (Wall line count): 	3
- Horizontal shells Top/Bottom Layers:		4
- Infill Fill density: 				20%

#### Machine Gantry Settings (parts that need more strength):
- Layer height:					0.2 mm
- Vertical shell Perimeters (Wall line count): 	4
- Horizontal shells Top/Bottom Layers:		5
- Infill Fill density: 				25%

### Optional Parts
There are some parts in the Bill of Materials that are flagged as **optional**. These parts do not have to be printed and are not required for building the machine.

## CNC Machined Parts
Most of the parts used in the machine are off the shelf parts. The custom parts are all 3D printed except for the Z-Axis Mounting Plate, which was cut out of Aluminum. I have access to a CNC milling machine, but the aluminum plates can also be cut using a hacksaw or reciprocating saw and the holes drilled by hand. I would recommend printing the outline of the part onto a piece of paper and gluing it to the aluminum plate, before cutting and drilling the plate.
