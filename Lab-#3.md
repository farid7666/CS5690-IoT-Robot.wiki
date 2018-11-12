# Title: 
Visualization of the IOT Smart Home  
## Objective:  
The objective of the project can be listed as follows:
* Create Arduino/ raspberry pie-based project which will be developed in MIT app inventor.
* The app should have the ability to turn on the data transmission.
* Connect any type of sensor with it and dynamically visualize the data in android.
* For example, we connect light sensor with Arduino and develop app in MIT app inventor. The app should have the capability to turn on the sensor and turn off the sensor. If the sensor is turned on. The sensor should first send a notification “Data Transmission Started”. The app should show the data dynamically in form of graph for the slot of 2 hours. When turn off from app is invoked the data transmission should stop and notification will be received as “Sensor Data stopped”.
* Finally, the Arduino should be connected via Wifi sensor rather than over the Bluetooth that was exercised in class. 
* Use appropriate use of LED’s, buzzer’s and alerting system as previously exercised. Connect any of the sensor (Light, pressure, temperature etc.) with node red and visualize the data on the dashboard. And post to social net apps.
## Introduction:  
In the past three weeks of IoT/Robot Programming class, we learned how to communicate between Arduino and Raspberry Pi. We also used fingerprint sensor and firefighting robot with both of the platform. We learned how to view real time data through android app. The assignment #3 is a combination of all the previous three ICPs. The assignment can be subdivide into the following sections:
* Integrate a Light sensor and WIFI module with an Arduino Board.
* Transmit the data from the light sensor using WIFI module to thingspeak.
* From thingspeak, data is fetched to firebase platform via node-red.
* Show the real-time data of the sensors from the firebase into the android app developed in MIT app inventor.
* And observe the sensor data in chart form through developed app.
* Integrate a buzzer, alerting system and a turning on and off procedure with the design. 
### Materials Required:  
* Light Sensor
* Arduino Uno
* ESP8266
* Connectors
* Buzzer 
### Platforms:  
* Node-red 
* Arduino 
* MIT app inventor (Android)
### Circuit Connection:  
![Circuit Connection](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/Assignment_3/Documentation/circuit_connection.jpg)  
### Node-red Flow:  
![Node-red flow](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/Assignment_3/Documentation/node-red_flow.png)  



