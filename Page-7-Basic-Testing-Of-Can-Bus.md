# Basic Testing Of Can Bus

Having never used Can Bus I wanted to keep things a simple as possible. So the first 2 sketches I created were the can_send and the can_led. The coding of these is not done in the best way, however it was enough to get me excited to press on with this project.

# The can_send Sketch

- The sketch is [here.](https://github.com/johnmholmes/YouTube-Can-Arduino-Nano/tree/main/can_send)

- This sketch I wanted it to send out 2 messages on to the Can bus every 5 seconds, this would be in a string format of "on" and "of"

- I started my journey using the mcp_can.h library which was a good starting point.

- More details of this sketch can be found in the YouTube video [here.](https://youtu.be/nReYv7AuRKM)

This sketch worked but I knew it was not the best way to to progress the journey.

# The can_led sketch

- The sketch is [here.](https://github.com/johnmholmes/YouTube-Can-Arduino-Nano/tree/main/can_led)

To accompany the send sketch I needed away to show it was working, I also wanted to show this with some visual effects hence the use of a single led.

- Here you can see the wires required for this sketch.

![Screenshot 2023-12-12 120911](https://github.com/johnmholmes/YouTube-Can-Arduino-Nano/assets/60571002/30a41480-a401-4c40-887c-f6cae5316d77)

- I tend to use the pre wired leds that come with a suitable resistor fitted, to lower the voltage from the Arduino across the led to a more suitable voltage.

- I explain this sketch in this video [here.](https://youtu.be/QWkKpsVkfYs)

- Again this sketch helped me to get a reasonable understanding of using the Can bus and I knew I needed to improve my coding skills further.

- So just sending a random message was not going to do much for me on a layout. I needed to think of a more suitable example.

# The can_button_v1