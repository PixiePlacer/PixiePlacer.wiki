{.is-info}
> :hourglass: 20 minutes | [:arrow_left:X-Axis](/Assembly/X-Axis)

The X-Axis and Y-Axis are mounted and now we can go onto the Z-Axis. The Z-Axis can be **at first a bit overwhelming**, but I will break it down **step by step**.

# Mounting Plate
First mount the Nozzle Adapter to the Motor and the pneumatic coupler and bolt the motor to its supporting bracket.


# Install Belt
The X-Axis Mounting Plates connect to the aluminum extrusions and drive and tension the GT2 belt.

# Cable Chain Mount

# Mount to Linear Rail

{.is-info}
> :hourglass: 10 minutes | [:arrow_left:Build Plate Assembly](/Assembly) 
{.is-info}


The Down Facing Camera is incomerated to the backside of the Z-Axis. The camera locates, fiducials, checks part orientations and calibrates the feeder positions.
I first tried out an ordinary light ring around the camera and afterwards a lighting dome, but I kept getting the same result - the center of the picture was always dark and I couldn't get a reliable fiducial scan of my pcb. After some research on this topic the solution was clear to me - I need to build a beam splitter. This is how professional machines do their lighting. I know this might be overkill for some people and they could get their vision pipeline to work with an ordinary lighting setup, but this was the route I went for and I have not regretted it since.
A beam splitter consists of a glas, that in my case reflects 50% of the light and lets 50% of the light shine through it. Beam splitters are for example used in teleprompters for tv shows. The light shines at a 45 degree angle at the glas and 50% is reflected onto the pcb and the other 50% shines at the black back wall. The camera looks through the glass at a 45 degree angle at the pcb and the black back wall, which can’t be seen in the final picture because it is black. This results in a perfect lid picture of the pcb, without any dark points at the center of the picture.

# Mount Mirror
First mount the camera to the 3d printed mount and cut the beam splitter glas to size and clamp it in place. The light reflector can be glued in place and the led power wires routed through the traces in the 3d printed mount. Thermal paste is added to the backside of the led and clapped onto the Z-Axis Mounting Plate by screwing in the M5 bolts. The camera and led wires can be zipped tied to the mount at the provided slots.


> Well done! The **Down-Facing-Camera** is now **complete**!
{.is-success}
{.links-list}
- [Next > *X-Axis Assembly*](/Assembly/X-Axis/X-Axis-Assembly)
{.links-list}



> Well done! The **Z-Axis** is now **complete**!