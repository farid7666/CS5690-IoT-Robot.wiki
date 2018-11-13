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
* Bluetooth Module  
### Platforms:  
* Node-red 
* Arduino 
* MIT app inventor (Android)
### Circuit Connection:  
![Circuit Connection](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/Assignment_3/Documentation/circuit_connection.jpg)  
### Node-red Flow:  
![Node-red flow](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/Assignment_3/Documentation/node-red_flow.png)  
### MIT App design:  
![MIT app design](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/Assignment_3/Documentation/MIT%20app%20design.png)  
### Methodology:  
* At first, ESP8266 (WIFI module), light sensor and Bluetooth module is connected to Arduino as per circuit connection. 
* Using Arduino code, the data is fetched from sensor and via WIFI module, it is sent to thingspeak.
* Node-red is then used to collect the data from thingspeak and send it to firebase database.
* The data is then extracted from firebase by using MIT app inventor.
* The result is visualized in chart form in MIT app companion from android device.
* A turning on and off system is integrated with the whole design which can turn on and off the sending of the data from the sensor. This procedure is controlled with android app via Bluetooth module.
* A buzzer is also integrated with the system which will make a high pitched sound when the light intensity is too low (<200) and a notification is also sent to mobile.  
### Visualization:  
![Android App visualization](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/Assignment_3/Documentation/Android_App_visualization.jpg)  
### Source Code:  
[Source code Arduino](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/Assignment_3/Source%20code/Source_code_arduino/Light_with_wifi_control.ino)  
[Source code node-red flow ](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/Assignment_3/Source%20code/Source_code_node_red_flow/lab3Nodes.txt)  
### Video Link:  
[Video Link](https://www.youtube.com/watch?v=YGa_81UVn70&fbclid=IwAR1twwCk74GYmtI_ccECp0TOpFD2MwKFsLsqg2iIRXs2qdyGYwXStb1HofA)  
### Android app Link:  
[Android app Link](https://github.com/farid7666/CS5690-IoT-Robot/tree/master/Assignment_3/apk)  





