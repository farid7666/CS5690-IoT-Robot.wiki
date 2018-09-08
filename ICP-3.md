# ICP 3  

![Weather Station](https://image.ibb.co/n0MMzp/Weather_Station.png)

### General Objective:  
Demonstrate how IoT can be used to monitor and transmit weather related data to provide a cheap alternative to home weather stations. 
***
## Part 1 - Connect the Modules
### Part Objective:  
Connect all of the different sensors to the breadboard and Arduino Uno separately and check their functionality by displaying to the LCD.  
### Components:  
* Arduino Uno
* Breadboard
* Connectors and Resistors
* Temperature Sensor 
* Barometer Sensor
* Light Sensor
* UV Sensor
* Dust Sensor

### Circuit Diagrams and Videos:
_Please note that there are only diagrams for the Temperature, Barometer, and Dust Sensor_  
_Please click the text for a video showing the completed circuit_  
***
## [Barometer](https://www.youtube.com/watch?v=o27z11orehA)  
![Barometer](https://image.ibb.co/hQ4kQU/Barometer_Circuit.png)  
***
## [Dust Sensor](https://www.youtube.com/watch?v=q2gZWl3b-HE)  
![Dust Sensor](https://image.ibb.co/g9k3C9/Dust_Sensor.png)  
***
## [Temperature Sensor](https://www.youtube.com/watch?v=VfQNh1jPfwQ)  
![Temperature Sensor](https://image.ibb.co/h4xYC9/Temp_Sensor_Circuit.png)
***
## [Light Sensor](https://www.youtube.com/watch?v=Y6K_UMMKsZo)  
_No Circuit Diagram Available_
***
## Part 2  

### Part Objective:
Connect the ESP8266 Wifi Module and send data collected from the different sensors to ThingSpeak and display it there.  

### Additional Components:
* The ESP8266 Wifi Module  
![ESP8266 Wifi Module](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQNBIGKy7PMe9msRjjaKktHvD_APQfDtQiBzwjVBeZXTCTgukYQ)  

### Notes:
This part proved to be a valuable learning experience as we as a group had to learn how to send data to the multiple fields on ThingSpeak to display multiple types of data on the same channel. While this ended up being relatively simple once we figured it out, it felt like a major accomplishment to us as a group.
***
## Part 3

### Part Objective:
Connect all of the different modules and send all weather related data to ThingSpeak at once. (A true weather station)

### Notes:
We struggled to get the data to transmit properly after this point and narrowed the source of the problem to an error being triggered in the update() function because the ESP8266 module could not connect to the wifi properly. We did not ultimately solve this issue and are still working with the wifi module so we can better understand how to avoid this error in the future.  

We believe that part of the issue could have been a "low memory" error that we encountered while uploading the code for the final part. It was also suggested to us that a problem with the wifi module itself could have been malfunctioning in some way.