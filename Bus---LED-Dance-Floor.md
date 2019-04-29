LED Dance Floor

**Design:**
3 panel x 3 panel dance floor with 9 LEDs per panel. Each LED had 3 bits, RGB, for a total of 27 bits for each panel and 243 overall. 

![](https://user-images.githubusercontent.com/47231937/56873419-3bf58080-6a00-11e9-9945-5421b4612c98.png)

**Topology:**
S-shaped daisy chain, this will connect each panel controller to the main controller, most likely an Arduino. For simplicity this is probably the best design.

![](https://user-images.githubusercontent.com/47231937/56873561-216fd700-6a01-11e9-89a4-2bd51c5171ed.png)

**Protocol:**
There are 3 different levels of communication for this type of project:
1. PC to Arduino
2. Arduino to panel controller
3. Panel controller to panel controller

SPI is a likely choice for this type of project. Serial Peripheral Interface can be used to allow a microcontroller, in this case an Arduino, to communicate with several peripheral devices, the panel controllers. Since we are only communicating between a short distance SPI will be a quick way to get data across the dance floor.

**Communication Time:**
If an Arduino microcontroller is being used the bit rate is going to be about 8 megabits per second. We need to communicate 243 bits in total so 243b/8Mbps = 30.4 microseconds. It will take about 30.4 microseconds for data to reach the final panel controller.

**Syncing LEDs:**
In order to sync all of the LEDs we could use shift registers and daisy chain/cascade them. In total we have 81 LEDs so if we used 8-bit shift registers we would need 81*3/8 = 31 shift registers. The data from the Arduino would transmit to the first shift register and cascade down to the 31st. The latch pin will be set to LOW to begin and then will go HIGH once the data from the Arduino has reached the last shift register. This will cause all of the LEDs we want on to turn on at the same time.