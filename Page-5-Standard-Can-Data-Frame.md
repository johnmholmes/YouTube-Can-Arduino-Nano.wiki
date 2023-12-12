# The Standard Can Data Frame.

For all my experiments I will be using the standard data frame which uses the 11 bit can Id, this offers us at total of 2048 nodes.
![Screenshot 2023-12-12 065109](https://github.com/johnmholmes/YouTube-Can-Arduino-Nano/assets/60571002/b84e85f5-468e-44f6-bc45-7faf67bb6d38)

In the context of the Controller Area Network (CAN), a "message frame" refers to the structure used to transmit data between nodes on the CAN bus. There are two main types of CAN frames: the Standard Frame and the Extended Frame. I'll provide an overview of the basic structure of a Standard CAN Frame:

### Standard CAN Frame Structure:

1. **Start of Frame (SOF):**
   - The Start of Frame bit is the first bit of the CAN frame and is always dominant (logic 0). It indicates the beginning of a new message.

2. **Identifier (ID):**
   - The Identifier field is 11 bits in a Standard Frame and contains the message identifier. This ID is used for message prioritization and filtering. Lower ID values have higher priority. It's important to note that Standard CAN supports 11-bit IDs, limiting the number of unique message identifiers to 2^11 (2048).

3. **Remote Transmission Request (RTR) Bit:**
   - This bit is used to indicate whether the message frame is a data frame or a remote frame. In a data frame, this bit is dominant (logic 0), while in a remote frame, it is recessive (logic 1). A remote frame is used to request data from another node, and the ID in the remote frame represents the ID of the data frame it is requesting.

4. **Control Bits:**
   - These bits include the IDE (Identifier Extension) bit, which is recessive (logic 1) in Standard Frames, indicating the use of an 11-bit ID. Another control bit is the R0 bit, which is dominant (logic 0) in Standard Frames.

5. **Data Field:**
   - The Data Field contains the actual payload or data of the message. It can range from 0 to 8 bytes. In a Remote Frame, this field is unused.

6. **CRC (Cyclic Redundancy Check):**
   - The CRC field contains a 15-bit cyclic redundancy check code, which is used for error detection. It helps ensure the integrity of the transmitted data.

7. **Acknowledgment (ACK) Slot:**
   - The ACK slot is a recessive bit, and it serves as an acknowledgment from the receiving nodes to indicate that they have successfully received the message.

8. **End of Frame (EOF):**
   - The End of Frame field consists of seven recessive bits, marking the end of the CAN frame.

9. **Interframe Space (IFS):**
   - After the End of Frame, there is an Interframe Space before the start of the next frame. This space allows for synchronization and preparation for the next message.

### Example Standard CAN Frame:
```
SOF | ID (11 bits) | RTR | IDE | R0 | Data (0-8 bytes) | CRC (15 bits) | ACK | EOF | IFS
```

It's worth noting that Extended CAN Frames have a different structure, supporting 29-bit message identifiers and a longer data field. The structure of Extended Frames is similar to Standard Frames but with some differences in the identifier field and additional control bits.

CAN frames are the fundamental units of communication on the CAN bus, and understanding their structure is crucial for developing applications that involve CAN communication.
