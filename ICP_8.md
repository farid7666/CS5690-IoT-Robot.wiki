# Objective:  
1. Fingerprint based Voting System using Arduino Board
2. Connect Arduino Uno Board and Raspberry PI 
## Problem 1:  
Create a fingerprint based Bio-metric Voting Machine using Arduino.    
Finger Print Sensor Module or Finger Print Scanner is a module which captures finger’s print image and then converts it into the equivalent template and saves them into its memory on selected ID (location) by Arduino. Here all the process is commanded by Arduino like taking an image of finger print, convert it into templates and storing location etc.  
![Finger print Voting system](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP8/Visualization/Finger_print_schmatic.PNG)    
### Required Components:  
* Arduino Uno
* Finger-Print Sensor Module
* Push Buttons
* LEDs -2
* 1K Resistor -3
* 2.2K resistor
* Power
* Connecting wires
* Buzzer
* 16x2 LCD
* Bread Board  
### Circuit Diagram:  
![Circuit diagram](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP8/Visualization/fingerprint_circuit_diagram.png)  
### Methodology:  
* At first, we gave the connection of the circuit as per the circuit diagram.
* Then we uploaded the code in Arduino Board.
* Upon compiling the code, the LCD asks for the enrollment of the users by ID.
* We needed to save our finger print for corresponding ID.
* But due to some Arduino version problem, there was a problem. It was showing an error called "communication error". But connection and everything was okay. We also tried different software named "SFG software".
### Code for Arduino:  
[Code_fingerprint](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP8/Documentation/fingerprint.ino)  

## Problem 2:  
Connect Arduino Uno Board and Raspberry PI together.  
### Required Components:  
* Raspberry PI
* Finger-Print Sensor Module
* Arduino Uno Board
* LED
* Power
* Connecting wires
* Bread Board   
![Raspberry PI LEd](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP8/Visualization/Raspberry_PI_LED.PNG) 
 
![Raspberry PI Arduino](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP8/Visualization/Raspberry_PI_Arduino.PNG)  
### Methodology:  
* We connected the LED with Raspberry PI.
* And Raspberry PI is connected with Arduino.
* Given code is uploaded to the Arduino board as well as Raspberry PI.  
* Upon compilation, the LED light blinks each time it gets data from Arduino Board.  
### Code:  
[Raspberry PI python code](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP8/Documentation/Raspberry_PI_code.txt)  
[Arduino code](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP8/Documentation/Arduino%20COde.txt)

### Video Link:  
[Video link](https://www.youtube.com/watch?v=FAgz-dfMWiA&feature=share)  
