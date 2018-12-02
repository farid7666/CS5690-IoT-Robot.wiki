# Title:  
IoT Smart Home Application with Fire Fighting Robot and NAO robot

## Objective:  
To create a smart home application which would use sensors such as temperature, air, pressure, fire and motion sensor and use all of them together to make a firefighting robot. The system will able to generate notification via Text message, email and Android application. Also, the NAO robot is integrated with the whole system which will be able to say the weather condition as well as the fire situation at home.  
### Goals:  
* Use the Sensor Tag (Humidity, Temperature etc) on Arduino or Raspberry platform.  
* Visualize all the sensor data via Node-red dashboard.  
* Create an event based on the sensor data.  
* Send notification via text message, email, Android or Web-application.  
* Integrate the above mentioned sensor to make an emergency firefighting robot.  
* Integrate NAO robot with the system which will be able to mention the weather condition of the home along with the fire situation.  
### Project Flow:  
![Project flow](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/Project/Documentation/project_flow.PNG)  
### Materials Required:  
* Robot Chasis  
* DC motor (2)  
* Servo Motot (2)  
* Flame Sensor  
* Arduino Motor Shield  
* ESP 8266 WIFI module  
* Wheels  
* Sensor Tag
* Water container 
* LEDs
* Breadboard   
* Connectors  
* Resistors  
* Arduino Board   
* Raspberry Pi
* NAO robot  
### Platform Used:  
* Raspberry PI (for Node-red and App inventor)
* Arduino Uno (Fire Fighting Robot)
* MIT app inventor (for controlling home appliances)
* Choregraphe (for NAO robot)  
### Methodology:  
* To extract the sensor data (Humadity, Pressure and Temperature) from the sensor.
* Use node red to upload the data to firebase.
* View those data remotely via a mobile app.  
* Control the AC, Fan and Light through the app remotely via node-red.  
* If any of the weather condition goes above safety limit, send a mobile notification and also send an email.  
* If there is a fire at home, the fire robot will sense the fire and put-out the fire.  
* A buzzer will make sound if there is any fire.  
* And a text message and an email will be sent about the fire.  
* The data from theingspeak will also be fetched by “Choregraphe” software through appropriate flow which in turn will be said by NAO robot.
* Again, in case of a fire, the fire information will be send to thingspeak via Arduino Uno board.
* That data also will be fetched by “Choregraphe” software through appropriate flow which in turn will be said by NAO robot.   
### Feature:  
* Visualization and control of the temperature, pressure and humidity of the home from a remote place.
* Sending of an email if the temperature, pressure or humidity goes above a certain set value
* Sensing a fire if there is one and sending a text message via twilio to the home owner.
* Putting out the fire by splashing water to the fire affected areas in the given proximity.
* Making a high pitched sound in case of fire which can warn the nearby people.  
* Controlling the AC, fans, lights via one button build in MIT app inventor application.
* Using a NAO robot which can say the weather condition at home and also can describe the fire situation if there is any.  
* Economic and cost effective design for a safe environment at home.  
![Fire fighting robot](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/Project/Visualization/Fire_fighting_robot.jpg)   
  
### App Visualization:  
![App visualization_home_control](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/Project/Visualization/App_visualization_HOME_CONTROL.jpg)  
![App visualization home weather](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/Project/Visualization/App_visualization_HOME_WEATHER.jpg)  
### Notification and Warning:  
![Gmail if fire occurs](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/Project/Visualization/Mobile_email_text_notification_snippets/Gmail_if_fire_occurs.jpg)  
![Text if fire occurs](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/Project/Visualization/Mobile_email_text_notification_snippets/Text_if_fire_occurs.jpg)
![Mobile notification warning](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/Project/Visualization/Mobile_email_text_notification_snippets/Mobile_notification_warning.jpg)  
![Mobile text warning](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/Project/Visualization/Mobile_email_text_notification_snippets/Mobile_text_warning.jpg)  

### Limitations:    
**Fire Fighting Robot:**
* The sensing of the fire is a bit tedious due to the limited number of Infra-Red (IR) flame sensors. As we used only one sensor to detect the fire, we had to use a servo motor which can rotate the sensor 180 degree and detect the fire.  
* The range of the flame sensor is about 3 feet, so it cannot detect the fire which is far away.  
* As we weren't given any water pump, we had to use servo motor to pour water over fire.  
* Due to the lightness of the whole structure, water weight disrupts the motion of the robot.  
**Solution:**  
Using a good number of flame sensors and using more powerful motors and wheels can minimize the above mentioned limitations.  

**Mobile Application:**  
* We were able to turn on and off few LEDs which represents the home appliances like Air Conditioner, Light and Fan. Testing was not done with original devices.  
* Also we only turned on and off the devices, but we did not control the levels on those devices, e.g. controlling the temperature on the AC.    
**Solution:**  
With proper controlling circuitry, it will be possible to control real devices. And also the parameters on those device can also be changed.  
### Links:  
[Link for Video](https://www.youtube.com/watch?v=0Ki5mee7J8k&feature=youtu.be)    
[Link for Android App](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/Project/Source%20Code/MIT%20app%20inventor%20code/IoTUMKCHackaroo.aia)    
[Link for Power point slide](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/Project/Documentation/IOT-SMART-HOME-Firebot-and-Device-Automation.pptx)   
[Link for Arduino Source code](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/Project/Source%20Code/Arduino%20Code/Arduino_code_fire_fighting_robot.ino)  
[Link for Node red Flow](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/Project/Source%20Code/Node-red%20flow/Node_red_flow.txt)   
[Links for Choregraphe flow](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/Project/Source%20Code/Choregraphe%20code/choregraphe_code.txt)  
[Link for App inventor flow snippets](https://github.com/farid7666/CS5690-IoT-Robot/tree/master/Project/Documentation/Flow_snippets_app_inventor)  
[Links for mobile/Email/Text snippets](https://github.com/farid7666/CS5690-IoT-Robot/tree/master/Project/Visualization/Mobile_email_text_notification_snippets)  
[Link for Choregraphe flow snippet](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/Project/Documentation/Flow_snippets_choregraphe/choregraphe_flow.png)  

