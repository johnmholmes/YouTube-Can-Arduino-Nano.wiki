# Basic Testing Of Can Bus

Having never used Can Bus I wanted to keep things a simple as possible. So the first 2 sketches I created were the can_send and the can_led. The coding of these is not done in the best way, however it was enough to get me excited to press on with this project.

I then created 2 more sketches to use a push button.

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

The 3rd sketch I wanted to use a button to control the led on the 2nd unit.

![Screenshot 2023-12-12 135437](https://github.com/johnmholmes/YouTube-Can-Arduino-Nano/assets/60571002/92bff7db-ca35-41a0-8153-f020274ddf85)

The wiring is similar to the led except it uses the pin 7 to be grounded via the button.

![Screenshot 2023-12-12 140054](https://github.com/johnmholmes/YouTube-Can-Arduino-Nano/assets/60571002/71adb1c7-bc66-439b-85e7-5f2bbffd14c1)

- This sketch is explained [here.](https://youtu.be/UP8DhyaETAk)

- For this example I added a push button to pin 7 and amended the can_send sketch.

- This sketch was written with haste to prove I had understood the basics.

- This showed me a few issues that would need to be worked on.

# The can_button_v2

This is the final sketch in the basic section.

- This sketch is explained [here.](https://youtu.be/KHAcO5UrAmc)

- It uses the same setup as the previous sketch .

- The main changes to the code is we check the last know state of the pin 7 and only send a message if the state has changed.

- With this sketch I was content to move on to more challenging sketches with buttons and led's

### Void setup Function

![void setup](https://github.com/johnmholmes/YouTube-Can-Arduino-Nano/assets/60571002/65135323-77c3-48f6-819b-0c4a34e86adb)

Explanation.

- Serial Communication Initialization.

   Serial.begin(115200);

   This line initializes serial communication with a baud rate of 115,200 bps. It allows you to communicate with the Arduino through the Serial Monitor.

- Pin Mode Setup.

   pinMode(BUTTON_PIN, INPUT_PULLUP);

   This line sets up the specified pin (BUTTON_PIN, which is pin 7) as an input with a pull-up resistor enabled. The INPUT_PULLUP option activates the internal pull-up resistor on the pin.

- Initialization MCP2515.

   This block of code initializes the MCP2515 CAN controller using the CAN.begin function from the MCP_CAN library.

   It specifies the operation mode (MCP_ANY allows the library to automatically detect the mode), the baud rate (CAN_500KBPS), and the crystal frequency (MCP_8MHZ).

   If initialization is successful (indicated by CAN_OK), it prints a success message and sets the mode to MCP_NORMAL.

   If initialization fails, it prints an error message and enters an infinite loop (while (1);), effectively stopping the program.

- Interrupt Setup.

   attachInterrupt(digitalPinToInterrupt(CAN_INT_PIN), receiveISR, FALLING);

   This line attaches an interrupt to the specified pin (CAN_INT_PIN, which is pin 2) with the receiveISR function as the interrupt service routine (ISR).

   The interrupt is triggered on the falling edge, which means it will be triggered when the signal transitions from high to low.

### SendMessage Function

![void sendMessage](https://github.com/johnmholmes/YouTube-Can-Arduino-Nano/assets/60571002/64575530-bc20-4942-8d3f-54a77cdd3f8b)

Explanation.

- Function Signiture.

   void sendMessage(const char* message) {

   void: The function does not return any value.

   sendMessage: The name of the function.

   const char* message: The function takes a parameter named message, which is a pointer to a constant character (a string).

- Initalise Buffer.

   byte msg[16] = {0};

   This line declares an array of 16 bytes named msg and initializes all elements to zero.

-  Copy Message to Buffer.

   strncpy((char*)msg, message, 16);

   strncpy is a function that copies characters from one string to another.

   In this case, it copies characters from the message parameter (which is a C-style string) to the msg buffer.

   The (char*) cast is used to convert the msg buffer from byte to char type, as strncpy works with char arrays.

- Create CAN Message and Send.

   CAN.sendMsgBuf(0x123, 0, 2, msg);

   CAN.sendMsgBuf is a function from the MCP_CAN library that sends a message on the CAN bus.

   It takes four arguments:

   0x123: The message ID (arbitrary in this example; you can replace it with your desired ID).

   0: The message object (use 0 for standard messages).

   2: The length of the data in bytes (assuming "on" or "off" is a 2/3-character message).

   msg: The data buffer containing the message.

- Print to Serial Monitor.

   Serial.print("Message Sent: ");

   Serial.println(message);

   These lines print a confirmation message to the Serial Monitor indicating that the message has been sent.

   It prints both the static text "Message Sent: " and the actual message passed as the parameter (message).
