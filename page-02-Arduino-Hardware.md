# Arduino Nano Clone

To follow along with the series of video from my YouTube channel

https://www.youtube.com/channel/UCn2oLJrPsTWksH5S2Qy2N7g

you will need to have a number of components.

### An Arduino Nano

![download](https://github.com/johnmholmes/YouTube-Can-Arduino-Nano/assets/60571002/5fa96521-42f9-445d-a998-722ea60747c6)

- I use cheap Arduino Nano clones which are available from Ali-express relatively cheaply, yes you will have to wait a weeks or two for delivery, however this hobby is slowly getting very expensive if you go down the commercial routes.

- The Nano offer I feel plenty of general purpose input output pins (gpio) 

- The Mcp2515 module will require the use of 5 gpio pins to work.

- You may find you need to change the boot loader setting in the Arduino I D E to be able to upload to them.

- The pre-solder pins make this very easy o use with an Arduino Nano shield or a bread board for prototyping. 

### Arduino Nano Pinouts

![Screenshot 2023-12-12 055743](https://github.com/johnmholmes/YouTube-Can-Arduino-Nano/assets/60571002/1ac83eaf-62f8-4dff-9f57-1351708290ba)

- Here you can see the Arduino pinout from the official Arduino website.

- Most pins have multiple uses more details can be found in their datasheet [here.](https://docs.arduino.cc/resources/datasheets/A000005-datasheet.pdf)

- See section 5 for the connector pinouts page 9.

- Be careful when working with the GPIO's they have a maximum dc current of 20 milliamps per pin, however there is a total maximum which is suggested as 200 milliamps for the whole unit.

- For are experiments we will be using the USB lead to work with the Arduino IDE for serial print messages for debugging the sketches and to see what is happening. By doing this it does mean we can not use pins 0 RX and pin 1 TX

- We will also be using pin 2 for the interrupts used for Can messages received.

- We will be using Pin 10 for the Serial Peripheral Interface (SPI).

- Final the MCP2515 module requires pins 11,12,and 13 as well as a 5 volt and 0 volts(GND) to work.

- This leaves the following pins free for our desired use 3,4,5,6,7,8,9 plus the 8 analogue A0 to A7. one thing to remember is pins A6 and A7 can only be used for inputs. 

This means we do need to find away of connecting the peripherals to these pins, one issue is the lack of GND pins. To get around this I use the readily available Arduino Nano sensor shield. 

### Shield page [here.](https://github.com/johnmholmes/YouTube-Can-Arduino-Nano/wiki/Page-2-Arduino-Shield) 

This will show more details required for the projects.