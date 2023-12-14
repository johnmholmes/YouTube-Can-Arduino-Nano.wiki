# The Arduino Can Bus Unit.

For a simple versatile unit without the need for soldering I find this a quick and cost effective way to have many of these available for the layout control bus. At this stage I do not plan to use this setup with JMRI, and will use it for a small test layout.

This picture is the first test carried out with the units. I will change the Dupont sleeves to 8 way, 5 way, and 3 way so I can use a single dab of hot glue to holed them in place. To avoid possible data corruption once on the layout.

![IMG-3220](https://github.com/johnmholmes/YouTube-Can-Arduino-Nano/assets/60571002/5df15048-9a0f-4db1-8836-9aa95dcf54af)

### Basic wiring of the unit.
This shows the wires going to the Arduino Nano, Please note the wires can be any colour of your choice as long as the connections are correct.

![Screenshot 2023-12-09 051044](https://github.com/johnmholmes/YouTube-Can-Arduino-Nano/assets/60571002/8c069a7f-3197-4331-87eb-2811a0e5c1d2)

### Dupont connection for the unit.
This shows the wires going to the Arduino Nano shield during basic testing of the unit.

![Screenshot 2023-12-09 060057](https://github.com/johnmholmes/YouTube-Can-Arduino-Nano/assets/60571002/2530f867-9e1e-4380-b0aa-c501ce420fef)

# Can Bus Cables & Frequencies

The Can H and Can L cables need to be a twisted pair, there are standards available for certain applications. 

- This get explained in this video [here.](https://youtu.be/fLdaum8oW4s)

- However for a model railway layout you do not need shielded cabling, and you do not need heavy gauge wires. The maximum bus length is about 500 meters.

- The Can mcp2525 module that I am using uses a crystal of 8 megahertz and this needs to be set in the relevant sketches. 

- The baud rate in the sketch I would recommend you use 125kbps rather than the higher rate shown in the video.

- Different bus shapes are possible but care must be taken to avoid issues.

