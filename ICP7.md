# Problem:  
Interfacing Raspberry with Node-RED  

## Objective:   
Integrate sensor-tag with Raspberry PI and visualize the different sensor data.   

![node-red flow](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP7/Documentation/node-red_flow.png)  

### Methodology:  
* We connected the sensor tag with Raspberry PI via Bluetooth.
* We accessed the node-red platform on Raspberry PI via VNC viewer.
* Then we created the flow according to the picture given.
* Node for "sensor tag" is added to fetch the sensor data from the sensor tag.
* Then a function named "extract sensor data" is created to split difference sensor data and send them to different output.
* Inside the function, condition is created to match the json data with different variables.
* Those variables are send into different outputs.
* Four different dashboard chart are used to visualize four different types of data: temperature, pressure, ambient and humidity.  

![code for extract json data](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP7/Documentation/code_extract_json%20_data.png)  

### Visualization:  
![dashboard visualization ](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP7/Documentation/dashboard_visualization.png)  
### Video Link:  
[video link](https://www.youtube.com/watch?v=U96bU_tPtAE&feature=youtu.be)  
### Code Link:  
[flow code](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP7/Code/Code_flow.jpg)  
### Documentation Link:  
[Link for all documentation](https://github.com/farid7666/CS5690-IoT-Robot/tree/master/Assignment_2)