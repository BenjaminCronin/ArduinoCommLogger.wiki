The ArduinoCommLogger communicates with the Arduino in a simple way. This process ensures that the Arduino is properly connected to the computer and waits for the Arduino to send the first message.   
1. The PC opens the connection with the Arduino with the specified speed on the specified COM port. 
2. The PC waits for the first message from the Arduino, which can be either saved and written to the log or discarded.
3. The PC then sends the specified commands to the Arduino, and can choose to record a response. However, if a response is expected, the PC must receive a response in 5 seconds or the program will terminate. 
4. The PC begins logging messages from the Arduino.