# Problem 1: 
Create Celsius/Centigrade to Fahrenheit  converter node

![flow for celsius to fahrenheit](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP6_Zarin/celsius_fahrenheit_flow.PNG)
## Objective: 
Create a node using javascript which can convert temperature from Celsius/Centigrade to Fahrenheit.

### Method: 
* At first we created a directory and created the package.json file and made changes in it.
* We changed in the JavaScript file "celsius_fahrenheit.js" according to the conversion equation of Celsius to Fahrenheit conversion procedure.
* Then we made change in the html file as well.
* Then we installed the package from node.js command prompt.
* After that, node-red was closed and reopened again.
* Then the node "celsius_fahrenheit" is visible in the flows.
* We created the flow as per the figure.
* And then we deployed it.
* The output temperature in Fahrenheit for input 32' Celsius is given in the output. 

![output for celsius to fahrenheit](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP6_Zarin/celsius_fahrenheit_output.PNG)

[Codes for Celsius to Fahrenheit conversion](https://github.com/farid7666/CS5690-IoT-Robot/tree/master/ICP6_Zarin/Code_celsius_fahrenheit)
# Problem 2: 
Interfacing Arduino with Node-RED
![traffic signal using node-red flow](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP6_Zarin/Traffic_signal_arduino_flow.png)
## Objective: 
Create a Traffic Simulator on Arduino using Node-RED

### Method:
* At first, we installed Arduino nodes to node-red.
* Then we created the flow as per the figure.
* Then a function was created to count from 0 to 2.
* A delay was introduced to slow the interval between the for loop in the function.
* A switch node with three output was introduced which will send value to different output depending on the input from the function.
* Three toggle nodes was introduced for each switch case, which will look for the output of the other switch and depending on them gives output to different pin.
* Pin 9 was given to the green LED, pin 11 to the yellow LED and pin 13 for the red LED.
* The code and the output is given below. 

![Circuit_traffic_signal_node-red](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP6_Zarin/Traffic_signal_arduino_circuit.jpg)

[Code for Traffic signal using node-red](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP6_Zarin/Source-code_traffic_signal_node-red.txt)

# Problem 3 (Extra Point): 
Controlling Arduino from dashboard.
![Traffic signal from dashboard](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP6_Zarin/Traffic_signal_dashboard_flow.png)
## Objective: 
To control the traffic light from dashboard of node-red.
### Method: 
* We created the flow as per the given diagram.
* At the dashboard, if any of the switch is turned on, the corresponding LED will turn on.
* The figure of the dashboard is given below.

![traffic signal from dashboard](https://github.com/farid7666/CS5690-IoT-Robot/blob/master/ICP6_Zarin/Traffic_signal_dashboard_output.png)

[Video link for ICP6](https://l.facebook.com/l.php?u=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DztmNT8MWDXA%26feature%3Dshare&h=AT1SSj4HO5N7AtAlgDbaXi8AYBq663Q8GM1dxCPm5YHUEbc7PXzkZ5MQ6a3RBjfbp2RBdbu0OQsQxrAGmNuw-9uV2icuNJduhciuUCdvtS7OJgf4x8i8yWx3pa78h4bpJW_w)
